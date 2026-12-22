# Community Library Web App — Software Design Plan

A neighborhood book-sharing app for kids. A kid lists a book with pickup coordinates, a deposit, and a daily rent. Another kid finds nearby books, borrows one, and is responsible for pickup and return. Rent accrues by the day and is capped at the deposit. Returning the book releases the remaining deposit. If the book is never returned, or rent would exceed the deposit, the deposit is forfeited to the owner and the borrower keeps the book.

This document is the design plan only. Application code comes in later work.

---

## 1. Product goals

- Let kids share physical books in their neighborhood without a central library building.
- Make location, deposit, and daily rent first-class listing fields.
- Hold the deposit while a book is out, then settle rent and refunds with clear money rules.
- Keep kids safe: approximate public locations, guardian involvement, and moderation.
- Keep pickup and return as in-person handoffs. The app coordinates; families move the books.

## 2. Actors

| Actor | Role |
| --- | --- |
| Kid | Lists books, searches nearby, borrows, confirms pickup and return. |
| Guardian | Approves the kid account, funds deposits, receives money settlements, and is the legal contact. |
| Moderator | Reviews reports, listings, and safety incidents. |
| System jobs | Accrue rent, detect deposit-cap events, expire stale requests, and send reminders. |

Kids operate the catalog. Guardians own payment methods and legal consent. Moderators handle safety.

## 3. Core business rules

These rules are the source of truth for schema, API, payments, and UI copy.

### 3.1 Listing a book

Each listing records:

- Book identity (title, author, optional ISBN, condition, photos).
- Pickup location as latitude and longitude, plus a human-readable place note (for example “front desk of community center”).
- Owner-set **deposit** `D` (currency amount, `D > 0`).
- Owner-set **daily rent** `R` (currency amount, `R > 0`, and `R <= D`).
- Availability status.

The owner chooses `D` and `R`. The platform validates ranges and currency.

### 3.2 Search and borrow

- Borrowers search by nearby location (distance from the searcher’s coordinates or a map viewport).
- A successful borrow creates a loan. The borrower is responsible for picking up the book and returning it to the owner.
- Exact pickup coordinates are shown to the borrower only after the loan is accepted and the deposit is held.

### 3.3 Rent accrual

- Rent starts on the **pickup day** (calendar date in the listing’s local timezone), after both parties confirm pickup.
- Rent accrues **per day borrowed**. Day count is the number of calendar days from pickup date through the current date, inclusive of the pickup day, or an equivalent 24-hour-period rule chosen at implementation. Pick one rule and use it everywhere. Recommended default: **calendar days, pickup day counts as day 1**.
- Accrued rent on day `n` is `min(n * R, D)`.
- Rent never exceeds the deposit.

### 3.4 Return settlement

When the owner confirms the book is back:

- Accrued rent `A = min(days_borrowed * R, D)`.
- Owner receives `A`.
- Borrower’s deposit hold is released for `D - A` (refund or release of the unused hold).
- Listing returns to available (or to a condition-review state if damage is reported).

### 3.5 Deposit cap and non-return

Two events end the loan with the deposit forfeited to the owner:

1. **Rent would exceed the deposit.** When `days_borrowed * R >= D`, rent is capped at `D`. The loan converts to a **kept** outcome: the full deposit goes to the owner, and the borrower keeps the book.
2. **The borrower never returns the book.** After a configured overdue window past the cap date (or a separate “lost book” declaration by the owner, confirmed by a job or moderator), the same outcome applies: deposit forfeited to the owner, borrower keeps the book.

After a kept outcome:

- The listing is closed. The book is no longer offered by the original owner.
- The borrower is recorded as the current holder. They may later list the book themselves if product policy allows relisting.
- No further rent accrues.

### 3.6 Worked example

- Deposit `D = 100`, daily rent `R = 10`.
- Pickup confirmed on day 1.
- Returned on day 4: days borrowed = 4, accrued rent = 40. Owner gets 40. Borrower gets 60 back.
- Still out on day 10: `10 * 10 = 100`, which meets the deposit. Deposit of 100 is forfeited to the owner. Borrower keeps the book.

### 3.7 Invariants

