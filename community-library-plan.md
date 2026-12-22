# Community Library Web App — Consolidated Software Design Plan

Working title: Community Library. Branding comes later.

A website for kids in India to share physical books. A kid lists a copy with pickup coordinates, a deposit, and a daily rent. Another kid finds nearby books, borrows a copy, and is responsible for pickup and return. Rent accrues daily and is capped at the deposit. Phase one uses an honor-system deposit promise. A payment gateway can be added later without redesigning the loan or deposit model.

This document is the design plan only. Application code comes in later work.

Launch constraints:

- Platform: website.
- Language: English only.
- Currency: INR.
- Market: India.
- Signup: phone number OTP.
- Minimum age: 7. Kids borrow themselves. No parental approval until a payment gateway is planned.
- Data retention: indefinite. No auto-delete.

---

## 1. Product goals

- Let kids share physical books nearby.
- Make location, deposit, and daily rent required listing fields.
- Record deposit, rent, return, forfeit, and keep-the-book outcomes with one loan and deposit model.
- Show public trust signals: ratings both ways, and borrower history of books taken, returned, and forfeited.
- Keep pickup and return as in-person handoffs. The website coordinates; kids move the books.
- Moderate flags and damage claims, starting with Deepak and expanding to parent volunteers.

## 2. Actors

| Actor | Role |
| --- | --- |
| Kid (age 7+) | Signs up with phone OTP. Lists copies, searches nearby, borrows, chats, rates, flags, blocks, and favorites. |
| Owner | The kid who listed a copy. Picks from the waitlist, pauses or unpauses, confirms receipt on return. |
| Borrower | The kid who takes a copy. Agrees a loan length of at least 1 day, may request extensions while rent stays under the deposit. |
| Moderator | Deepak first. Later a pool of parent volunteers. Acts on flags and damage claims. |
| System jobs | Accrue daily rent, expire ignored borrow requests after 2 days, auto-release deposit after the 2-day owner-confirm SLA, auto-hide listings at 20 reports, send push and SMS. |

Kids act on their own accounts at launch. Parent volunteers appear in moderation. Parental approval of borrowing waits until a payment gateway is planned.

## 3. Confirmed product rules

These rules are the source of truth for schema, API, and UI.

### 3.1 Accounts and trust

- Minimum age is 7.
- Kids borrow themselves.
- No parental approval until a payment gateway is planned.
- Signup verifies a phone number with OTP.
- Public borrower history is visible to owners: books taken, returned, and forfeited.
- Ratings are public for both borrowers and owners, and visible to all.
- There is no hard trust threshold that blocks a borrow.
- New-borrower soft ranking: for accounts under one week old, high-deposit books sort lower. A “new borrower” badge is shown.
- Block works in both directions. The blocked party sees a generic message.
- Favorites / saved list is supported.

### 3.2 Listings

Each listing is one physical copy and records:

- Title (required)
- Author (required)
- Photo (optional)
- Category / genre
- Location coordinates
- Deposit amount (INR)
- Daily rent (INR)
- Owner
- Status: `available`, `unavailable`, or `paused`

Listing rules:

- Multiple owners can list the same title. Each copy is pinned to its own coordinates.
- A kid may create unlimited listings.
- The owner can pause and unpause a listing.
- Deposit and rent are locked once the listing is live, and editable when there is no active loan.
- If the owner deletes their account, active borrows run to completion. The listing is archived or hidden afterward.
- A listing stays visible after flags until a moderator acts. At 20 reports it is auto-hidden.

### 3.3 Search and waitlist

- Default search radius is a fixed 1 km. The borrower can extend the radius.
- Results can be shown as a map view or a distance-sorted list. The borrower toggles between them.
- If a copy is not free, borrowers can join a waitlist. The owner picks from the waitlist.

### 3.4 Loans

- A loan records start date and agreed days. Minimum agreed length is 1 day.
- Extensions are allowed while rent stays under the deposit.
- There is no cap on concurrent borrows per kid, as long as each borrow has its own deposit.
- One listing (one physical copy) has at most one active loan.
- Ignored borrow requests expire after 2 days.
- Borrowers pick up and return the book themselves.
- Chat is available for the loan and is retained forever after the loan ends.

### 3.5 Deposit and rent (phase one honor system)

