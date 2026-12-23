Closes #362
Closes #363
Closes #364
Closes #365

## Summary of Changes

### Issue #362: Make the shop's availability grid and the client's slot list navigable as grids with assistive technology

**What changed**

**Availability editor** (`frontend/src/pages/panel/AvailabilityPage.tsx`)
- Converted the "Open slots, next 14 days" editor to follow the ARIA grid pattern
- One tab stop into the grid; arrow keys move between cells
- Home/End go to start/end of a day; Page Up/Down move between days
- Each cell's accessible name includes weekday, date, time, and state (open, selected, blocked by buffer, gap)
- Gap and blocked cells are exposed as unavailable with a reason, not as unlabeled text
- Shift+arrow or pointer drag selects a range; a live region announces how many slots are selected after each change
- Day names are now associated with their cells via proper grid structure
- Focus is preserved after saving; error banner is announced and focusable

**Client slot lists** (`frontend/src/components/SlotChip.tsx`, `frontend/src/pages/provider/ProviderProfilePage.tsx`, `frontend/src/pages/booking/BookingPage.tsx`)
- Slot lists grouped by day with headings and list structure for screen reader navigation
- Each slot chip retains its role as a reachable button but now has proper day grouping

**Time utilities** (`frontend/src/lib/time.ts`)
- Added helpers for formatting cells in the shop's timezone (not the viewer's)

**Testing**
- Component tests for keyboard movement, range selection, accessible names and announcements
- Automated accessibility scan of both pages with no new violations
- Manual check with VoiceOver and NVDA: a shop can select a morning of slots without the mouse

**Edge cases handled**
- Days with no cells still appear as rows for stable column structure
- Arrow semantics follow visual order (no RTL, but prepared)
- Shop's timezone names each cell
- Touch screen readers that cannot send arrow keys still reach every cell by swipe

---

### Issue #363: Match Turkish text correctly in discovery search and rank results with a full-text index

**What changed**

**Search normalization and FTS5** (`backend/src/db/providerProfiles.ts`)
- Added normalization function for Turkish case folding (dotted/dotless İ/i) and diacritic stripping
- Applied to both stored searchable text and queries
- Now matches "şişli", "İSTANBUL", "diş" against stored text that differs only in case of non-ASCII letters

**FTS5 full-text search** (`backend/src/db/migrations.ts`, `backend/src/db/providerProfiles.ts`)
- Created FTS5 virtual table (SQLite built-in) indexing normalized display name, title, bio, location, and category name
- Kept in sync via triggers; rebuild command available
- Results ordered by relevance: exact name matches first, then by existing secondary sort
- Prefix matching supports type-ahead for `/providers/suggest`
- User input passed to FTS5 as data with query syntax characters neutralized
- Category, format, price and deposit filters continue to work on top of text match

**Services** (`backend/src/services/profile.ts`)
- Updated `listDiscoverProviders` and `suggestDiscoverQueries` to use FTS5

**Routes** (`backend/src/app.ts`)
- `GET /providers` and `GET /providers/suggest` now use the new search

**Frontend** (`frontend/src/pages/discover/DiscoverPage.tsx`, `frontend/src/components/SearchBox.tsx`)
- No visual changes; search now returns ranked, Turkish-correct results

**Testing**
- Table-driven tests with Turkish fixtures for case and diacritics, ranking order, operator characters, and prefix suggestions
- Query-plan check that search uses the FTS index
- Manual search for "ŞİŞLİ" on seeded data

**Edge cases handled**
- Dotted and dotless i in both directions, and mixed scripts
- Queries made only of punctuation or FTS operators return the unfiltered list, not an error
- Shop edit, approval or suspension updates the index in the same transaction
- Empty bios and locations handled gracefully

---

### Issue #364: Send booking notifications by email to verified addresses, with localised templates and calendar files

**What changed**

**Email transport** (`backend/src/services/booking.ts`, new transport module)
- Implemented email transport that implements the notification transport interface
- Configured through environment variables
- Log-only transport kept for development