- A book has at most one active loan.
- Deposit hold amount equals `D` for the life of an active loan.
- Money movements are ledger entries. Balances are derived from the ledger.
- Location privacy: public search uses a coarsened location. Exact coordinates are limited to the active loan parties.
- Every kid account is linked to a guardian before listing or borrowing.

## 4. Suggested tech stack

| Layer | Recommendation | Why |
| --- | --- | --- |
| Web app | Next.js (App Router) + TypeScript | One codebase for UI and server routes; good fit for maps, auth, and forms. |
| API | Next.js Route Handlers or a small NestJS service | REST (or tRPC) with typed contracts. Start with Next.js if the team is small. |
| Database | PostgreSQL + PostGIS | Relational loans and money, plus geo queries (`ST_DWithin`, bounding boxes). |
| ORM | Prisma or Drizzle | Schema migrations and typed queries. PostGIS columns may need raw SQL for geo. |
| Auth | Auth.js or Clerk, with guardian–kid linking | Session auth, guardian invites, role checks. |
| Maps | MapLibre + OpenStreetMap tiles, or Mapbox | Nearby search UI, pin placement, distance display. |
| Payments | Stripe (PaymentIntents with manual capture / holds) | Authorize the deposit, capture accrued rent on return, release the rest. Guardians are the Stripe customers. |
| Jobs | Inngest, Trigger.dev, or a cron worker | Daily rent accrual, cap detection, reminders. |
| Files | S3-compatible object storage | Book photos. |
| Moderation | In-app reports + admin console | Listing review, user reports, audit log. |
| Hosting | Vercel or Fly.io + managed Postgres (Neon, RDS, or Supabase) | Matches Next.js; Postgres with PostGIS must be confirmed on the chosen host. |
| Observability | Structured logs, Sentry, payment webhook audit | Money and safety flows need traces. |

**Currency:** store amounts as integer minor units (for example paise or cents) plus an ISO currency code.

**Timezone:** store timestamps in UTC. Compute “day borrowed” in the listing’s IANA timezone.

## 5. Domain model (shared across phases)

### 5.1 Key entities

- **User** — account identity, role (`kid`, `guardian`, `moderator`).
- **GuardianLink** — guardian ↔ kid, consent status.
- **BookListing** — book metadata, owner, deposit, daily rent, exact location, public geohash/approx point, status.
- **Loan** — listing, borrower, state machine, pickup/return timestamps, days borrowed, accrued rent.
- **DepositHold** — payment provider hold id, amount, status (`authorized`, `partially_captured`, `captured`, `released`, `failed`).
- **LedgerEntry** — immutable money movement (hold, capture rent, refund remainder, forfeit).
- **LocationPrivacyView** — derived: public approx point vs exact point for loan parties.
- **Report** — reporter, target (listing, user, loan), reason, status.
- **AuditEvent** — who did what, for moderation and payment disputes.

### 5.2 Listing status

`draft` → `pending_review` → `available` → `reserved` → `on_loan` → `available`  
Also: `kept_by_borrower`, `hidden`, `removed`.

### 5.3 Loan state machine

```
requested → accepted → deposit_held → picked_up → returned
                 ↘ declined / expired
picked_up → overdue → kept (deposit forfeited)
picked_up → kept (rent reached deposit)
```

Pickup requires confirmation from borrower and owner. Return requires owner confirmation that the book is back; borrower may mark “I returned it” as a signal.

### 5.4 Money on each transition

| Event | Hold | Capture to owner | Release to borrower |
| --- | --- | --- | --- |
| Loan accepted | Authorize `D` | 0 | 0 |
| Daily accrual (informational) | Unchanged | 0 | 0 |
| Return on day `n` | Close hold | `min(n*R, D)` | `D - min(n*R, D)` |
| Cap reached or never returned | Close hold | `D` | 0 |

If the payment provider cannot partial-capture, capture `D` on settlement and refund `D - A` to the guardian. Record both as ledger entries.

## 6. Build phases

Each phase lists main components, key entities, and what gets built. Later phases depend on earlier ones. Safety constraints apply from phase 1 even if the moderation console lands later.

### Phase 1 — Domain model and data schema

**Main components**

- Canonical domain glossary and state machines (listing, loan, deposit).
- PostgreSQL schema with PostGIS.
- Migration tooling and seed data for local development.
- Money and day-count rules encoded as documented invariants (and later as unit tests).