- Currency is INR.
- In phase one the deposit is an honor-system promise flag. There is no payment processor.
- The loan and deposit model must allow a payment gateway later without a redesign.
- Rent accrues daily and is capped at the deposit.
- Early return: rent is pro-rated; the unused remainder of the deposit promise is released.
- Late return while accrued rent is still within the deposit: the owner keeps the full accrued rent.
- If the borrower never returns the book, or rent would exceed the deposit, the deposit is forfeited to the owner and the borrower keeps the book.
- The owner must confirm receipt before the deposit releases.
- If the owner does not confirm within 2 days, the deposit auto-releases to the borrower.
- Damage claims are handled by the parent moderator pool.

### 3.6 Notifications, language, platform, retention

- Notifications use a mix of push alerts and SMS.
- English only at launch.
- Website at launch. Working title is acceptable.
- Data retention is indefinite. No auto-delete. Chat is retained forever after the loan ends.

## 4. Domain model

### 4.1 Key entities

| Entity | Purpose | Key fields |
| --- | --- | --- |
| Account | Kid user, age 7+ | Phone (OTP-verified), display identity, created_at (for new-borrower window), status |
| BookListing | One physical copy | Title, author, optional photo, category/genre, coordinates, deposit_inr, daily_rent_inr, owner, status (`available` / `unavailable` / `paused`), archived flag |
| Borrower | Role of an account on a loan | Account id, public history counters: taken, returned, forfeited |
| Loan | One borrow of one listing | Listing, borrower, start date, agreed days, extensions, state, accrued rent |
| Deposit | Promise attached to a loan | Amount INR, honor_system_promise flag, state (`promised`, `released`, `forfeited`), gateway reference nullable for later |
| WaitlistEntry | Queue for a listing | Listing, borrower, created_at, owner-pick outcome |
| Rating | Public score after a loan | From account, to account, loan, score, visible to all |
| Block | Bidirectional hide | Blocker, blocked, created_at |
| Flag / Report | Moderation signal | Reporter, target listing or account, reason, created_at |
| ChatThread / ChatMessage | Loan conversation | Loan, participants, body, retained forever |
| Favorite | Saved listing | Account, listing |
| ModerationCase | Flag review or damage claim | Type, target, report count, status, moderator |
| Notification | Push or SMS | Account, channel, event, sent_at |

### 4.2 Listing status

- `available` — can be requested or waitlisted according to loan state.
- `unavailable` — on loan, or otherwise not borrowable.
- `paused` — owner paused the listing. Existing rules for active loans still apply.
- Archived / hidden — used after owner account deletion once active borrows finish, and after moderator hide or 20-report auto-hide.

### 4.3 Loan state machine

```
requested → accepted → active (start date set, agreed days running)
requested → expired (ignored for 2 days)
requested → declined
active → extension_requested → active (if rent stays under deposit)
active → return_marked → owner_confirm_pending
owner_confirm_pending → settled_returned (owner confirms, or 2-day SLA auto-release)
active → forfeited_kept (non-return, or rent would exceed deposit)
active → damage_review (damage claim → parent moderator pool)
```

### 4.4 Deposit state machine (honor system now, gateway later)

```
promised → released          (return settled, or 2-day SLA)
promised → forfeited         (non-return, or rent cap reached; borrower keeps book)
promised → held_for_review   (damage claim)
```

Phase one stores `honor_system_promise = true` and leaves gateway fields empty. A later gateway adapter authorizes, captures, and refunds against the same Deposit record. Loan states and settlement outcomes stay the same.

### 4.5 Invariants

- Title and author are required on every listing.
- Each listing has its own coordinates, deposit, and daily rent.
- Agreed days >= 1.
- Accrued rent never exceeds deposit.
- Extensions are rejected once rent would meet or exceed the deposit.
- Deposit and rent cannot change while a listing has an active loan.
- A blocked pair cannot start a new loan; the UI shows a generic message.
- New accounts (under 7 days) see high-deposit books ranked lower, with a “new borrower” badge.
- Chat, loans, ratings, flags, and history are retained indefinitely.

## 5. Suggested tech stack