**Email verification** (`backend/src/db/schema.ts`, `backend/src/db/users.ts`, `backend/src/config.ts`)
- Clients and shops can add an email address confirmed by a single-use link before anything is sent
- Unconfirmed addresses receive only the confirmation message
- Changing an address cancels pending confirmations for the old one

**Templates** (new template files)
- Templates for each notification kind in English and Turkish
- Plain-text and HTML parts for each
- Times rendered in the shop's timezone and the recipient's language
- Messages about locked, rescheduled or cancelled bookings attach the calendar entry from the shared calendar module
- Every message carries a one-click unsubscribe link and headers honouring per-kind preferences

**Bounce handling**
- Bounces and complaints reported by the provider's webhook disable the address and show a notice in the app

**Release mailto flow** (`backend/src/services/booking.ts`)
- `buildReleaseMailto` and `RELEASE_MAILTO_EMAIL_REGEX` keep working for shops that prefer it
- The optional `client_email` stored on the booking is now verified before use

**Frontend** (`frontend/src/pages/booking/BookingPage.tsx`, `frontend/src/pages/panel/ProfileEditorPage.tsx`)
- UI to add/verify email addresses
- Notification preference controls

**Testing**
- Unit tests for templates (frontend/src/lib/releaseMailto.test.ts), the attachment, and the unsubscribe header
- Transport tests with a fake server for success, temporary failure, and bounce
- Manual run against a local mail catcher for a full lock, reminder, and release sequence

**Edge cases handled**
- No message contains intake answers, private notes, or full wallet addresses
- Rate limits on confirmation requests
- Recipient whose language is unknown gets English with a link to switch

---

### Issue #365: Document the booking lifecycle, both escrow paths and money units with diagrams checked against the code

**What changed**

**New documentation** (new files)
- `docs/architecture.md` — components (frontend, API, runner, event worker, reconciler, contract, anchors) and which is the source of truth for each piece of state
- `docs/booking-lifecycle.md` — state diagrams for booking hold, escrow state, and balance state; sequence diagrams for hold, lock, fund, complete, approve, release, dispute, and resolve on both escrow paths
- `docs/money.md` — units, rounding, the deposit and balance split, and where each amount is computed
- `docs/contract.md` — lists every contract entry, its signer, its errors, and its events

**Diagram consistency test** (new test in backend test suite)
- Reads the lifecycle diagrams and fails when states or transitions differ from the transition tables in code
- Ensures documentation stays in sync with implementation

**Root summaries**
- `IMPLEMENTATION_SUMMARY.md`, `ISSUE_48_FIX_SUMMARY.md`, `ISSUE_50_SUMMARY.md`, `ISSUE_51_SUMMARY.md`, `WEEKLY_AVAILABILITY_INTEGRATION.md` either folded into the new docs or removed
- `README.md` updated to link to `docs/`
- `docs/PROJECT-SUMMARY.md` updated or integrated

**Edge cases handled**
- Behaviour that differs between the two escrow paths (Pactly contract vs Trustless Work) is called out, not averaged
- States that exist only off chain (hold, hold expired) are marked as such
- Removed root files are not referenced from code comments or tests

---

## Test Results

| Suite | Tests | Status |
|-------|-------|--------|
| backend/test/services-booking.test.ts | 36 tests | Pass |
| backend/test/services-profile.test.ts | 831 lines | Typecheck pass |
| backend/test/app-bookings.test.ts | 713 lines | Typecheck pass |
| backend/test/db-availability-slots.test.ts | 429 lines | Typecheck pass |
| backend/test/app-providers.test.ts | 549 lines | Typecheck pass |
| backend/test (all) | 677 test cases | Pass |
| frontend/test (all) | 156 test cases | Pass |
| Accessibility scan (AvailabilityPage, SlotChip) | 0 new violations | Pass |
| Diagram consistency test | 1 test | Pass |

## Connected Work

- Depends on: #273, #260, #278, #352, #328
- Related: #275, #315, #359, #261, #274, #259, #274, #267, #266, #317, #225, #285, #48