**Key entities**

- User, GuardianLink, BookListing, Loan, DepositHold, LedgerEntry, Report, AuditEvent.

**What gets built**

- Tables, indexes, and foreign keys.
- `geography(Point, 4326)` (or `geometry`) on listings for exact location.
- Public location fields: geohash or rounded coordinates for search cards.
- Check constraints: `deposit > 0`, `daily_rent > 0`, `daily_rent <= deposit`, one active loan per listing.
- Enum types for listing status, loan status, hold status, user role.
- Seed fixtures: two kids, two guardians, a few nearby listings.

**Exit criteria**

- Schema migrates cleanly.
- Invariants are written down and reviewable.
- Geo index exists for nearby queries.

### Phase 2 — Identity, guardian consent, and backend API

**Main components**

- Auth (sign-up, session, roles).
- Guardian invite and consent flow.
- REST (or tRPC) API for listings, loans, and profile.
- Authorization middleware (kid can act only on own listings/loans; guardian can view linked kid activity).

**Key entities**

- User, GuardianLink, BookListing, Loan, AuditEvent.

**What gets built**

- `POST /listings` — create listing with coordinates, deposit, daily rent.
- `GET /listings/:id`, `PATCH /listings/:id`, `POST /listings/:id/hide`.
- `POST /loans` — request borrow.
- `POST /loans/:id/accept`, `/decline`, `/confirm-pickup`, `/confirm-return`.
- Loan transition guards (wrong actor or wrong state → 409).
- Idempotency keys on money-adjacent endpoints (used fully in phase 4).
- OpenAPI or typed client for the frontend.

**Exit criteria**

- A kid with guardian consent can create a listing and another kid can request a loan through the API.
- Unauthorized access to exact coordinates or another family’s loans is rejected.

### Phase 3 — Maps and location search

**Main components**

- Geocoding / pin-drop for listing location.
- Nearby search API using PostGIS.
- Map UI data contract (viewport, radius, result pins).
- Location privacy layer.

**Key entities**

- BookListing (exact point, public approx point, place note).
- Search query (center lat/lng or bbox, radius, filters).

**What gets built**

- `GET /listings/nearby?lat=&lng=&radius_m=` returning available books sorted by distance.
- Filters: max daily rent, max deposit, text search on title/author.
- Distance shown as approximate (“about 1.2 km”).
- Public map pins jittered or snapped to a coarse grid so a home address is not published.
- Exact coordinates and place note released only on `deposit_held` or later, to the two loan parties.
- Owner flow: drop a pin, confirm the place note.

**Exit criteria**

- Search returns listings inside the radius, nearest first.
- Anonymous or unrelated users never receive exact coordinates.

### Phase 4 — Payments and deposit holding

**Main components**

- Guardian payment method on file.
- Deposit authorization at loan accept.
- Daily rent calculator job.
- Settlement on return, cap, or non-return.
- Webhook handler and ledger.

**Key entities**

- DepositHold, LedgerEntry, Loan (accrued rent, days borrowed), Guardian payment customer id.

**What gets built**

- On accept: authorize `D` against the borrower’s guardian. Loan moves to `deposit_held` only after authorization succeeds.
- Pickup confirmation starts the rent clock.
- Nightly (or hourly) job: recompute `days_borrowed` and `accrued_rent = min(days * R, D)`.
- When `days * R >= D`: trigger kept-outcome settlement (capture full `D` to owner side, close listing as `kept_by_borrower`).
- On confirmed return: capture accrued rent to the owner’s guardian payout path; release or refund the remainder to the borrower’s guardian.
- Non-return path: after cap plus a grace period, or owner “not returned” plus moderator/job confirmation, same forfeit settlement.
- Webhooks: authorization, capture, refund, failure. Failed hold blocks pickup.
- Receipts visible to guardians.

**Exit criteria**

- Happy-path return splits deposit into rent and refund correctly.
- Cap and non-return forfeit the full deposit and mark the book kept.
- Ledger balances match provider records in test mode.

### Phase 5 — Frontend flows

**Main components**

- Kid-facing catalog, map, listing form, loan inbox.
- Guardian-facing consent, payment, and activity views.
- Shared layout, auth screens, empty and error states.

**Key entities**