| Layer | Recommendation | Why |
| --- | --- | --- |
| Website | Next.js (App Router) + TypeScript | Launch is a website; one codebase for pages and API. |
| API | Next.js Route Handlers | Enough for phase-one honor-system flows. |
| Database | PostgreSQL + PostGIS | Listings, loans, and 1 km nearby search. |
| Auth | Phone OTP provider suitable for India | Matches the confirmed signup rule. |
| Maps | MapLibre + OpenStreetMap, or Mapbox | Map view plus distance-sorted list. |
| Deposit (phase one) | Internal Deposit record with honor-system promise flag | No payment processor at launch. |
| Deposit (later) | Gateway adapter (India rails, INR) behind the same Deposit model | Swap-in without redesigning loans. |
| Notifications | Web push + SMS provider | Confirmed push and SMS mix. |
| Jobs | Cron worker or hosted job runner | Daily rent, 2-day request expiry, 2-day owner SLA, 20-report auto-hide. |
| Files | Object storage | Optional listing photos. |
| Hosting | Managed Postgres with PostGIS + website host | India launch, English UI. |

Store money as integer paise plus currency `INR`. Compute daily rent in India time (`Asia/Kolkata`) unless a listing later stores its own zone.

## 6. Build phases

The work is organized as six phases. Each phase lists main components, key entities, and what gets built.

### Phase 1 — Domain model and data schema

**Main components**

- Domain glossary and state machines for listing, loan, deposit, waitlist, block, flag, and moderation case.
- PostgreSQL schema with PostGIS.
- Migrations and seed data.
- Honor-system deposit fields, with nullable gateway columns reserved for later.

**Key entities**

- Account, BookListing, Borrower history, Loan, Deposit, WaitlistEntry, Rating, Block, Flag/Report, ChatThread, ChatMessage, Favorite, ModerationCase, Notification.

**What gets built**

- Tables, indexes, and foreign keys for every entity in section 4.
- Listing status enum: `available`, `unavailable`, `paused`.
- Required title and author; optional photo; category/genre; coordinates; deposit INR; daily rent INR; owner.
- Loan fields: start date, agreed days (min 1), extension count or extension records.
- Deposit fields: amount, `honor_system_promise`, state, nullable gateway ids.
- Geo index on listing coordinates.
- Unique active loan per listing.
- Report counter on listings for the 20-report auto-hide rule.
- Account `created_at` for the one-week new-borrower window.
- Seed fixtures: owners, borrowers (including one account under one week old), copies of the same title at different coordinates, paused listings, waitlist rows.

**Exit criteria**

- Schema migrates cleanly.
- Honor-system deposits can be stored with no payment processor.
- Gateway columns exist and stay unused.
- Invariants in section 4.5 are expressible as constraints or documented checks.

### Phase 2 — Backend API

**Main components**

- Phone OTP signup and session auth.
- Age gate: reject signup under 7.
- Listing, waitlist, loan, deposit-promise, rating, block, favorite, chat, and history APIs.
- Authorization for owner vs borrower vs moderator.
- Jobs: daily rent, request expiry at 2 days, owner-confirm SLA at 2 days.

**Key entities**

- Account, BookListing, Loan, Deposit, WaitlistEntry, Rating, Block, Favorite, ChatMessage, Borrower history.

**What gets built**

- Signup and login with phone OTP. No parental-approval step.
- Create, edit, pause, and unpause listings. Lock deposit and rent while a loan is active; allow edits when no active loan.
- Unlimited listings per kid. Same title allowed for multiple owners, each with its own coordinates.
- Borrow request with agreed days >= 1. Concurrent borrows allowed per kid, each with its own deposit promise.
- Ignore path: request expires after 2 days.
- Waitlist join; owner picks a borrower from the waitlist.
- Accept request → create Loan + Deposit with `honor_system_promise`.
- Daily rent accrual, cap at deposit, extension while rent stays under deposit.
- Early return pro-rates rent. Late return within deposit keeps full accrued rent for the owner.
- Owner confirm receipt releases deposit. After 2 days with no confirm, auto-release to borrower.
- Non-return or rent exceeding deposit: forfeit deposit to owner, borrower keeps the book, listing stays unavailable / closed for that copy.
- Public ratings both ways. Public borrower history: taken, returned, forfeited.
- Block in both directions; generic error message.
- Favorites add/remove/list.
- Chat send/list; messages retained after loan end.
- Owner account deletion: active borrows continue; listings archived or hidden afterward.
- New-borrower flag for accounts under one week old.

**Exit criteria**

- A kid aged 7+ can sign up with OTP, list a copy, and another kid can request, borrow, extend, return, and rate through the API.
- Deposit settlement follows honor-system rules, including the 2-day owner SLA.
- No payment processor is called.

### Phase 3 — Maps and location search

**Main components**