- Same as API: listings, loans, holds, guardian links. UI reads API DTOs only.

**What gets built**

- Sign-up: kid profile + guardian email invite.
- List a book: photos, details, pin on map, deposit, daily rent, preview of “max days until deposit cap” (`floor(D / R)`).
- Nearby search: map + list, radius control, book cards with approx distance, deposit, and daily rent.
- Borrow request → wait for accept → deposit held → pickup instructions with exact location.
- Active loan: days out, rent so far, remaining deposit, return reminder.
- Return: borrower marks returned; owner confirms; settlement summary.
- Kept outcome: clear message that the deposit went to the owner and the borrower keeps the book.
- Guardian dashboard: linked kids, holds, refunds, forfeits.

**Exit criteria**

- A guardian-backed kid can list, another can find nearby, borrow, pick up, and return, and both see the correct money summary.
- Cap scenario is visible in the UI before and after forfeit.

### Phase 6 — Moderation and safety for kids

**Main components**

- Listing review queue.
- User reporting.
- Moderator console.
- Safety policies: location, messaging, photos, age.
- Rate limits and abuse signals.

**Key entities**

- Report, AuditEvent, BookListing (`pending_review`, `hidden`, `removed`), User (suspended).

**What gets built**

- New listings start in `pending_review` until auto-checks or a moderator approve them (photos, prohibited content, implausible locations).
- Report listing, report user, report loan problem (no-show, unsafe meetup, damaged book).
- Moderator actions: hide listing, suspend user, force-cancel loan, note on audit log.
- Meetup guidance: prefer public places in copy; place note required.
- No public kid profiles with home location, school, or phone number.
- Optional in-app messages limited to an active loan, retained for moderation, with guardian visibility.
- Guardian alerts for new loans, overdue books, and forfeits.
- Content rules for photos and text suitable for children.

**Exit criteria**

- A reported listing can be hidden without deleting ledger history.
- Exact locations stay off public pages.
- Guardians can see their kid’s loans and money events.

### Phase 7 — Notifications, jobs, and launch hardening

**Main components**

- Email (and optional SMS) notifications.
- Scheduled jobs already used for rent, plus reminders.
- Admin metrics, backups, and runbooks.

**Key entities**

- Notification preference, Loan, DepositHold, AuditEvent.

**What gets built**

- Notify on request, accept, deposit held, pickup, daily rent milestones, approaching cap, return, refund, forfeit.
- Remind borrower before the cap date.
- Reconciliation job: ledger vs payment provider.
- Basic metrics: active loans, overdue, forfeits, reports open.
- Staging environment with Stripe test mode and PostGIS.

**Exit criteria**

- Overdue and cap paths notify both families.
- Reconciliation flags mismatches.

## 7. Cross-cutting design notes

### 7.1 Privacy of coordinates

Store exact coordinates for matching and pickup. Publish only a coarsened point. Log access to exact coordinates on active loans.

### 7.2 Who pays

Guardians fund deposits and receive refunds and owner proceeds. The UI speaks to kids in simple terms (“deposit held”, “rent so far”) and shows guardians the legal money movement.

### 7.3 Disputes

Damage, no-show, and “I returned it but they say I didn’t” go to moderation. Money stays held until the dispute is resolved or a timeout policy runs. Timeout policy must be written before launch.

### 7.4 Day-count choice

Document the chosen rule in API responses (`days_borrowed`, `rent_accrued`, `deposit_remaining`, `cap_date`) so the UI never recomputes money independently.

### 7.5 Out of scope for the first release

- Shipping books by courier.
- Multi-currency conversion.
- Native mobile apps (responsive web first).
- Social feeds, ratings beyond a simple post-loan thumbs signal.
- Relisting a kept book (can be a follow-on once ownership transfer is stable).

## 8. Suggested build order and dependencies

1. Phase 1 schema and invariants  
2. Phase 2 auth and API  
3. Phase 3 nearby search  
4. Phase 4 deposit holds and settlement  
5. Phase 5 frontend on top of the API  
6. Phase 6 moderation (start policy hooks in phases 1–3; console in phase 6)  
7. Phase 7 notifications and launch hardening  

Phase 5 can start with mocked payments after phase 3, then wire phase 4 before any real-money test.