- Coordinate capture when listing a copy.
- Nearby search with default radius 1 km, borrower-extendable.
- Map view and distance-sorted list, with a toggle.
- Distance calculation from borrower location to each copy’s coordinates.

**Key entities**

- BookListing (coordinates, status), search query (center, radius, sort).

**What gets built**

- Owner sets coordinates for each copy. Two copies of the same title can sit at different pins.
- `nearby` search defaults to 1 km. Borrower can extend the radius.
- Results exclude paused, archived, hidden, and blocked-owner listings as required by other rules.
- Map payload: pins for matching copies.
- List payload: same matches sorted by distance.
- New-borrower soft ranking applied on top of search: high-deposit books sort lower for accounts under one week old.
- Distance shown on list cards.

**Exit criteria**

- Default search returns copies within 1 km.
- Extending the radius returns farther copies.
- Map and list show the same result set in different layouts.
- Each copy appears at its own coordinates.

### Phase 4 — Deposit holding (honor system now, gateway later)

**Main components**

- Deposit promise service.
- Rent and settlement calculator.
- Gateway adapter interface, unimplemented in phase one.
- Damage-claim hold path into moderation.

**Key entities**

- Deposit, Loan, BookListing, ModerationCase.

**What gets built**

- On loan accept: create Deposit in INR with `honor_system_promise = true`. No processor authorization.
- Track promised, released, and forfeited states.
- Settlement on confirmed return: pro-rated rent on early return; full accrued rent on late return within the cap; remainder released.
- Owner confirm required before release. Job auto-releases to the borrower after 2 days.
- Cap or non-return: mark deposit forfeited to the owner; record that the borrower keeps the book.
- Damage claim: move deposit to review for the parent moderator pool.
- Adapter interface for a future gateway: `promiseOrAuthorize`, `release`, `forfeit`, `refundRemainder`. Phase one implementation only flips honor-system flags.
- Loan and Deposit tables stay the same when the gateway is added. Parental approval is planned together with that gateway, not in this phase.

**Exit criteria**

- Every money outcome in section 3.5 can be recorded without a processor.
- A later gateway can attach to Deposit without changing Loan states.
- Currency on every deposit row is INR.

### Phase 5 — Frontend flows

**Main components**

- English website screens for signup, listing, search, waitlist, loan, chat, ratings, favorites, history, and notifications.
- Map / list toggle.
- New-borrower badge and soft ranking in search results.
- Working title in the header. Final branding later.

**Key entities**

- UI reads API DTOs for Account, BookListing, Loan, Deposit, WaitlistEntry, Rating, Favorite, ChatMessage, borrower history.

**What gets built**

- Phone OTP signup. Age 7+ check. No parent-approval screen.
- List a copy: title, author, optional photo, category/genre, coordinates, deposit, daily rent.
- Pause / unpause. Edit deposit and rent only when no active loan.
- Search: default 1 km, control to extend radius, map view, distance-sorted list, toggle.
- High-deposit books sorted lower for new borrowers; “new borrower” badge visible.
- Borrow request with agreed days (min 1). Waitlist when the owner must pick.
- Owner inbox: accept, decline, pick from waitlist. Ignored requests show expiry at 2 days.
- Active loan: start date, agreed days, rent so far, deposit cap, extension request while under the cap.
- Return flow: borrower marks return; owner confirms receipt; 2-day SLA countdown; auto-release copy.
- Forfeit / kept-book outcome screens.
- Chat on the loan, still readable after the loan ends.
- Public ratings both ways. Public borrower history for owners.
- Favorites / saved list.
- Block action with generic message on the blocked side.
- Push and SMS preference / delivery for loan and moderation events.
- Concurrent borrows listed separately, each with its own deposit.

**Exit criteria**

- A kid can complete list → search → borrow → return → rate on the website in English.
- Map and list toggle works at the default 1 km radius and at an extended radius.
- Honor-system deposit states are visible. No payment checkout appears.

### Phase 6 — Moderation and safety for kids

**Main components**

- Flag / report on listings and accounts.
- Moderator console for Deepak, later parent volunteers.
- Damage-claim queue for the parent moderator pool.
- Auto-hide job at 20 reports.
- Block enforcement.
- Safety copy for in-person pickup and return.

**Key entities**

- Flag/Report, ModerationCase, BookListing, Account, Block, Deposit, Loan, ChatMessage.

**What gets built**