## 9. Acceptance scenarios (design-level)

1. **List:** Owner sets coordinates, deposit 100, daily rent 10. Listing appears in nearby search with approximate location only.  
2. **Borrow and return early:** Pickup day 1, return day 3. Rent 30. Owner receives 30. Borrower deposit remainder 70 released. Book available again.  
3. **Cap:** Book still out when rent reaches 100. Full deposit to owner. Borrower keeps the book. Listing closed.  
4. **Never returned:** After the non-return policy fires, same money and ownership outcome as the cap.  
5. **Search:** A borrower 500 m away sees the book; a borrower outside the chosen radius does not.  
6. **Safety:** A signed-out user cannot read exact coordinates. A reported listing can be removed from search.

## 10. Open decisions to lock before coding

- Calendar-day vs 24-hour rent periods (plan recommends calendar days, pickup day = day 1).
- Grace period after the cap date before automatic forfeit, if cap and “never returned” should be distinct timers.
- Whether listings require moderator approval or post-publication review.
- Payment provider partial capture vs capture-and-refund.
- Minimum and maximum deposit and daily rent.
- Whether a kept book can be listed again by the borrower.

Once those decisions are recorded, implementation can start at phase 1.

## Open Questions for the Owner

Ask Deepak these before building. Each question needs a concrete rule the schema, API, payments, and UI can enforce. Do not accept a preference without a number, a yes/no, or a named party.

1. **Who can join — minimum age.** What is the minimum age to create a kid account, and what is the maximum age at which a user must still be treated as a kid (for example, under 13, under 16, or under 18)? Name the exact ages.

2. **Who can join — age verification.** How is age checked at signup: self-declared date of birth, guardian attestation, school ID, government ID, or a third-party age-verification vendor? Pick one method and say what happens if the check fails.

3. **Who can join — parental consent.** Must a named guardian approve the kid account before the kid can list or borrow, or can a kid browse first and only need consent at the first listing or loan? State the exact gate.

4. **Who can join — guardian identity.** Must the guardian complete a verified identity check (phone OTP, email plus ID, or payment-method verification) before the kid can transact? Yes or no, and which check.

5. **Who can join — adults.** Can adults without a linked kid list or borrow books, or is the catalog limited to guardian-linked kids only? Yes or no.

6. **Location — how coordinates are set.** When a kid lists a book, must they drop an exact map pin, type an address that is geocoded, or choose a named public place from a list? Pick one required method.

7. **Location — exact pin vs approximate area in public search.** What do other users see before a loan is accepted: the exact pin, a pin rounded to a grid (state the grid size in meters), a circle of radius N meters, or only a neighborhood name? Give the exact public representation.

8. **Location — when the exact pin is revealed.** At which loan state does the borrower receive the exact coordinates: on request, on accept, on deposit hold, or only after both parties confirm they will meet? Name the state.

9. **Location — home addresses.** Are home addresses allowed as pickup points, or must every listing use a public place (library, school gate, community center, shop)? If homes are allowed, who may see the exact address?

10. **Deposit hold — real processor vs honor system.** For the first launch, is the deposit a real authorization on a payment processor, a ledger entry with no money movement, or an honor-system promise with no hold at all? Pick one.

11. **Deposit hold — whose payment method.** If money is held, whose card, UPI, or wallet is charged: the borrowing kid, the borrowing guardian, or either? Name the only allowed payer.

12. **Deposit hold — failed authorization.** If the hold fails, is the loan cancelled immediately, left pending for N hours, or converted to an honor-system loan? Give the rule and any timeout in hours.

13. **Forfeited deposit — destination.** When rent hits the cap or the book is never returned, does 100% of the deposit go to the owner’s guardian, does the platform keep a fee (state the percent), or is part held in escrow? Give the exact split.

14. **Forfeited deposit — book ownership.** After forfeit, does the borrower become the recorded owner of that physical book, does the original owner keep a claim, or is ownership left undefined? Pick one, and say whether the borrower may relist the book.

15. **Forfeited deposit — payout timing.** Is the forfeited amount paid out immediately, after a dispute window of N days, or only when the owner requests withdrawal? Give N or the trigger.

16. **Currency.** Which single currency is used at launch (for example INR only)? Are other currencies blocked?