- Any signed-in kid can flag a listing or account.
- Flagged books stay visible until a moderator acts.
- At 20 reports, the listing is auto-hidden.
- Deepak is the first moderator. The console supports adding parent volunteers later.
- Damage claims route to the parent moderator pool, including after that pool exists.
- Moderator actions: hide listing, dismiss flags, resolve damage claim, record outcome on the deposit and loan.
- Chat retained forever is available to moderators for a case.
- Block in both directions hides interaction and shows a generic message.
- Public ratings and borrower history remain visible as trust signals. No hard trust cutoff.
- New-borrower badge remains a soft signal only.
- Notifications: push and SMS for flag outcomes, damage-case updates, and auto-hide.
- Data retention stays indefinite; moderation does not auto-delete records.

**Exit criteria**

- A flagged listing stays visible after 1 report and hides at 20 reports or when a moderator acts.
- A damage claim can be opened and resolved by a moderator.
- Deepak can moderate without a parent-volunteer pool existing yet.

## 7. Cross-cutting design notes

### 7.1 Honor system and later gateway

Phase one records a promise. The Deposit entity already has state and nullable gateway fields. Adding a processor later changes the adapter, and adds parental approval at that time. Loan settlement rules stay: daily rent, cap at deposit, owner confirm, 2-day SLA, forfeit and keep.

### 7.2 One copy, one listing

Same title, many owners, many pins. Search ranks copies, not titles. Waitlist and loans attach to a listing id.

### 7.3 Soft trust only

Owners see history and ratings. New borrowers are ranked lower on high-deposit books and badged. No score blocks a borrow.

### 7.4 Retention

Accounts, chats, loans, ratings, flags, and coordinates history are kept indefinitely. There is no auto-delete job.

### 7.5 Out of scope for launch

- Payment gateway checkout and parental approval.
- Languages other than English.
- Native mobile apps.
- Final branding.
- Courier delivery.

## 8. Build order

1. Phase 1 — domain model and data schema  
2. Phase 2 — backend API  
3. Phase 3 — maps and location search  
4. Phase 4 — honor-system deposit holding, gateway-ready  
5. Phase 5 — website flows  
6. Phase 6 — moderation and safety  

Phase 5 can start against phase 2 and 3 APIs while phase 4 settlement jobs land. Phase 6 needs flags, listings, and deposit review states from phases 1, 2, and 4.

## 9. Acceptance scenarios

1. **Signup:** A 7-year-old signs up with phone OTP and can borrow without parental approval.  
2. **List copies:** Two owners list the same title at different coordinates. Both appear as separate copies.  
3. **Search:** Default results are within 1 km. The borrower extends the radius and toggles map vs distance-sorted list.  
4. **New borrower:** An account under one week old sees high-deposit books sorted lower and a “new borrower” badge.  
5. **Waitlist:** Owner picks a borrower from the waitlist.  
6. **Expiry:** An ignored borrow request expires after 2 days.  
7. **Loan:** Agreed days at least 1. Extension succeeds while rent stays under deposit and fails at the cap.  
8. **Early return:** Rent is pro-rated. Owner confirm releases the deposit.  
9. **Owner silent:** Two days after return with no owner confirm, deposit auto-releases to the borrower.  
10. **Late return within cap:** Owner keeps full accrued rent.  
11. **Forfeit:** Non-return or rent exceeding deposit forfeits the deposit to the owner; borrower keeps the book.  
12. **Concurrent borrows:** One kid holds two loans, each with its own deposit.  
13. **Pause:** Owner pauses a listing; it leaves available search.  
14. **Account deletion:** Active borrows finish; listings archive or hide afterward.  
15. **Ratings and history:** Ratings are public both ways. Owners see books taken, returned, and forfeited.  
16. **Block:** Either side can block; the other sees a generic message.  
17. **Flags:** Listing stays visible after reports until a moderator acts, and auto-hides at 20 reports.  
18. **Chat:** Messages remain readable after the loan ends.  
19. **Damage:** Claim goes to the parent moderator pool.  
20. **Currency and language:** Amounts are INR. UI is English. No payment processor is invoked.

## 10. Resolved Decisions

The forty grilling questions are resolved by Deepak’s confirmed decisions.

1. **Minimum age.** Minimum age is 7. Kids borrow themselves. No separate upper age cutoff was set for launch.
2. **Age verification.** Signup uses phone number OTP verification. Age 7 is enforced as an account rule.
3. **Parental consent.** No parental approval until a payment gateway is planned.
4. **Guardian identity.** No guardian identity check at launch. Kids act on their own OTP-verified accounts.
5. **Adults.** Launch accounts are self-serve for users aged 7 and up. Kids borrow themselves. There is no guardian-operated borrowing role at launch.
6. **How coordinates are set.** Each listing stores location coordinates. Each copy is pinned to its own coordinates.
7. **Public location display.** Search uses a map view and a distance-sorted list. Default radius is 1 km. Coordinates are listing fields used for that search.
8. **When coordinates are used.** Nearby search and pickup use the listing coordinates. No delayed-reveal rule was added.
9. **Home vs public pickup.** Each copy is pinned to its own coordinates. No public-place-only restriction was adopted.
10. **Deposit hold.** Phase one uses an honor-system promise flag. No payment processor.
11. **Whose payment method.** No payment method at launch. The deposit is a promise on the loan.
12. **Failed authorization.** Not applicable in phase one. A later gateway must fit the same Deposit model.
13. **Forfeited deposit destination.** The deposit is forfeited to the owner.
14. **Book after forfeit.** The borrower keeps the book.
15. **Release timing.** Owner must confirm receipt before the deposit releases. If the owner does not confirm within 2 days, the deposit auto-releases to the borrower. Forfeit follows the cap and non-return rules.
16. **Currency.** INR. India launch.
17. **Payment rails.** None in phase one. Architecture must allow a payment gateway later without redesigning loan and deposit.
18. **Cash vs hold.** Phase one is honor system. No digital processor hold.
19. **Who decides disputes.** Damage claims are handled by the parent moderator pool. Deepak moderates first, then parent volunteers.
20. **Evidence and deadline.** Damage claims go to that moderator pool. Chat is retained forever and is available for review. Owner-confirm SLA is 2 days.
21. **Default outcome.** If the owner does not confirm receipt within 2 days, the deposit auto-releases to the borrower. Cap and non-return forfeit to the owner.
22. **Listing standard.** Title and author required. Photo optional. Category/genre recorded. No extra condition-grade list was adopted.
23. **Damage policy.** Damage claims are handled by the parent moderator pool. Rent remains capped at the deposit.
24. **Unusable book.** Treated as a damage claim for the parent moderator pool, unless the book is not returned, in which case the non-return forfeit rule applies.
25. **Maximum borrow duration.** Loan has agreed days, minimum 1. Extensions allowed while rent stays under the deposit. The deposit cap is the hard money limit.
26. **Extensions.** Allowed while rent stays under the deposit.
27. **Multiple active borrows of one copy.** One listing is one physical copy and has one active loan. A kid may hold concurrent borrows of different copies, each with its own deposit. No per-kid concurrent cap.
28. **Multiple copies.** Each copy is its own listing with its own coordinates. Multiple owners may list the same title.
29. **Listing review.** Flagged books stay visible until a moderator acts. Auto-hide at 20 reports. Pre-publish approval was not adopted.
30. **Inappropriate content.** Users flag/report. Moderators act. Listings auto-hide at 20 reports.
31. **Reporting.** Flag/Report is in the model. No guardian notification at launch, because there is no parental-approval flow yet.
32. **Moderation response time.** Deepak moderates first. No separate hour SLA was set. Owner-confirm SLA is 2 days. Request expiry is 2 days.
33. **Stored kid data.** Phone number for OTP, account age/created time, listings, loans, deposits, chat, ratings, blocks, flags, favorites, and history. Retention is indefinite.
34. **Public data.** Ratings both ways are public. Borrower history (taken, returned, forfeited) is visible to owners. New-borrower badge is shown.
35. **Retention and deletion.** Indefinite retention. No auto-delete. Chat retained forever after the loan ends. Owner account deletion lets active borrows finish, then archives or hides listings.
36. **Third parties.** Launch notifications use push and SMS. No ads program was adopted. Data retention remains indefinite.
37. **Legal regime.** India launch, INR, English website. No additional named-statute program was added beyond those launch constraints.
38. **Rent day-count.** Rent accrues daily. Minimum loan is 1 day. Early return is pro-rated.
39. **Non-return timer.** Non-return forfeits the deposit to the owner and the borrower keeps the book. Ignored requests expire after 2 days. Owner confirm SLA is 2 days.
40. **Platform fees.** No platform fee was adopted. Phase one has no payment processor.

Implementation can start at phase 1 with these decisions locked.