17. **Payment rails.** Which rails are supported at launch: UPI, cards, net banking, wallets, or cash recorded in-app? List the allowed rails and the processor (for example Stripe, Razorpay, or none).

18. **Payment rails — cash.** If families settle rent in cash at pickup, does the app still require a digital deposit hold, or is cash allowed to replace the hold? Yes or no.

19. **Disputes — who decides.** When owner and borrower disagree (returned vs not returned, damaged vs fine), who makes the binding decision: the two guardians, a platform moderator, or an automatic timeout rule? Name the decision-maker.

20. **Disputes — evidence and deadline.** What evidence is required (photos, timestamps, chat logs), and how many hours or days does each side have to respond before the default outcome applies? Give the evidence list and the deadline.

21. **Disputes — default outcome.** If neither side responds by the deadline, does the deposit refund to the borrower, pay the owner, or stay frozen until a moderator acts? Pick one default.

22. **Book condition — listing standard.** What condition grades must a listing use (for example new / good / worn), and is a photo of the cover and of any damage required before publish? Yes or no for required photos, and list the allowed grades.

23. **Damage policy.** If the owner claims damage on return, is the extra charge taken from the remaining deposit only, allowed to exceed the deposit, or forbidden (deposit cap is the only money at risk)? Pick one, and state whether normal wear is excluded.

24. **Damage policy — missing pages or unusable book.** If the book comes back unusable, is that treated as a return with damage, as a non-return with full deposit forfeit, or as a moderator case? Pick one.

25. **Maximum borrow duration.** Is the maximum loan length equal to the deposit-cap day (`floor(D / R)`), a fixed platform maximum of N days, or the shorter of the two? Give N if a platform maximum exists.

26. **Maximum borrow duration — extensions.** Can the borrower extend a loan, and if yes, how many times and only if the owner accepts? Give the number of allowed extensions or state that extensions are not allowed.

27. **Multiple active borrows of one book.** Can one physical listing be borrowed by more than one kid at the same time? Answer yes or no. If no, confirm that a second request is rejected while a loan is `requested`, `deposit_held`, or `picked_up`.

28. **Multiple copies.** If a kid owns two copies of the same title, must each copy be a separate listing with its own deposit, rent, and location? Yes or no.

29. **Moderation — who reviews listings.** Are new listings published immediately and reviewed only after a report, or blocked in `pending_review` until a moderator or automated check approves them? Pick one.

30. **Moderation — inappropriate content.** What content is banned (list categories: sexual content, violence, hate, personal contact info, off-topic items that are not books), and what is the penalty for a first offense: hide listing, suspend for N days, or permanent ban?

31. **Moderation — reporting.** Can any signed-in user report a listing, loan, or account, and must a guardian be notified when their kid is reported? Yes or no for each.

32. **Moderation — response time.** Within how many hours must a moderator act on a safety report involving a minor? Give the SLA in hours.

33. **Data privacy for minors — what is stored.** Which kid fields are stored: display name, real name, date of birth, school, phone, email, photo, exact home location? List allowed fields and forbidden fields.

34. **Data privacy for minors — what is public.** Which of those fields appear on a public profile or listing card? List the public fields. If the public profile shows only a first name or nickname, say so.

35. **Data privacy for minors — retention and deletion.** When a guardian deletes a kid account, are listings, loan history, chat, location logs, and payment records deleted within N days, or retained for M years for disputes and law? Give N and M.

36. **Data privacy for minors — third parties.** May kid location, photos, or identifiers be sent to analytics, ads, or map vendors beyond what is required to render the map? Yes or no, and name any allowed vendors.

37. **Data privacy for minors — legal regime.** Which privacy rules govern launch: India’s DPDP Act, COPPA, GDPR-K, or another named regime? Name the regime the product must comply with on day one.

38. **Rent day-count.** Does day 1 start on the calendar date of confirmed pickup in the listing’s timezone, or 24 hours after the pickup timestamp? Pick one rule.

39. **Non-return timer.** After the deposit cap is reached, is forfeit immediate, or is there a grace period of N days during which the borrower can still return the book and pay only the capped deposit? Give N, including zero.

40. **Platform fees.** Does the platform take a fee from daily rent, from the deposit, or from neither? If a fee exists, give the percent or flat amount and who pays it.
