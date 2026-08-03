# cointrail.d — Product Requirements Document & Implementation Roadmap

**Document type:** Implementation-ready PRD (derived from source spec: "cointrail.d — Problem statement / spec for a contracted developer", Draft v1)
**Prepared by:** Staff Software Architect / Technical Product Manager
**Status:** Draft v1 (engineering-ready)
**Source doc scope note (carried forward):** The source document is explicitly a *top-level* spec. Screen-by-screen UX behavior for Transaction entry, Account management, Reconciliation, Budgeting, Recurring transactions, Import/Export mapping, Reporting, and Friend-splitting are called out in the source as **deferred to separate follow-up docs**. Everywhere this PRD needs a decision that those follow-up docs would normally supply, it is explicitly flagged under **Assumptions** (Section 15) rather than silently decided.

---

# 1. Product Overview

## 1.1 Project Summary
cointrail.d is a personal, local-first expense-tracking mobile application for Android and iOS. Underneath a simple, fast, everyday UI (log a purchase, see where money goes, set a budget), the app is powered by a **strict double-entry bookkeeping engine**, so every number in the app is mathematically guaranteed to be correct and auditable. The user should never need to understand debits/credits to use the app day-to-day — the engine enforces correctness invisibly.

The app is built with Kotlin Multiplatform (KMP) and Compose Multiplatform (CMP), sharing one Kotlin codebase across Android and iOS, and stores all data locally on-device in an open, non-proprietary format. There is no server, no account system, and no network dependency for any core functionality.

## 1.2 Goals
1. **Speed of entry is the #1 priority.** Adding a transaction is the single most important interaction in the app and must be optimized above all else (fewest taps, smart defaults, accessible from anywhere).
2. **Correctness by construction.** Full double-entry bookkeeping underneath every transaction, so balances are always internally consistent and auditable.
3. **100% local-first.** No account, no server, no internet dependency for any core functionality.
4. **No vendor lock-in.** Data must be freely portable in and out of the app via open, standard file formats (CSV, QIF).

## 1.3 Target Users
- Individuals who want a private, no-account, no-cloud personal finance tracker.
- Users who want the rigor of "real" accounting (accurate, auditable numbers) without needing to know accounting terminology to use the app.
- Privacy-conscious users who do not want telemetry, ads, or their financial data leaving the device.
- Users with a multi-year transaction history who need the app to stay fast at scale.

## 1.4 Success Criteria
- A user can record a routine expense in a handful of taps, from a quick-add entry point reachable from anywhere in the app.
- The ledger is always balanced: it is structurally impossible to save a transaction where debits ≠ credits.
- The app functions fully with the device in airplane mode, on first launch, forever.
- A user can export their entire data set to CSV/QIF and reconstruct it elsewhere — no proprietary format lock-in.
- Account registers and reports remain responsive (no perceptible jank) with several years of history (thousands of transactions).
- No account creation, no login, no ads, and no telemetry are enabled by default anywhere in the product.

## 1.5 Core Principles (non-negotiable constraints from source spec)
These are treated as hard constraints throughout this PRD, not preferences:
- Strict double-entry ledger: every transaction must balance (sum of debits = sum of credits) — enforced at the domain layer, not just the UI.
- Exactly five account types are supported: **Asset, Liability, Income, Expense, Equity**. No custom or business account types.
- **Payees** are transaction metadata (who was paid / who paid), never accounts.
- **Tags** are a separate, optional, free-form, multi-select, cross-cutting label system that has zero effect on accounting — filtering/reporting only.
- Kotlin only (no Java, no hand-written Swift/Obj-C beyond what KMP itself requires).
- KMP + CMP targeting Android and iOS; no desktop/tablet-optimized layouts in v1 (phone form factor only).
- Full creative freedom on exact screens/wireframes — this PRD constrains functionality and data model, not visual layout, beyond "use Material You / Material 3 Adaptive sensibly."

---

# 2. Functional Requirements

Each module below traces directly to the source spec's numbered functional-requirements checklist (§6 of the source doc, items 1–29) and the accounting model constraints (§5 of the source doc).

## 2.1 Module: Transactions (Core Ledger & Entry)

**Purpose:** Let the user record financial activity as balanced double-entry transactions, through fast, simplified entry modes that hide the underlying accounting mechanics, while still supporting full manual control when needed.

**Features (source items 1–7):**
- Create, edit, and delete transactions, each composed of two or more balanced ledger lines ("splits").
- Simplified entry modes — **Expense**, **Income**, **Transfer** — so the common cases never require the user to think in raw debit/credit terms.
- A full split-transaction editor (toggle from simplified mode) for transactions touching more than two accounts.
- A quick-add flow reachable from anywhere in the app, pre-filled with sensible contextual defaults (e.g. last-used account, last-used category, today's date).
- Optional payee attachment on any transaction.
- Optional attachment of one or more tags on any transaction.
- Optional note/memo attachment on any transaction.

**User flow (representative, screens are implementer's choice per source doc):**
1. User triggers quick-add (global FAB / shortcut) from any screen.
2. Defaults to the most recently used simplified mode (Expense/Income/Transfer) with pre-filled account, date = today, and amount focus.
3. User enters amount, picks/confirms the other side of the transaction (category account for Expense/Income, destination account for Transfer), optionally sets payee, tags, note.
4. User may toggle to "Split" to add additional lines; app maintains a running "unbalanced remainder" indicator.
5. User saves; app validates and persists atomically.
6. Transaction appears in the relevant account register(s) immediately with updated running balances.

**Validation rules:**
- Sum of debit amounts must equal sum of credit amounts for a transaction (balance to zero) before save is allowed.
- A transaction must have at least two splits.
- Every split must reference an existing, non-archived (or explicitly allowed archived-for-historical-edit) account.
- Amount per split must be non-zero.
- Date is required; currency/amount precision must match the app's supported decimal precision (see Assumptions — currency handling not specified in source).
- Simplified modes (Expense/Income/Transfer) are UI-level conveniences that generate a valid 2-line (or n-line, for split within a simplified mode) balanced entry under the hood; they must never allow an unbalanced save.

**Edge cases:**
- User backs out of quick-add mid-entry — draft should not silently corrupt existing data; safe discard.
- Split transaction where remainder never reaches zero — block save, surface the imbalance clearly.
- Editing a transaction that touches an archived account — must remain editable/viewable for historical accuracy per source doc's account archive semantics (see §2.2).
- Deleting a transaction that has been reconciled — needs explicit confirmation (ties into Reconciliation module).
- Deleting a transaction that was created by a recurring schedule or import — must not corrupt the originating schedule/import batch's own state tracking.
- Very large numbers of splits in one transaction — UI must scale (scroll, not layout breakage).

**Dependencies:** Accounts module (every split needs a valid account), Payees, Tags, Reconciliation (status field on transaction/splits), Recurring Transactions (transactions may originate from a schedule), Import/Export (transactions may originate from an import).

---

## 2.2 Module: Accounts

**Purpose:** Let the user model their financial world as a hierarchy of accounts under the five fixed top-level types, and view balances/activity per account.

**Features (source items 8–11):**
- Create, edit, archive/delete accounts under the five supported top-level types (Asset, Liability, Income, Expense, Equity).
- Nested/hierarchical account structures (parent/child accounts).
- Account register: a running list of transactions plus running balance, per account.
- Current balance per account, plus rolled-up balances for parent accounts (sum of self + all descendants).

**User flow:**
1. User navigates to Accounts list, grouped by the five top-level types.
2. User creates a new account, selects a top-level type, optionally selects a parent account (must be same top-level type), names it.
3. User taps an account to open its register: chronological (or reverse-chronological) list of transactions touching that account, with a running balance column, and (for parent accounts) a rolled-up total inclusive of children.
4. User can archive an account (hides it from active pickers but preserves historical data/registers) or delete it (only if it has no transaction history, or per a chosen safe-delete rule — see Assumptions).

**Validation rules:**
- Account name required, unique within its parent/type scope (exact uniqueness scope is an Assumption — not specified in source).
- A child account's top-level type is implicitly inherited from its parent/root and cannot be changed independently.
- Cannot delete an account with existing transaction history without an explicit safeguard (reassign or block) — behavior to be proposed since not specified (see Assumptions).
- Archived accounts remain selectable/visible in historical contexts (existing transaction detail, reports) but are excluded from "new transaction" pickers by default.

**Edge cases:**
- Deep nesting (grandparent/parent/child) — rollup math must aggregate all descendant levels, not just direct children.
- Re-parenting an account that has children of its own — rollups must recompute correctly.
- Circular parent references — must be structurally prevented.
- Account with zero transactions — register shows empty state, balance = 0.
- Archiving an account that is referenced by an active recurring schedule or an active budget — must warn/handle gracefully.

**Dependencies:** Transactions (registers are derived from transaction splits), Budgeting (budgets target accounts), Reconciliation (per-account reconciled state), Reporting (net worth / spending-by-category read from accounts).

---

## 2.3 Module: Reconciliation

**Purpose:** Let the user confirm that recorded transactions match reality (e.g. a bank statement), and streamline that confirmation during CSV/QIF import.

**Features (source items 12–14):**
- Mark any transaction (or transaction split, scoped per-account) as **Reconciled** vs **Unreconciled**.
- Inline reconcile mode within the account register itself — no separate dedicated reconcile screen.
- Auto-mark imported transactions as reconciled when they match an existing entry (tie-in with Import/Export duplicate detection).

**User flow:**
1. From an account register, user enters "reconcile mode" inline (e.g. a mode toggle at the top of the register).
2. Each transaction row exposes a reconciled/unreconciled toggle (e.g. checkbox) directly in the list.
3. User toggles transactions as they confirm them against an external source (bank statement, etc.).
4. User exits reconcile mode; reconciled state persists per account (a given transaction can have independent reconciled state per side/account it touches — see Assumptions).

**Validation rules:**
- Reconciled state is tracked at the split level (one leg of a transaction can be reconciled for its account while the other leg, in a different account, is not yet) — flagged as an Assumption since the source doc doesn't specify split-level vs transaction-level granularity.
- Editing a reconciled transaction's amount/accounts should warn the user before allowing the change (protects reconciliation integrity) — Assumption, not explicitly specified.

**Edge cases:**
- Deleting a reconciled transaction — extra confirmation.
- Import matches an existing transaction that is already partially edited by the user — must not silently overwrite user data; auto-reconcile should only affect status, not overwrite existing user-entered fields — Assumption.
- Bulk-reconcile UX for large statement periods — must remain performant for a full month/quarter of activity.

**Dependencies:** Transactions (status field), Accounts (register is the reconcile surface), Import/Export (auto-reconcile-on-match).

---

## 2.4 Module: Budgeting

**Purpose:** Let the user set spending/income targets per account and track actual performance against them.

**Features (source items 15–17):**
- Create budgets against Expense accounts (and optionally Income accounts) over a defined period (e.g. monthly).
- Show actual-vs-budget progress per budgeted account.
- Roll over or reset budgets period-to-period — source doc explicitly delegates the default behavior choice to the developer ("developer to propose sensible default behavior").

**User flow:**
1. User creates a budget: selects one or more Expense (or Income) accounts, a target amount, and a period (e.g. calendar month).
2. App aggregates actual transaction activity against the budgeted account(s) for the current period and displays progress (e.g. amount spent / amount budgeted, remaining, over/under indicator).
3. At period rollover, the app applies the chosen rollover/reset policy (see Assumptions for proposed default).

**Validation rules:**
- Budget target amount must be a positive number.
- A budget must reference at least one valid, non-archived account at creation time.
- Budgeted accounts should typically be Expense-type leafs or parents (parent budgets aggregate children's actuals) — Assumption on exact rollup semantics since not specified.

**Edge cases:**
- Budget on a parent account whose children also have their own budgets — potential double counting; needs a defined aggregation rule (Assumption).
- Mid-period account archival — budget should not silently break; historical actuals must remain intact.
- Budget created partway through a period — first period is partial; needs a defined proration/no-proration rule (Assumption).

**Dependencies:** Accounts (budget targets), Transactions (actuals come from posted splits), Reporting (budget progress is itself a lightweight report).

---

## 2.5 Module: Recurring Transactions

**Purpose:** Let the user define a transaction template that automatically repeats on a schedule, reducing manual re-entry for regular income/expenses (rent, subscriptions, salary, etc.).

**Features (source items 18–20):**
- Define a transaction template that repeats on a schedule: daily, weekly, monthly, or custom.
- Auto-create the transaction when due, or prompt the user to confirm before creating it — source doc leaves the choice open ("auto-create **or** prompt-to-confirm") — flagged as an Assumption for which default the app ships with (proposed: prompt-to-confirm by default, since local-first apps typically can't guarantee background execution reliably, especially on iOS).
- Edit or cancel an existing recurring schedule.

**User flow:**
1. User creates a recurring template from an existing/new transaction, specifying frequency (daily/weekly/monthly/custom interval) and start date (optionally end date/occurrence count).
2. On each due date (checked on app open, since the app has no server-side scheduler), the app either auto-creates the transaction or surfaces a "Recurring transactions due" confirmation list.
3. User can edit the schedule (frequency, amount, accounts) or cancel it going forward, without altering already-created historical transactions from that schedule.

**Validation rules:**
- Underlying template must itself be a valid, balanced transaction shape.
- Frequency/interval must produce a well-defined next-due-date computation (handles month-end edge dates, e.g. "31st" in a 30-day month) — Assumption on exact resolution rule (proposed: clamp to last day of month).
- Custom schedules must resolve to a deterministic occurrence sequence.

**Edge cases:**
- App not opened for an extended period — multiple occurrences may be "due" at once on next open; must surface/create all missed occurrences, not just the most recent.
- Editing a schedule after some occurrences have already posted — only future occurrences are affected.
- Deleting an account referenced by an active recurring schedule — must warn/handle gracefully (mirrors Accounts module edge case).

**Dependencies:** Transactions (schedules generate real transactions), Accounts (schedule references accounts).

---

## 2.6 Module: Import / Export

**Purpose:** Guarantee data portability (no vendor lock-in) by supporting industry-standard CSV and QIF formats for both import and export, with sensible duplicate handling.

**Features (source items 21–25):**
- Import transactions from CSV, with a column-mapping step for columns that don't match the app's expected schema automatically.
- Import transactions from QIF.
- Export transactions/accounts to CSV.
- Export transactions/accounts to QIF.
- Sensible duplicate detection during import, to avoid double-importing the same transaction.

**User flow (import):**
1. User selects a CSV or QIF file from device storage.
2. For CSV: app attempts to auto-detect standard columns (date, amount, description, etc.); presents a mapping UI for any unmapped/ambiguous columns before proceeding.
3. App runs duplicate detection against existing transactions (see Validation rules) and flags likely duplicates for user review (skip / import anyway / merge).
4. User confirms; app imports the accepted rows as new balanced transactions (import target account + a resolved "other side" account, e.g. via payee/category mapping) and auto-marks matched-existing entries as reconciled (Reconciliation module tie-in).

**User flow (export):**
1. User selects scope (all data / date range / specific account(s)) and format (CSV or QIF).
2. App generates the file and hands it off via the platform's standard share/save mechanism.

**Validation rules:**
- CSV mapping step must require, at minimum, date and amount to be mapped before import can proceed; description/payee/category are recommended but the exact required-field set is an Assumption since the source doc doesn't enumerate the CSV schema (deferred to a follow-up doc per source §8).
- QIF import must handle the standard QIF transaction record format for at least the common financial fields (date, amount, payee, memo, category).
- Duplicate detection should compare on a reasonable fuzzy key (date, amount, and payee/description similarity) since exact-match-only would miss common real-world duplicates (bank re-exports with slightly different memo text) — exact algorithm is an Assumption, deferred to source §8's "CSV/QIF import mapping & conflict-resolution detail" follow-up doc.
- Export must produce files that are valid, standard, re-importable CSV/QIF (round-trip fidelity where the format allows).

**Edge cases:**
- Malformed/corrupt CSV or QIF file — must fail gracefully with a clear error, not crash.
- Very large import files (thousands of rows) — must remain responsive (progress indicator, chunked processing).
- Partial import failure (some rows valid, some invalid) — must report per-row results rather than all-or-nothing silently.
- Re-importing the same file twice — duplicate detection must catch it on the second pass.
- CSV with unusual delimiters/encodings — Assumption: support common delimiters (comma, semicolon) and UTF-8 at minimum for v1.

**Dependencies:** Transactions (import/export operate on transaction data), Accounts (export scoped by account; import creates/uses accounts), Reconciliation (auto-mark on match), Reporting (export of report-shaped data is out of scope unless explicitly reused from transaction export — see Out of Scope).

---

## 2.7 Module: Reporting

**Purpose:** Give the user visibility into their financial picture: where money went, what they're worth, and how actuals compare to budget — without requiring manual spreadsheet work.

**Features (source items 26–29):**
- Basic income-vs-expense report over a user-selectable date range.
- Net worth / balance-by-account-type report (Assets − Liabilities, and/or a breakdown by all five account types).
- Spending-by-category breakdown (i.e., by Expense account), chart-based where useful.
- Filtering reports by tag — **explicitly deferred, not required for v1**; the data model must be designed so this is not painful to add later.

**User flow:**
1. User navigates to Reports.
2. User picks a report type and a date range.
3. App aggregates transaction/split data live from the ledger (no separate pre-materialized "reporting database" required at this scale) and renders a summary (numbers) plus a chart where appropriate (e.g. pie/bar for category breakdown).

**Validation rules:**
- Date range must be valid (start ≤ end); default range is an Assumption (proposed: current month).
- Reports must only include posted (saved) transactions; there is no "draft" transaction state in this app per the source spec.

**Edge cases:**
- No transactions in the selected range — clear empty state, not a broken chart.
- Very large date ranges (multi-year) with thousands of transactions — aggregation must be efficient (pre-aggregated queries, not naive full-ledger scans in UI thread).
- Accounts with negative-normal balances (e.g. Liability, Income, Equity carry a natural credit balance) must be displayed with correct sign conventions in net worth calculations.

**Dependencies:** Transactions & Accounts (source of truth for all aggregation), Tags (future filter dependency — schema must support it now even though the filter UI is deferred).

---

## 2.8 Module: Payees (supporting entity)

**Purpose:** Track "who was paid / who paid" as transaction metadata, distinct from the account graph, per the source spec's explicit constraint that payees are not accounts.

**Features:**
- Create/select a payee when entering a transaction (free text with autocomplete against previously used payees, or an explicit lightweight payee entity — Assumption on whether payees are a first-class managed list or purely derived from transaction history; proposed: a first-class lightweight entity, auto-created on first use, to support features like "top payees" and consistent autocomplete).
- Attach an optional payee to any transaction.

**Validation rules:** Payee name is free text; no uniqueness constraint required beyond sensible case-insensitive autocomplete matching.

**Edge cases:** Renaming a payee should retroactively relabel historical transactions (since payee is metadata, not a snapshot value) — Assumption.

**Dependencies:** Transactions.

---

## 2.9 Module: Tags (supporting entity)

**Purpose:** Provide cross-cutting, free-form, multi-select labeling of transactions for filtering/reporting, with zero effect on the accounting engine.

**Features:**
- Create tags ad hoc (free-form) while entering a transaction.
- Attach one or more tags to any transaction.
- (Data-model only, per source item 29) support future filtering of reports by tag without requiring a schema migration later.

**Validation rules:** Tag name free text, case-insensitive de-dup on create (Assumption).

**Edge cases:** Deleting a tag that's in use — either soft-delete (keep on historical transactions) or cascade-remove; Assumption (proposed: detach from transactions, keep transactions intact).

**Dependencies:** Transactions.

---

## 2.10 Module: Settings

**Purpose:** Not explicitly enumerated as a feature list in the source doc, but required as an implementation-necessary hub for the app's stated non-functional guarantees (no telemetry by default, data portability) and basic app configuration.

**Features (implementation-necessary, not invented beyond what's needed to satisfy stated NFRs):**
- Access point for full data export (all accounts/transactions to CSV/QIF) — the concrete surface for the "no vendor lock-in" goal.
- Access point for CSV/QIF import.
- Theme/appearance info (Material You dynamic color is system-driven, so likely no manual theme picker needed beyond a possible light/dark override) — Assumption, minimal-scope.
- App info (version, licenses) — standard implementation necessity, not a feature request.

**Dependencies:** Import/Export module.

---

# 3. In Scope

Everything below **will** be built for v1, exhaustively enumerated:

**Core ledger / accounting engine**
- Strict double-entry transaction engine with balance validation (debits = credits enforced at domain layer).
- Five fixed account types: Asset, Liability, Income, Expense, Equity.
- Hierarchical (parent/child) accounts.

**Transactions**
- Create/edit/delete transactions with 2+ balanced splits.
- Simplified Expense / Income / Transfer entry modes.
- Full manual split-transaction editor.
- Global quick-add flow with contextual smart defaults.
- Optional payee, tags (multi-select), and note/memo per transaction.

**Accounts**
- Account CRUD (create, edit, archive, delete).
- Per-account register (transaction list + running balance).
- Rolled-up balances for parent accounts.

**Reconciliation**
- Reconciled/Unreconciled status.
- Inline reconcile mode inside the account register (no separate screen).
- Auto-mark-reconciled on matched import.

**Budgeting**
- Budget creation against Expense (and optionally Income) accounts, over a defined period.
- Actual-vs-budget progress display.
- Rollover/reset policy period-to-period (developer-proposed default, documented in this PRD's Assumptions).

**Recurring transactions**
- Recurring transaction templates (daily/weekly/monthly/custom).
- Auto-create-or-confirm flow when a schedule comes due.
- Edit/cancel an existing schedule.

**Import/Export**
- CSV import with column-mapping step.
- QIF import.
- CSV export.
- QIF export.
- Duplicate detection during import.

**Reporting**
- Income vs. expense report, selectable date range.
- Net worth / balance-by-account-type report.
- Spending-by-category (Expense account) breakdown with charts.
- Data model support (schema only) for future tag-based report filtering.

**Payees & Tags**
- Payee entity + attachment + autocomplete.
- Tag entity + multi-select attachment.

**Cross-cutting**
- Material You / Material 3 Adaptive theming.
- Fully offline, local-only data storage in an open/inspectable format.
- No account/login system anywhere in the app.
- Settings surface for import/export access and app info.

---

# 4. Out of Scope

**Explicitly excluded per source doc (§3, Non-goals):**
- Business accounting features: invoicing, payroll, tax forms, multi-currency consolidation for businesses.
- Cloud sync / multi-device sync / any server component.
- Desktop or tablet-optimized layouts (phone form factor only for v1).
- Investment/stock tracking.
- Loan amortization schedules.

**Explicitly deferred to future/separate docs (source §8) — not implemented in v1 beyond the data-model accommodations called out above:**
- Fine-grained transaction entry UX/validation spec beyond what's derivable from the functional checklist.
- Fine-grained account management UX spec.
- Fine-grained reconciliation flow spec.
- Fine-grained budgeting rules spec (rollover behavior, alerts/warnings) beyond the developer-proposed default in this PRD.
- Fine-grained recurring transaction rules spec.
- Fine-grained CSV/QIF import mapping & conflict-resolution spec beyond the baseline mapping/duplicate-detection built in v1.
- Fine-grained reporting spec (exact report types beyond the three named, chart types, advanced filters).
- **Friend-splitting / bill-splitting** — mentioned only as an aspirational "eventually" in the source doc's intro; not part of the functional requirements checklist and not built in v1.
- Tag-based filtering of reports (schema supported, UI/feature deferred).

**Future Enhancements (see also Section 13):**
- Friend/bill splitting.
- Tag-based report filtering UI.
- Multi-currency support for personal (non-business) use.
- Cloud backup/sync (would be a deliberate, opt-in future architecture change — conflicts with "no server" v1 principle unless designed as pure user-controlled backup, e.g. to user's own cloud drive).
- Tablet/desktop-adaptive layouts (leveraging the Material 3 Adaptive foundation already in place).
- Budget alerts/notifications.
- Investment/asset tracking beyond simple Asset accounts.

---

# 5. Non-Functional Requirements

## 5.1 Performance
- Account registers and reports must remain responsive with several years of personal transaction history (thousands of transactions) — source doc's explicit performance bar.
- List rendering must be virtualized/paginated (no full in-memory render of unbounded transaction lists).
- Report aggregation must use indexed database queries, not full-table scans performed in application code.
- Quick-add flow must open and be ready for input with no perceptible delay (this is the app's #1 stated priority interaction).

## 5.2 Security
- No account/login means no server-side credential risk; on-device data is the entire attack surface.
- Data at rest: local database file; OS-level app sandboxing is the primary protection. (Source doc does not require app-level encryption; treated as an Assumption/Open Question — see Section 15.)
- No network calls for core functionality; the app should not silently request network permissions it doesn't need.

## 5.3 Scalability (device-local sense, not server sense)
- Schema and query design must scale to "several years of thousands of transactions" without redesign — this is the explicit scale target, not a hypothetical.
- Import of large CSV/QIF files (thousands of rows) must not block the UI thread or run out of memory.

## 5.4 Offline Behavior
- The app must be fully usable with zero internet connectivity, always — this is a hard requirement, not a degraded-mode fallback. There is no "online mode" to fall back from.

## 5.5 Accessibility
- Use Material 3 / Material You components, which carry baseline accessibility support (contrast, touch target sizing, screen reader semantics) — not explicitly detailed in source doc beyond "good Material You / mobile UX judgment," so treated as a standard engineering bar rather than a bespoke requirement.
- Support system font scaling and dark/light theme (dynamic color) without layout breakage.

## 5.6 Error Handling
- No silent data loss: transaction save failures, import failures, and export failures must always surface a clear, actionable message to the user.
- Import must report partial success/failure per-row rather than opaque all-or-nothing failures.
- Domain-layer invariant violations (e.g., an attempt to persist an unbalanced transaction) must be impossible to bypass from the UI layer — enforced at the repository/domain boundary, not just client-side form validation.

## 5.7 Reliability
- Double-entry invariants (balance, valid account references) must be enforced transactionally at the database layer (atomic writes) so a crash mid-save can never leave a partially-written, unbalanced transaction.
- Recurring-schedule due-date checks must be idempotent — reopening the app repeatedly must never duplicate an already-created occurrence.

## 5.8 Testing
- Domain layer (ledger balancing, account rollups, recurring schedule date math, import duplicate detection) must have comprehensive unit test coverage, since these are the "must always be correct" invariants of the product.
- Repository layer tested against the real local database engine (not mocked) to catch schema/query issues.
- UI layer tested via Compose UI tests for critical flows (quick-add, split editor, reconcile mode).
- Import/export round-trip tested (export then re-import produces equivalent data).

## 5.9 Maintainability
- Kotlin-only, shared business logic across Android/iOS via KMP, to avoid duplicated platform-specific logic and its associated drift risk.
- Clear domain/data/UI layering (Section 6) so future follow-up specs (per source §8) can be implemented without re-architecting.
- Schema designed up front to accommodate known-future features (tag-filtered reports) without a breaking migration.

---

# 6. Technical Architecture

## 6.1 High-Level Architecture
cointrail.d follows a standard **Clean Architecture / layered MVVM** approach adapted for Kotlin Multiplatform, structured to maximize shared code between Android and iOS while keeping platform-specific code minimal (ideally limited to platform entry points and any unavoidable platform API bridges).

```
┌───────────────────────────────────────────────┐
│                   UI Layer                     │
│   Compose Multiplatform screens + ViewModels    │
│   (androidMain / iosMain hosts only)            │
├───────────────────────────────────────────────┤
│                 Domain Layer                    │
│  Use cases, ledger rules, validation, models    │
│              (commonMain, pure Kotlin)          │
├───────────────────────────────────────────────┤
│                 Data Layer                      │
│   Repositories, DB (SQLDelight/Room KMP),       │
│   CSV/QIF import-export, mappers                │
│              (commonMain + platform drivers)    │
└───────────────────────────────────────────────┘
```

This is a **local-first, single-process, single-device application** — there is no client/server split. "Data flow" below describes on-device flow only (see Section 8 for the explicit justification of why no API layer exists).

## 6.2 Folder Structure (representative, KMP convention)

```
cointraild/
├── composeApp/                     # shared UI module (CMP)
│   ├── commonMain/
│   │   ├── ui/
│   │   │   ├── transactions/       # quick-add, split editor, entry modes
│   │   │   ├── accounts/           # account list, register, editor
│   │   │   ├── reconcile/          # inline reconcile mode
│   │   │   ├── budgets/
│   │   │   ├── recurring/
│   │   │   ├── importexport/
│   │   │   ├── reports/
│   │   │   ├── settings/
│   │   │   └── common/             # shared components, theme
│   │   ├── navigation/
│   │   └── di/                     # UI-scoped DI wiring
│   ├── androidMain/                # Android entry point (MainActivity)
│   └── iosMain/                    # iOS entry point (bridged via Compose)
├── shared/
│   ├── commonMain/
│   │   ├── domain/
│   │   │   ├── model/              # Account, Transaction, Split, Payee, Tag, Budget, RecurringSchedule
│   │   │   ├── usecase/            # CreateTransaction, ReconcileSplit, GenerateRecurring, ImportCsv, ...
│   │   │   └── validation/         # ledger balance rules, invariants
│   │   ├── data/
│   │   │   ├── db/                 # SQLDelight schema (.sq files) / Room KMP entities
│   │   │   ├── repository/         # AccountRepository, TransactionRepository, ...
│   │   │   ├── importexport/       # CsvImporter, QifImporter, CsvExporter, QifExporter
│   │   │   └── mapper/             # DB row <-> domain model
│   │   └── di/                     # Koin modules (shared)
│   ├── androidMain/                # SQLDelight Android driver
│   └── iosMain/                    # SQLDelight Native/iOS driver
├── iosApp/                         # Xcode wrapper project (minimal glue)
└── build-logic/ (or gradle/)       # convention plugins, version catalogs
```

## 6.3 Data Flow
1. UI (Compose screen) collects user intent (e.g. "save transaction").
2. ViewModel invokes a domain-layer **use case** (e.g. `CreateTransactionUseCase`) with a UI-layer input model.
3. Use case validates business invariants (balance check, account existence) using pure domain logic — this validation is UI-independent and unit-testable in isolation.
4. Use case calls the **repository** interface to persist.
5. Repository (data layer) maps domain model → DB rows and executes an atomic local DB transaction (all splits of a ledger transaction written together, or none).
6. Repository exposes reactive read streams (e.g. Kotlin `Flow`) back up through use cases to ViewModels, so account registers/reports update live when underlying data changes.
7. No network hop anywhere in this flow.

## 6.4 State Management
- ViewModels (one per screen/feature, `commonMain` via Compose Multiplatform's `ViewModel` support or a lightweight shared equivalent) hold UI state as `StateFlow`.
- Domain-layer reactive reads (`Flow` from repositories) are collected by ViewModels and mapped to UI state — single source of truth flows one direction: DB → Repository → UseCase → ViewModel → UI.
- Quick-add and split-editor screens maintain local draft state (not yet persisted) until explicit save, satisfying the "safe discard" edge case from Section 2.1.

## 6.5 Database
- Local, embedded, KMP-friendly persistence — developer's choice per source doc, explicitly SQLDelight or Room KMP (or current best-practice equivalent at build time). This PRD assumes **SQLDelight** as the reference choice for the schema/design in Section 7 (chosen for its multiplatform maturity, typed SQL, and reactive `Flow` query support), but the phase plan isolates this decision behind the repository interfaces so it is swappable with minimal blast radius if the team prefers Room KMP at build time.
- Data stored in an open, inspectable format (SQLite file) satisfying the "no proprietary lock-in" principle at the storage layer, in addition to CSV/QIF export satisfying it at the interchange layer.

## 6.6 Networking
- None for core functionality, per source doc. No networking library is part of the core architecture. (If future cloud-backup is ever pursued, it is explicitly out of v1 scope — Section 4.)

## 6.7 Dependency Injection
- Koin (or equivalent lightweight KMP-compatible DI) recommended for wiring repositories, use cases, and ViewModels across `commonMain`, avoiding hand-rolled service locators and keeping platform entry points thin.

## 6.8 Navigation
- Compose Multiplatform Navigation (or Voyager/equivalent KMP nav library) for a single shared navigation graph across Android/iOS, since screens are shared UI, not platform-specific.
- Global quick-add must be reachable from a persistent navigation affordance (not buried inside a specific screen's flow), per the "accessible from anywhere" requirement.

## 6.9 Repository Pattern
- One repository interface per aggregate root: `AccountRepository`, `TransactionRepository` (transactions + splits), `PayeeRepository`, `TagRepository`, `BudgetRepository`, `RecurringScheduleRepository`.
- Repositories are the **only** layer that touches the database directly; use cases never issue SQL.
- Repositories expose both suspend functions (writes, one-shot reads) and `Flow`-based reactive reads (for live-updating registers/reports).

## 6.10 Domain Layer
- Pure Kotlin (`commonMain`, no Compose/DB/platform dependencies) — this is what makes the balance/validation logic trivially unit-testable and reusable regardless of persistence choice.
- Encapsulates: double-entry balance validation, account hierarchy rollup math, recurring schedule due-date computation, import duplicate-matching logic, budget actual-vs-target aggregation.

## 6.11 UI Layer
- Compose Multiplatform screens, Material 3 (Material You dynamic color) theming, Material 3 Adaptive components used where they provide value even on phone-only layouts (per source doc instruction).
- Full creative freedom on exact screen composition per source doc; this PRD only constrains the underlying feature/data contracts each screen must fulfill.

## 6.12 Error Handling Strategy
- Domain use cases return a typed result (e.g. sealed `Result`/`Either`-style type) rather than throwing for expected business-rule failures (unbalanced transaction, invalid import row), so the UI layer can render specific, actionable messages.
- Unexpected/system-level failures (DB I/O error, file-read error during import) are caught at the repository boundary and surfaced as a generic-but-clear error state upward, never silently swallowed, satisfying NFR 5.6.

---

# 7. Database Design

## 7.1 Entities

**account**
- `id` (PK)
- `name`
- `type` (enum: ASSET, LIABILITY, INCOME, EXPENSE, EQUITY)
- `parent_id` (FK → account.id, nullable)
- `is_archived` (bool)
- `created_at`, `updated_at`

**transaction**
- `id` (PK)
- `date`
- `memo` (nullable)
- `payee_id` (FK → payee.id, nullable)
- `created_at`, `updated_at`
- `source` (enum: MANUAL, RECURRING, IMPORT — supports edge-case handling from Sections 2.1/2.5/2.6)
- `recurring_schedule_id` (FK → recurring_schedule.id, nullable — set when `source` = RECURRING)
- `import_batch_id` (FK → import_batch.id, nullable — set when `source` = IMPORT)

**split** (the double-entry ledger line)
- `id` (PK)
- `transaction_id` (FK → transaction.id)
- `account_id` (FK → account.id)
- `amount` (signed decimal; sum of signed amounts per transaction must equal zero — this is the enforced double-entry invariant)
- `is_reconciled` (bool) — reconciliation tracked at split level per Section 2.3 Assumption
- `created_at`, `updated_at`

**transaction_tag** (join table)
- `transaction_id` (FK → transaction.id)
- `tag_id` (FK → tag.id)
- composite PK (`transaction_id`, `tag_id`)

**payee**
- `id` (PK)
- `name` (indexed for autocomplete)
- `created_at`

**tag**
- `id` (PK)
- `name` (unique, indexed)
- `created_at`

**budget**
- `id` (PK)
- `account_id` (FK → account.id — the budgeted account; may be a parent for rollup budgeting)
- `period_type` (enum: MONTHLY — extensible for future period types)
- `amount`
- `rollover_policy` (enum: RESET, ROLLOVER — developer-proposed default per Section 15)
- `created_at`, `updated_at`

**recurring_schedule**
- `id` (PK)
- `template_transaction_json` (or normalized template splits — see Assumption below)
- `frequency` (enum: DAILY, WEEKLY, MONTHLY, CUSTOM)
- `interval` (int, for CUSTOM/every-N-days-etc.)
- `start_date`
- `end_date` (nullable)
- `next_due_date`
- `confirmation_mode` (enum: AUTO_CREATE, PROMPT_CONFIRM)
- `is_active` (bool)
- `created_at`, `updated_at`

**import_batch**
- `id` (PK)
- `source_format` (enum: CSV, QIF)
- `file_name`
- `imported_at`
- `row_count`, `duplicate_count`

## 7.2 Relationships
- `account` is self-referencing (parent/child) — one-to-many.
- `transaction` has many `split` rows (one-to-many); a transaction is valid iff its splits' signed amounts sum to zero and there are ≥ 2 splits.
- `split` belongs to exactly one `account` and one `transaction`.
- `transaction` optionally belongs to one `payee` (many-to-one).
- `transaction` has many `tag` via `transaction_tag` (many-to-many).
- `budget` belongs to one `account` (many-to-one; an account can have zero or one active budget per period-type — Assumption).
- `recurring_schedule` generates many `transaction` rows over time (one-to-many via `transaction.recurring_schedule_id`).
- `import_batch` produces many `transaction` rows (one-to-many via `transaction.import_batch_id`), enabling "undo this import" as a natural future capability even though not explicitly requested.

## 7.3 Constraints
- `split.amount` sum per `transaction_id` MUST equal zero — enforced in the domain/use-case layer with a defense-in-depth check before commit (SQLite lacks native cross-row aggregate constraints, so this is application-enforced, not DB-enforced, and is called out as a reliability-critical implementation detail).
- `account.parent_id` must not create a cycle — enforced in domain layer on create/re-parent.
- `account.type` is immutable after creation if the account has any non-empty transaction history (Assumption, protects historical integrity).
- `tag.name` unique (case-insensitive collation).
- Foreign keys enforced (`PRAGMA foreign_keys = ON` for SQLite/SQLDelight).

## 7.4 Indexes
- `split(account_id, transaction_id)` — primary access pattern for account registers.
- `transaction(date)` — for date-range report queries.
- `split(is_reconciled, account_id)` — for reconcile-mode filtering.
- `payee(name)`, `tag(name)` — for autocomplete lookups.
- `account(parent_id)` — for hierarchy traversal/rollup queries.
- `recurring_schedule(next_due_date, is_active)` — for efficient due-schedule checks on app open.

## 7.5 Data Ownership
- All data is owned entirely by the on-device user; no shared/remote ownership model exists (no server, no multi-user tables, no sync metadata) — directly reflecting the "100% local-first" and "data ownership" principles from the source doc.
- The SQLite database file itself, plus CSV/QIF export, together satisfy "no proprietary lock-in" at both the storage and interchange level.

## 7.6 Migration Strategy
- SQLDelight (or Room KMP) versioned schema migrations, applied automatically on app upgrade before any repository access.
- Because the schema above already accommodates known-future needs (e.g. `transaction_tag` supports future tag-filtered reports with zero migration required), the near-term migration risk is low; migrations are still versioned from v1 onward as a discipline for any later schema change (e.g. future multi-currency).
- Each migration ships with a corresponding down-path or, at minimum, a tested forward-only migration plus an on-device backup-before-migrate step (defense against a failed migration corrupting the user's only copy of their data, which matters more here than in a server-backed app since there is no server-side backup).

---

# 8. API Layer

**Not applicable — by design.** cointrail.d is explicitly a local-first application with "no account, no server, no internet dependency for core functionality" (source doc §2/§7). There is intentionally no REST/GraphQL API, no DTOs crossing a network boundary, and no client/server request-response model anywhere in the core product.

Instead, the equivalent of an "API layer" is the **repository interface boundary** described in Section 6.9 — this is the seam between the domain layer and the local database, and it plays the same architectural role an API layer would in a client-server app (a stable contract the UI/domain layer codes against, independent of the underlying implementation):

- **"Endpoints"** → repository interface methods (e.g. `TransactionRepository.create(transaction: NewTransaction): Result<TransactionId>`, `AccountRepository.observeRegister(accountId): Flow<List<RegisterEntry>>`).
- **"DTOs / Request/Response models"** → domain models (Section 7.1 entities, exposed to the UI layer as immutable Kotlin data classes) and lightweight command objects for writes (e.g. `NewTransaction`, `NewSplit`).
- **"Error responses"** → the typed `Result`/sealed-class outcomes described in Section 6.12 (e.g. `TransactionError.Unbalanced`, `ImportError.MalformedRow`), returned synchronously from repository/use-case calls instead of HTTP status codes.

If cloud backup/sync is ever pursued as a future enhancement (Section 13), it would require introducing an actual network API layer at that time — this is explicitly deferred and not designed against in v1, since designing for a hypothetical future server would risk over-engineering the local-first core against the source doc's explicit non-goals.

---

# 9. Phase-by-Phase Implementation Plan

Each phase is scoped to compile independently, be reviewable as a single PR, and build strictly on prior phases. Target size: 1–5 days each.

## Phase 0 — Project Scaffolding & Tooling
**Objective:** Stand up a compiling, empty KMP + CMP project targeting Android and iOS, with the tooling baseline the source doc mandates.
**Features implemented:** None (infrastructure only).
**Files/modules affected:** New repo root; `composeApp/`, `shared/`, `iosApp/` module skeletons; Gradle version catalog; convention plugins.
**Database changes:** None.
**UI screens:** Empty "Hello cointrail.d" screen on both platforms, to prove the CMP pipeline works end-to-end.
**Acceptance criteria:**
- Project builds and runs on an Android emulator and an iOS simulator.
- Kotlin 2.4.x (or latest stable at build time), Compose Multiplatform 1.11.x (or latest stable), K2-only compiler, KSP2 configured.
- Compose Hot Reload enabled and verified working in local dev.
**Manual testing checklist:**
- [ ] `./gradlew build` succeeds.
- [ ] App launches on Android emulator, shows placeholder screen.
- [ ] App launches on iOS simulator, shows placeholder screen.
- [ ] Hot reload reflects a UI text change without full rebuild.
**Risks:** KMP/CMP tooling churn (fast-moving ecosystem) — mitigate by pinning versions in the catalog and documenting the upgrade path.
**Deliverables:** Compiling multiplatform skeleton, CI config (build + lint on PR).

## Phase 1 — Core Database Schema (Accounts & Ledger)
**Objective:** Stand up SQLDelight (or Room KMP) with the foundational schema for accounts, transactions, and splits.
**Features implemented:** None user-facing; foundational persistence only.
**Files/modules affected:** `shared/commonMain/data/db/` (`.sq` files or Room entities for `account`, `transaction`, `split`), Android/iOS DB drivers.
**Database changes:** Creates `account`, `transaction`, `split` tables per Section 7.1, with constraints/indexes from Sections 7.3–7.4 for these three tables.
**UI screens:** None.
**Acceptance criteria:** Can insert/query rows in all three tables via a generated typed API; foreign keys enforced; app still builds/runs on both platforms.
**Manual testing checklist:**
- [ ] Unit test: insert an account, query it back.
- [ ] Unit test: insert a transaction with 2 splits, query back via join.
- [ ] Unit test: foreign key violation (invalid account_id) is rejected.
**Risks:** SQLDelight vs Room KMP decision must be locked here since later phases build on the chosen repository shape — mitigated by hiding the choice behind repository interfaces (Section 6.9) from Phase 2 onward.
**Deliverables:** Schema migration v1, DB driver wiring, schema unit tests.

## Phase 2 — Domain Layer: Ledger Models & Balance Validation
**Objective:** Implement the pure-Kotlin domain models and the core double-entry validation rule (debits = credits), fully unit-tested.
**Features implemented:** Source item 1 (partial — validation engine only, no UI yet).
**Files/modules affected:** `shared/commonMain/domain/model/` (Account, Transaction, Split), `domain/validation/` (balance rule, min-2-splits rule, non-zero-amount rule).
**Database changes:** None (pure domain layer).
**UI screens:** None.
**Acceptance criteria:** A transaction with unbalanced splits is rejected by domain validation with a typed error; a valid balanced transaction passes.
**Manual testing checklist:**
- [ ] Unit test: 2-split balanced transaction validates.
- [ ] Unit test: n-split balanced transaction validates.
- [ ] Unit test: unbalanced transaction rejected with correct error type.
- [ ] Unit test: single-split transaction rejected (min 2 splits).
- [ ] Unit test: zero-amount split rejected.
**Risks:** Decimal precision handling for money (avoid floating-point rounding bugs) — mitigate by using a fixed-point/BigDecimal-equivalent type from the start.
**Deliverables:** Domain models, validation rule set, full unit test suite for balance logic.

## Phase 3 — Repository Layer, DI, and Navigation Skeleton
**Objective:** Wire `AccountRepository` and `TransactionRepository` on top of Phase 1's schema and Phase 2's domain models; set up DI (Koin) and the shared navigation graph with app theming.
**Features implemented:** None new user-facing; enables all subsequent feature phases.
**Files/modules affected:** `shared/commonMain/data/repository/`, `shared/commonMain/di/`, `composeApp/commonMain/navigation/`, `composeApp/commonMain/ui/common/theme/` (Material You setup).
**Database changes:** None beyond Phase 1.
**UI screens:** App shell with bottom/side navigation stub (Accounts / Reports / Budgets / Settings placeholders) and Material You dynamic theming applied.
**Acceptance criteria:** Repositories expose reactive `Flow` reads and suspend writes; DI graph resolves; navigating between placeholder tabs works on both platforms; Material You dynamic color responds to system theme.
**Manual testing checklist:**
- [ ] Repository integration test: create account via repository, observe it appear via `Flow`.
- [ ] Repository integration test: create transaction via repository, invalid (unbalanced) input rejected end-to-end.
- [ ] Navigate between all placeholder tabs on Android and iOS.
- [ ] Toggle system dark mode, confirm app theme follows.
**Risks:** DI framework choice must be KMP-compatible on iOS (not all Android-first DI libraries support Kotlin/Native) — mitigated by selecting Koin, which has first-class KMP support.
**Deliverables:** Working repository + DI + navigation + theme foundation; app shell PR.

## Phase 4 — Account Management (CRUD + Hierarchy)
**Objective:** Full account create/edit/archive/delete UI, including nested parent/child support.
**Features implemented:** Source items 8, 9.
**Files/modules affected:** `composeApp/commonMain/ui/accounts/` (list, create/edit form), `domain/usecase/account/*`, `AccountRepository` extensions for archive/delete/re-parent.
**Database changes:** None (schema already supports this); adds archive-safety queries.
**UI screens:** Account list (grouped by 5 types, hierarchical), Create/Edit Account form.
**Acceptance criteria:** User can create an account under each of the 5 types; can nest a child under a parent of the same type; cannot create a circular parent reference; can archive an account (disappears from active pickers, remains visible historically); delete is blocked or safe-guarded per the documented Assumption (Section 15).
**Manual testing checklist:**
- [ ] Create one account per top-level type (5 total).
- [ ] Create a 2-level and 3-level nested hierarchy.
- [ ] Attempt to create a circular parent reference — blocked.
- [ ] Archive an account, confirm it's hidden from "new transaction" pickers but still viewable.
- [ ] Attempt to delete an account with transaction history — confirm documented safeguard behavior.
**Risks:** Deep hierarchy UX complexity — mitigate by capping practical nesting depth in UI testing, though schema itself is unbounded.
**Deliverables:** Full account management feature, PR + tests.

## Phase 5 — Account Register & Balance Rollups
**Objective:** Per-account register (transaction list + running balance) and parent-account rolled-up balances.
**Features implemented:** Source items 10, 11.
**Files/modules affected:** `composeApp/commonMain/ui/accounts/register/`, `domain/usecase/account/GetAccountRegister`, `domain/usecase/account/GetRolledUpBalance`.
**Database changes:** None (uses Phase 1 schema + indexes from Section 7.4).
**UI screens:** Account Register screen (list of transactions touching the account, running balance column, header showing current balance and, for parents, rolled-up total).
**Acceptance criteria:** Register shows correct running balance in chronological order; parent account balance correctly sums all descendant balances at any nesting depth; empty account shows correct empty state.
**Manual testing checklist:**
- [ ] Register for a leaf account matches manually-computed running balance.
- [ ] Parent account balance equals sum of all descendant leaf balances (test with 3-level hierarchy from Phase 4).
- [ ] Empty account shows zero balance, empty-state UI.
- [ ] Register remains responsive with a seeded dataset of 1,000+ transactions (performance smoke test).
**Risks:** Naive rollup recomputation could be slow at scale — mitigate with indexed queries and, if needed, a materialized/cached rollup strategy validated against the NFR performance bar.
**Deliverables:** Account register + rollups feature, PR + perf test with seeded large dataset.

## Phase 6 — Payees & Tags (Supporting Entities)
**Objective:** Implement payee and tag entities and their repositories/use cases, ready to be attached to transactions in the next phase.
**Features implemented:** Source items 6, 7 (data layer only), full Payees module, full Tags module.
**Files/modules affected:** `shared/commonMain/data/db/` (payee, tag, transaction_tag tables), `PayeeRepository`, `TagRepository`, `composeApp/commonMain/ui/common/` (autocomplete/multi-select components, reusable across future screens).
**Database changes:** Adds `payee`, `tag`, `transaction_tag` tables/indexes from Section 7.1/7.4.
**UI screens:** None standalone yet (components built for reuse in Phase 7).
**Acceptance criteria:** Can create payees/tags via repository; autocomplete query returns case-insensitive matches; tag names are unique.
**Manual testing checklist:**
- [ ] Unit test: create payee, autocomplete match on partial name.
- [ ] Unit test: create tag, duplicate (case-insensitive) name rejected/de-duped per Assumption.
- [ ] Component test: multi-select tag picker component in isolation.
**Risks:** None significant; low-complexity phase by design.
**Deliverables:** Payee/Tag data layer + reusable UI components, PR + tests.

## Phase 7 — Simplified Transaction Entry (Expense / Income / Transfer)
**Objective:** The core, highest-priority interaction: fast simplified entry for the three common transaction shapes, with payee/tag/note attachment.
**Features implemented:** Source items 2, 5, 6, 7 (UI integration), plus the full end-to-end use of item 1 (create transactions) via simplified modes.
**Files/modules affected:** `composeApp/commonMain/ui/transactions/entry/` (Expense/Income/Transfer forms), `domain/usecase/transaction/CreateTransactionUseCase` (full implementation using Phase 2 validation + Phase 3 repository).
**Database changes:** None beyond prior phases.
**UI screens:** Expense entry form, Income entry form, Transfer entry form (mode switcher between them).
**Acceptance criteria:** Each mode produces a correctly-balanced 2-split transaction under the hood without the user seeing debit/credit terminology; payee/tags/note optionally attach; save is blocked with clear messaging if required fields are missing.
**Manual testing checklist:**
- [ ] Create an Expense transaction end-to-end, verify it appears correctly in both the source account and expense-category account registers.
- [ ] Create an Income transaction end-to-end.
- [ ] Create a Transfer transaction end-to-end (between two Asset accounts).
- [ ] Attach a payee, multiple tags, and a note; verify persistence.
- [ ] Attempt to save with required fields missing; verify blocked with clear error.
**Risks:** This is the app's most important flow per the source doc — extra scrutiny/UX polish warranted; risk of over-scoping the UI here, mitigated by keeping to functional requirements only (screens are implementer's creative choice).
**Deliverables:** Full simplified entry feature across all 3 modes, PR + tests.

## Phase 8 — Full Split-Transaction Editor
**Objective:** Manual multi-line split editor for transactions touching more than two accounts, toggleable from simplified entry.
**Features implemented:** Source item 3.
**Files/modules affected:** `composeApp/commonMain/ui/transactions/entry/split/`, extends `CreateTransactionUseCase` to accept arbitrary n-split input.
**Database changes:** None.
**UI screens:** Split editor (dynamic list of split rows: account picker + amount, running "remainder to balance" indicator, add/remove row).
**Acceptance criteria:** User can add 3+ splits; save is blocked until remainder = 0; toggling from a simplified mode pre-populates the split editor with the simplified mode's current 2 lines as a starting point.
**Manual testing checklist:**
- [ ] Create a 3-split transaction (e.g. one payment split across two expense categories) and verify balance enforcement.
- [ ] Toggle from Expense mode into Split mode mid-entry; verify existing data carries over.
- [ ] Attempt save with non-zero remainder; verify blocked with clear indicator.
**Risks:** UX complexity of a dynamic multi-row balance indicator — functionally straightforward given Phase 2's validation is already correct and reused as-is.
**Deliverables:** Split editor feature, PR + tests.

## Phase 9 — Quick-Add (Global Entry Point)
**Objective:** Make transaction entry accessible from anywhere in the app with contextual smart defaults, satisfying the source doc's #1 priority interaction.
**Features implemented:** Source item 4.
**Files/modules affected:** `composeApp/commonMain/ui/transactions/quickadd/`, navigation-level persistent affordance (e.g. FAB in the shared nav shell from Phase 3), `domain/usecase/transaction/GetQuickAddDefaults`.
**Database changes:** None (may add a lightweight "last used account/mode" preference read, potentially via a simple key-value settings table — see Assumption).
**UI screens:** Quick-add modal/sheet, reachable from a persistent global affordance, defaulting to last-used mode/account.
**Acceptance criteria:** Quick-add is reachable from every top-level screen; opens pre-filled with sensible defaults (last mode, today's date); reuses Phase 7/8 entry components rather than duplicating logic.
**Manual testing checklist:**
- [ ] Trigger quick-add from each top-level screen (Accounts, Reports, Budgets, Settings).
- [ ] Verify defaults reflect the most recently used mode/account.
- [ ] Verify save/cancel behave identically to Phase 7's full entry flow (no duplicated, drifted logic).
**Risks:** Risk of logic duplication between quick-add and full entry — mitigated by explicitly reusing Phase 7/8 components/use cases rather than reimplementing.
**Deliverables:** Global quick-add entry point, PR + tests.

## Phase 10 — Reconciliation (Inline Mode)
**Objective:** Reconciled/Unreconciled status tracking with an inline reconcile mode inside the account register.
**Features implemented:** Source items 12, 13.
**Files/modules affected:** `composeApp/commonMain/ui/accounts/register/reconcile/` (mode toggle + row-level checkbox UI within Phase 5's register), `domain/usecase/reconcile/ToggleReconciledUseCase`.
**Database changes:** Uses existing `split.is_reconciled` column (already in Phase 1 schema).
**UI screens:** Register screen gains a "Reconcile" mode toggle; row-level reconcile checkboxes appear in that mode.
**Acceptance criteria:** Toggling reconcile status persists immediately and correctly per split; exiting reconcile mode preserves state; editing a reconciled transaction triggers the documented warning (Assumption).
**Manual testing checklist:**
- [ ] Enter reconcile mode, toggle several transactions, exit, re-enter — state persists.
- [ ] Edit a reconciled transaction's amount — confirm warning appears (per Assumption).
- [ ] Delete a reconciled transaction — confirm extra confirmation step.
- [ ] Reconcile-mode performance with 500+ transactions in a register (smoke test).
**Risks:** Split-level vs transaction-level reconciliation granularity is an Assumption — flagged for confirmation before this phase starts (Section 15).
**Deliverables:** Inline reconciliation feature, PR + tests.

## Phase 11 — Budgeting
**Objective:** Budget creation and actual-vs-budget progress tracking with a rollover/reset policy.
**Features implemented:** Source items 15, 16, 17.
**Files/modules affected:** `shared/commonMain/data/db/` (`budget` table), `BudgetRepository`, `domain/usecase/budget/*` (create, compute actual-vs-target, apply rollover policy), `composeApp/commonMain/ui/budgets/`.
**Database changes:** Adds `budget` table/indexes per Section 7.1.
**UI screens:** Budget list, Create/Edit Budget form, actual-vs-budget progress view per budgeted account.
**Acceptance criteria:** Budget creation validates per Section 2.4; progress view correctly aggregates actual spend/income against target for the current period; period rollover applies the documented default policy (Section 15) at period boundaries.
**Manual testing checklist:**
- [ ] Create a monthly budget on an Expense account; log expenses; verify actual-vs-target math.
- [ ] Create a budget on a parent Expense account with budgeted children; verify documented aggregation rule.
- [ ] Simulate a period rollover (e.g. via date manipulation in test) and verify the default rollover/reset policy applies correctly.
**Risks:** Rollover/reset default is a developer-proposed policy per source doc — confirm the proposed default (Section 15) doesn't need product sign-off before building; low risk since source doc explicitly delegates this choice.
**Deliverables:** Budgeting feature, PR + tests.

## Phase 12 — Recurring Transactions
**Objective:** Recurring transaction templates with due-date scheduling, auto-create/confirm flow, and schedule management.
**Features implemented:** Source items 18, 19, 20.
**Files/modules affected:** `shared/commonMain/data/db/` (`recurring_schedule` table), `RecurringScheduleRepository`, `domain/usecase/recurring/*` (due-date computation, generate-due-transactions, edit/cancel schedule), `composeApp/commonMain/ui/recurring/`.
**Database changes:** Adds `recurring_schedule` table/indexes per Section 7.1; adds `transaction.source`/`recurring_schedule_id` columns (may be added in Phase 1 pre-emptively per schema design, or via a migration here — flagged for the engineer implementing Phase 1 to include upfront since it's already specified in Section 7.1).
**UI screens:** Recurring schedule list, Create/Edit schedule form (frequency picker), "Recurring due" confirmation list (for PROMPT_CONFIRM mode).
**Acceptance criteria:** Daily/weekly/monthly/custom schedules compute correct next-due dates including month-end edge cases (Section 15 Assumption); missed occurrences during an extended app-closure period are all surfaced/created, not just the latest; editing/canceling only affects future occurrences.
**Manual testing checklist:**
- [ ] Create a monthly schedule anchored on the 31st; verify clamping behavior in a 30-day month (per Assumption).
- [ ] Simulate app being closed across multiple due dates; verify all missed occurrences are surfaced on next open.
- [ ] Edit a schedule's amount; verify already-posted transactions are unaffected, future ones use the new amount.
- [ ] Cancel a schedule; verify no further transactions are generated.
- [ ] Test AUTO_CREATE and PROMPT_CONFIRM modes both behave per the documented default (Section 15).
**Risks:** Due-date math edge cases (month-end, leap years, custom intervals) are the primary correctness risk — mitigated by thorough unit testing in the domain layer before UI work begins.
**Deliverables:** Recurring transactions feature, PR + tests.

## Phase 13 — CSV Export & QIF Export
**Objective:** Export transactions/accounts to open, standard CSV and QIF formats.
**Features implemented:** Source items 23, 24.
**Files/modules affected:** `shared/commonMain/data/importexport/CsvExporter`, `QifExporter`, `composeApp/commonMain/ui/importexport/export/`, platform share-sheet integration (Android/iOS).
**Database changes:** None (read-only feature); may add `import_batch` table now if not already present (used for scoping/labeling, though primarily needed starting Phase 14).
**UI screens:** Export screen (scope selector: all data / date range / account(s); format selector: CSV / QIF).
**Acceptance criteria:** Exported CSV/QIF files are well-formed and open correctly in a standard spreadsheet app / QIF-compatible tool; exported data round-trips (see Phase 15/16 import tests for round-trip validation).
**Manual testing checklist:**
- [ ] Export all data to CSV; open in a spreadsheet app; verify all fields present and correctly formatted.
- [ ] Export all data to QIF; validate against standard QIF structure.
- [ ] Export a scoped date range / single account; verify correct filtering.
- [ ] Export with 1,000+ transactions; verify performance and file correctness.
**Risks:** QIF format is an older, loosely-standardized format with dialect variance — mitigate by targeting the most common QIF dialect and documenting the specific variant supported.
**Deliverables:** CSV + QIF export feature, PR + tests.

## Phase 14 — CSV Import with Column Mapping
**Objective:** Import transactions from CSV with a column-mapping step for unrecognized columns.
**Features implemented:** Source item 21.
**Files/modules affected:** `shared/commonMain/data/importexport/CsvImporter`, `CsvColumnMapper`, `composeApp/commonMain/ui/importexport/import/csv/` (file picker, mapping UI, preview/confirm).
**Database changes:** Adds `import_batch` table if not already added in Phase 13.
**UI screens:** CSV import flow: file picker → column mapping screen (auto-detected mappings pre-filled, manual override for the rest) → preview/confirm → results summary.
**Acceptance criteria:** Standard CSV exports from common sources import successfully with auto-detected mapping; ambiguous columns prompt manual mapping; required fields (date, amount, per Section 2.6 Assumption) are enforced before import proceeds; partial success is reported per-row.
**Manual testing checklist:**
- [ ] Import a well-formed CSV with standard column names; verify auto-mapping works.
- [ ] Import a CSV with non-standard column names; verify manual mapping UI functions correctly.
- [ ] Import a CSV missing a required field; verify blocked with clear error.
- [ ] Import a large CSV (1,000+ rows); verify responsiveness and progress indication.
- [ ] Import a malformed/corrupt CSV; verify graceful failure, no crash.
**Risks:** CSV "dialect" variance (delimiters, encodings, date formats) is the primary risk — scoped per the Section 2.6 Assumption to common delimiters and UTF-8 for v1.
**Deliverables:** CSV import feature (without duplicate detection yet — see Phase 16), PR + tests.

## Phase 15 — QIF Import
**Objective:** Import transactions from QIF files.
**Features implemented:** Source item 22.
**Files/modules affected:** `shared/commonMain/data/importexport/QifImporter`, `composeApp/commonMain/ui/importexport/import/qif/`.
**Database changes:** None beyond Phase 14.
**UI screens:** QIF import flow: file picker → preview/confirm → results summary (no column-mapping step needed since QIF has a fixed record structure).
**Acceptance criteria:** Standard QIF files parse correctly into balanced transactions with payee/memo/category mapped to the appropriate domain fields.
**Manual testing checklist:**
- [ ] Import a standard QIF export from a common external source; verify correct parsing.
- [ ] Import a QIF file with edge-case records (missing optional fields); verify graceful handling.
- [ ] Import a malformed QIF file; verify graceful failure, no crash.
**Risks:** Same QIF dialect risk as Phase 13's export — mitigated by targeting the same documented dialect for both.
**Deliverables:** QIF import feature, PR + tests.

## Phase 16 — Import Duplicate Detection & Auto-Reconcile
**Objective:** Detect likely duplicate transactions during CSV/QIF import and auto-mark matched entries as reconciled.
**Features implemented:** Source items 14, 25.
**Files/modules affected:** `domain/usecase/importexport/DetectDuplicatesUseCase`, integrates into both `CsvImporter` (Phase 14) and `QifImporter` (Phase 15) flows, extends the import preview/confirm UI to flag duplicates with skip/import-anyway/merge choices.
**Database changes:** None beyond Phase 14/15.
**UI screens:** Import preview screen gains duplicate-flagging UI (highlighted rows, per-row resolution choice).
**Acceptance criteria:** Re-importing the same file twice correctly flags all rows as duplicates on the second pass; matched duplicates auto-mark the existing transaction's splits as reconciled without overwriting other user-entered fields (per Section 2.3 Assumption); fuzzy-match tolerance is documented and tested.
**Manual testing checklist:**
- [ ] Import a file, then re-import the identical file; verify all rows flagged as duplicate.
- [ ] Import a file with minor description variance vs. an existing transaction (same date/amount); verify fuzzy match still flags it.
- [ ] Resolve a flagged duplicate as "import anyway"; verify a second, separate transaction is created as instructed.
- [ ] Resolve a flagged duplicate as "skip"; verify existing transaction's reconciled status updates without altering other fields.
**Risks:** Fuzzy-matching false positives/negatives — mitigated by conservative matching (exact date + exact amount required, description similarity as secondary signal only) and clear user override at every match.
**Deliverables:** Duplicate detection + auto-reconcile-on-import, PR + tests. This phase completes source items 21–25 as a cohesive, testable Import/Export module.

## Phase 17 — Reporting: Income vs. Expense & Net Worth
**Objective:** The first two report types: income-vs-expense over a date range, and net worth / balance-by-account-type.
**Features implemented:** Source items 26, 27.
**Files/modules affected:** `domain/usecase/report/GetIncomeExpenseReport`, `GetNetWorthReport`, `composeApp/commonMain/ui/reports/` (report list, date-range picker, income/expense view, net worth view).
**Database changes:** None (read-only, uses existing indexes; may add report-specific aggregate queries).
**UI screens:** Reports hub, Income vs. Expense report screen (with date-range picker), Net Worth report screen.
**Acceptance criteria:** Income vs. expense totals match manually-computed sums for a given range; net worth correctly applies sign conventions per account type (Section 2.7 edge case) and matches Assets − Liabilities.
**Manual testing checklist:**
- [ ] Verify income-vs-expense totals against a manually-tallied seeded dataset for a known date range.
- [ ] Verify net worth calculation against manually-computed Assets − Liabilities for a seeded dataset.
- [ ] Test with an empty date range (no transactions) — verify empty state, not a broken UI.
- [ ] Test with a multi-year range against a large seeded dataset — verify performance stays within NFR bar.
**Risks:** Sign-convention bugs (Income/Liability/Equity carrying natural credit balance) are a correctness risk — mitigated by dedicated unit tests on the aggregation use cases, independent of UI.
**Deliverables:** Two report types live, PR + tests.

## Phase 18 — Reporting: Spending-by-Category (with Charts)
**Objective:** Spending-by-Expense-account breakdown with chart visualization.
**Features implemented:** Source item 28.
**Files/modules affected:** `domain/usecase/report/GetSpendingByCategoryReport`, `composeApp/commonMain/ui/reports/category/` (breakdown list + chart component).
**Database changes:** None.
**UI screens:** Spending-by-Category report screen (chart + supporting list, date-range picker reused from Phase 17).
**Acceptance criteria:** Breakdown correctly aggregates spend per Expense account (including parent rollups per Section 2.2); chart accurately reflects the underlying data; large category counts remain legible (chart + scrollable list, not an unreadable pie with 50 slices).
**Manual testing checklist:**
- [ ] Verify category totals against manually-tallied seeded dataset.
- [ ] Verify parent-category rollup in the chart matches sum of children.
- [ ] Test with many (15+) expense categories — verify chart/list remain usable.
- [ ] Test with a single category — verify chart renders sensibly (not a degenerate 100% pie with no context).
**Risks:** Chart library/component choice within Compose Multiplatform — low risk, self-contained to this phase.
**Deliverables:** Spending-by-category report, PR + tests. Completes source item 29's data-model prerequisite is already satisfied by the `transaction_tag` schema from Phase 6 — no additional schema work needed here, only noted for traceability.

## Phase 19 — Settings & Data Portability Hub
**Objective:** Central Settings screen exposing import/export entry points and app info, completing the "no vendor lock-in" user-facing story.
**Features implemented:** Settings module (implementation-necessary; not a numbered source item but required to surface Phase 13–16's import/export capability coherently).
**Files/modules affected:** `composeApp/commonMain/ui/settings/`.
**Database changes:** None.
**UI screens:** Settings screen (links to Export, Import, App Info).
**Acceptance criteria:** All import/export entry points from Phases 13–16 are reachable from Settings; app info (version) displays correctly on both platforms.
**Manual testing checklist:**
- [ ] Navigate to Export from Settings, complete an export.
- [ ] Navigate to Import from Settings, complete an import.
- [ ] Verify app version/info displays correctly.
**Risks:** Minimal; low-complexity integration phase.
**Deliverables:** Settings hub, PR.

## Phase 20 — Performance Hardening at Scale
**Objective:** Validate and optimize the app against the explicit "several years, thousands of transactions" performance bar across registers, reports, and import.
**Features implemented:** None new; hardening of Phases 5, 17, 18, 14–16 against NFR 5.1/5.3.
**Files/modules affected:** Query optimization across repositories; potential addition of pagination to register/report list rendering; DB index review against Section 7.4.
**Database changes:** Potential additional/adjusted indexes based on profiling results.
**UI screens:** No new screens; existing screens get pagination/virtualization where profiling shows it's needed.
**Acceptance criteria:** Seeded dataset of several years / thousands of transactions: account register scroll, report generation, and CSV import of 5,000+ rows all remain responsive (no dropped frames beyond an agreed threshold, no ANR/hangs).
**Manual testing checklist:**
- [ ] Seed a multi-year, multi-thousand-transaction dataset (test fixture/script).
- [ ] Profile and verify register scroll performance.
- [ ] Profile and verify each report type's generation time.
- [ ] Profile and verify large CSV import remains responsive with progress feedback.
**Risks:** This phase may surface architectural rework needs from earlier phases (e.g., missing pagination) — scoped last-but-one deliberately so it has the full feature surface to test against, while still leaving room to act on findings before ship.
**Deliverables:** Performance validation report + applied optimizations, PR(s).

## Phase 21 — Accessibility, Error-Handling & Empty-State Polish
**Objective:** Final cross-cutting pass on NFR 5.5 (accessibility) and 5.6 (error handling), plus consistent empty states across all screens built in Phases 4–19.
**Features implemented:** None new; polish/hardening only.
**Files/modules affected:** Cross-cutting UI review across all `composeApp/commonMain/ui/*` modules; shared error-display components; shared empty-state components.
**Database changes:** None.
**UI screens:** No new screens; existing screens audited/patched.
**Acceptance criteria:** All screens support system font scaling without breaking layout; all error paths (validation, import failure, DB failure) surface clear, actionable messages per NFR 5.6; all list-based screens have a defined empty state.
**Manual testing checklist:**
- [ ] Font-scale audit across all screens (largest system font size).
- [ ] Dark/light theme audit across all screens.
- [ ] Force each documented error path (unbalanced save attempt, malformed import file, simulated DB error) and verify clear messaging.
- [ ] Verify empty states on: empty account register, empty budget list, empty recurring list, empty report range.
**Risks:** Broad, cross-cutting scope — mitigated by scoping strictly to audit-and-patch rather than redesign, since screen layout itself is out of this PRD's constraint set (developer's creative freedom).
**Deliverables:** Accessibility/error-handling/empty-state audit + fixes, PR(s).

## Phase 22 — iOS Parity Pass & Release Hardening
**Objective:** Final dedicated pass ensuring full feature parity and platform-idiomatic behavior on iOS (given KMP/CMP development often skews Android-first), plus general release readiness.
**Features implemented:** None new; parity/hardening only.
**Files/modules affected:** `iosMain` targets across `shared` and `composeApp`, `iosApp/` wrapper project.
**Database changes:** None (verifies SQLDelight/Room KMP iOS driver correctness under load from Phase 20's fixtures).
**UI screens:** All screens verified on iOS simulator/device (file picker for import/export, share sheet for export, system font scaling, dynamic color equivalent behavior).
**Acceptance criteria:** All 29 functional requirements from the source doc are verified working end-to-end on both Android and iOS with no platform-specific regressions; import/export file pickers and share sheets work correctly on iOS.
**Manual testing checklist:**
- [ ] Full regression pass of Phases 4–19's manual testing checklists, executed specifically on iOS.
- [ ] iOS-specific file picker/share sheet flows for import/export.
- [ ] iOS Hot Reload dev-loop sanity check (from Phase 0 tooling).
**Risks:** iOS-specific KMP driver/library gaps are the main risk class this phase exists to surface — flagged for early smoke-testing on iOS throughout the project (recommendation in Section 10) rather than deferring all iOS risk to the very end.
**Deliverables:** iOS parity sign-off, release-candidate build for both platforms.

---

# 10. Development Order

The phases above are already numbered in build order; the underlying sequencing logic:

1. **Phases 0–3 (Foundation) first, always.** Nothing else can be built, reviewed, or even manually tested without a compiling app, a working schema, validated ledger math, and a repository/DI/navigation seam. This is the highest-leverage, lowest-risk work to front-load.
2. **Accounts before Transactions (Phases 4–5 before 6–9).** Every transaction split references an account; account CRUD and registers must exist first, both structurally (FK dependency) and so registers exist to visually verify transaction correctness against in later phases.
3. **Supporting entities (Payees/Tags, Phase 6) before they're consumed (Phase 7).** Keeps Phase 7 focused purely on entry-flow UX rather than also building foundational entity CRUD inline.
4. **Simplified entry before the split editor (Phase 7 before 8) before quick-add (Phase 9).** Quick-add explicitly reuses the entry components — building it last in this cluster avoids rework/duplication, and simplified modes are higher product priority per the source doc than the power-user split editor.
5. **Reconciliation (Phase 10) after core transactions exist**, since there's nothing to reconcile before transactions can be created and viewed in a register.
6. **Budgeting and Recurring (Phases 11–12) after core transactions/accounts**, since both are derived features that consume the ledger rather than foundational to it; independent of each other so their relative order is low-risk (kept budgeting first as it's arguably the more central, directly-requested reporting-adjacent feature).
7. **Export before Import (Phase 13 before 14–16).** Export is lower-risk (read-only, no data-integrity concerns) and produces sample files useful for later manually testing import; QIF import placed after CSV import since CSV's mapping-step complexity is the harder problem and de-risks the importer architecture first.
8. **Duplicate detection (Phase 16) last within Import/Export**, since it depends on both importers existing and benefits from Phase 10's reconciliation feature already being in place (auto-reconcile-on-match).
9. **Reporting (Phases 17–18) after the ledger, accounts, and (implicitly) enough real data-shape exists to validate aggregation correctness.** Placed after import so reports can optionally be manually validated against realistic imported datasets too, not just manually entered ones.
10. **Settings (Phase 19) after the features it links to exist (Phases 13–16).**
11. **Performance (Phase 20), Accessibility/Error-handling (Phase 21), and iOS parity (Phase 22) intentionally last**, as cross-cutting hardening passes that need the full feature surface built to be meaningfully tested — while Section 9's phase-level manual testing checklists still enforce baseline quality throughout, not just at the end.
12. **Recommendation:** run a lightweight iOS smoke-test at the end of every milestone (not just Phase 22), since KMP/CMP ecosystem gaps are more likely to surface incrementally; Phase 22 is the formal sign-off pass, not the first time iOS is touched.

---

# 11. Milestones

**Milestone 1 — Foundation**
- Phase 0: Project Scaffolding & Tooling
- Phase 1: Core Database Schema (Accounts & Ledger)
- Phase 2: Domain Layer: Ledger Models & Balance Validation
- Phase 3: Repository Layer, DI, and Navigation Skeleton

**Milestone 2 — Accounts**
- Phase 4: Account Management (CRUD + Hierarchy)
- Phase 5: Account Register & Balance Rollups

**Milestone 3 — Core Transaction Entry**
- Phase 6: Payees & Tags
- Phase 7: Simplified Transaction Entry (Expense / Income / Transfer)
- Phase 8: Full Split-Transaction Editor
- Phase 9: Quick-Add (Global Entry Point)

**Milestone 4 — Reconciliation**
- Phase 10: Reconciliation (Inline Mode)

**Milestone 5 — Budgeting & Recurring**
- Phase 11: Budgeting
- Phase 12: Recurring Transactions

**Milestone 6 — Import / Export**
- Phase 13: CSV Export & QIF Export
- Phase 14: CSV Import with Column Mapping
- Phase 15: QIF Import
- Phase 16: Import Duplicate Detection & Auto-Reconcile

**Milestone 7 — Reporting & Settings**
- Phase 17: Reporting: Income vs. Expense & Net Worth
- Phase 18: Reporting: Spending-by-Category (with Charts)
- Phase 19: Settings & Data Portability Hub

**Milestone 8 — Hardening & Release**
- Phase 20: Performance Hardening at Scale
- Phase 21: Accessibility, Error-Handling & Empty-State Polish
- Phase 22: iOS Parity Pass & Release Hardening

---

# 12. Risks & Mitigations

## 12.1 Technical Risks
| Risk | Mitigation |
|---|---|
| KMP/CMP ecosystem is fast-moving; pinned versions may lag "current stable" by the time development starts | Source doc explicitly says pull latest stable at start — treat Section 6's version numbers as reference-only defaults, confirmed at Phase 0 kickoff. |
| Local DB choice (SQLDelight vs. Room KMP) picked early could prove wrong later | Repository pattern (Section 6.9) isolates the choice; swap is a Phase 1/data-layer-only change if needed. |
| Floating-point/decimal precision bugs in money math | Use a fixed-point/BigDecimal-equivalent type from Phase 2 onward; dedicated unit tests. |
| QIF's loosely-standardized, dialect-varying format | Document and test against one explicit, common dialect (Section 9, Phases 13/15); do not attempt universal QIF support in v1. |
| iOS-specific KMP library gaps surfacing late | Continuous iOS smoke-testing per milestone (Section 10 recommendation), not just Phase 22. |

## 12.2 Product Risks
| Risk | Mitigation |
|---|---|
| Multiple functional details are genuinely undefined in the source doc (explicitly deferred to future docs) | Every such gap is called out as an Assumption (Section 15) with a proposed default, so implementation isn't blocked, but each should be confirmed with the product owner before or during the relevant phase. |
| "Fast entry above everything else" is a strong, easy-to-erode priority as features accrete | Quick-add (Phase 9) explicitly reuses, rather than reimplements, core entry components, keeping the fast path the single source of truth. |
| Scope creep toward business-accounting or sync features | Section 4's Out of Scope list is explicit and sourced directly from the doc's stated non-goals; any such request should be treated as a new PRD, not a v1 addition. |

## 12.3 Architecture Risks
| Risk | Mitigation |
|---|---|
| Domain-layer balance invariant only enforced in application code, not the DB engine itself | Defense-in-depth: validated before every write in the use-case layer (Phase 2), and all splits for one transaction are written atomically (Section 6.12/6.3). |
| Schema not accommodating a known-future feature (tag-filtered reports) | Explicitly designed in from Phase 6/7 (Section 7.1 `transaction_tag` table) even though the filter UI itself is deferred, per source doc's own instruction. |
| Over-building toward a hypothetical future server/sync layer | Explicitly not designed against in v1 (Section 8); revisit only if/when cloud backup becomes an actual future PRD. |

## 12.4 Performance Risks
| Risk | Mitigation |
|---|---|
| Registers/reports degrading with multi-year transaction history | Explicit Phase 20 hardening milestone against a seeded large dataset; indexes designed up front (Section 7.4) rather than retrofitted. |
| Large CSV/QIF import files blocking UI or exhausting memory | Chunked/streamed processing in importers (Phases 14–15), validated with 5,000+ row test files in Phase 20. |
| Naive account-hierarchy rollup recomputation at scale | Indexed parent-lookup queries from Phase 5; escalate to a cached/materialized rollup strategy only if profiling in Phase 20 shows it's needed. |

---

# 13. Future Enhancements
(Deferred beyond v1 — see also Section 4)

- Friend/bill-splitting (explicitly mentioned only as an aspirational "eventually" in the source doc's intro; not in the v1 functional checklist).
- Tag-based filtering of reports (schema already supports it per Section 7.1; UI/feature work deferred).
- Budget alerts/notifications (rollover/reset behavior is v1; proactive alerts are not requested in the source checklist).
- Multi-currency support for personal use (business multi-currency consolidation is explicitly out of scope permanently; personal multi-currency could be a considered future addition).
- Optional, user-controlled backup to a user-owned cloud location (distinct from the explicitly-excluded "cloud sync / multi-device sync / server component" — would need its own PRD to define scope carefully so it doesn't violate the local-first principle).
- Tablet/desktop-adaptive layouts, building on the Material 3 Adaptive foundation already used in v1.
- Investment/asset tracking beyond simple Asset accounts (explicitly out of scope per source doc's non-goals).
- Detailed follow-up specs the source doc names directly (Section 8 of source): transaction entry UX detail, account management UX detail, reconciliation flow detail, budgeting rules detail, recurring transaction rules detail, CSV/QIF mapping & conflict-resolution detail, reporting detail, friend-splitting detail — each of these may refine or extend the v1 implementation once written.

---

# 14. Definition of Done

The project (v1) is considered complete when **all** of the following hold:

1. All 29 numbered functional requirements from the source doc's checklist (§6) are implemented, verified via their phase's acceptance criteria (Section 9), and traceable in the matrix (Section 16).
2. The app runs fully offline on both Android and iOS with zero network dependency for any implemented feature.
3. The double-entry invariant (debits = credits) is provably unbreakable from the UI — verified via both automated tests (Phase 2) and manual attempts to force an unbalanced save (Phase 9's checklist and Phase 21's error-path audit).
4. A user can export their complete data set to both CSV and QIF, and re-import it, with round-trip fidelity (Phases 13–16).
5. Account registers and the three report types remain responsive against a seeded multi-year, multi-thousand-transaction dataset (Phase 20 sign-off).
6. All identified Assumptions (Section 15) have been either confirmed by the product owner or implemented per their documented proposed default with no open blocking ambiguity.
7. Accessibility (font scaling, theming) and error-handling audits (Phase 21) are complete with no unresolved high-severity findings.
8. iOS and Android have verified feature parity (Phase 22 sign-off) — no platform-specific functional gaps.
9. No telemetry, no ads, and no account/login requirement exist anywhere in the shipped app, per the source doc's explicit non-functional requirements.
10. Every module in Section 2 has automated test coverage for its domain-layer logic at minimum, per NFR 5.8.

---

# 15. Appendix

## 15.1 Assumptions
The source document is an explicit top-level spec that defers many UX/behavior details to separate follow-up docs (§8 of source). Where this PRD needed to make an implementation-ready decision that the source doc doesn't specify, the assumption is listed here along with the proposed default used throughout this PRD. **Each should be confirmed with the product owner before/during its corresponding phase; none block starting Milestone 1.**

| # | Topic | Assumption / Proposed Default | Related Phase |
|---|---|---|---|
| A1 | Currency handling | Single-currency, fixed-point decimal precision (no explicit multi-currency support required by source doc) | Phase 2 |
| A2 | Account name uniqueness scope | Unique within parent/type scope, not globally unique across the whole account tree | Phase 4 |
| A3 | Deleting an account with transaction history | Blocked by default (archive is the safe path); hard delete only allowed for accounts with zero transaction history | Phase 4 |
| A4 | Reconciliation granularity | Tracked at the split level (per-account, per-leg), not the whole transaction | Phase 10 |
| A5 | Editing a reconciled transaction | Allowed but triggers a confirmation warning before saving the change | Phase 10 |
| A6 | Duplicate-match overwrite behavior | Auto-reconcile on match updates only reconciled status, never overwrites other user-entered fields | Phase 16 |
| A7 | Budget rollup on parent account with budgeted children | Parent budget's "actual" aggregates all descendant actuals; double-counting avoided by documenting that a parent budget and child budgets are complementary views, not summed together in reports | Phase 11 |
| A8 | Budget period proration for a budget started mid-period | No proration in v1 — first period simply tracks actuals from the start date to period end against the full target amount | Phase 11 |
| A9 | Budget rollover/reset default | Reset by default each period (simplest, least-surprising default); rollover offered as a per-budget opt-in setting | Phase 11 |
| A10 | Recurring auto-create vs. prompt-confirm default | Prompt-to-confirm by default, since a local-first app with no guaranteed background execution (esp. iOS) can't reliably guarantee silent auto-creation while the app is closed | Phase 12 |
| A11 | Recurring month-end date clamping | Clamp to the last valid day of the month (e.g. a "31st" schedule posts on the 30th in a 30-day month) | Phase 12 |
| A12 | CSV required fields for import | Date and amount are required at minimum; all other fields (payee, category, memo) are optional-but-recommended in the mapping step | Phase 14 |
| A13 | CSV supported delimiters/encoding | Comma and semicolon delimiters, UTF-8 encoding, for v1 | Phase 14 |
| A14 | Duplicate-detection matching algorithm | Exact match on date + amount required; description/payee similarity used only as a secondary, non-blocking signal | Phase 16 |
| A15 | QIF dialect supported | The common personal-finance QIF dialect (date, amount, payee, memo, category fields); exotic/vendor-specific QIF extensions not guaranteed | Phases 13, 15 |
| A16 | Payee entity model | First-class lightweight entity (auto-created on first use), not purely free-text-per-transaction, to support autocomplete and future "top payees" views | Phase 6 |
| A17 | Tag deletion behavior | Soft-detach — deleting a tag removes it from transactions but does not delete/alter the transactions themselves | Phase 6 |
| A18 | Default report date range | Current calendar month, on first opening a report | Phase 17 |
| A19 | At-rest data encryption | Not required by source doc; relies on OS-level app sandboxing only in v1 (flagged as an Open Question below, not a firm assumption, given it touches user data sensitivity) | N/A — Open Question |

## 15.2 Open Questions
(Distinct from Assumptions above — these are genuinely ambiguous enough that a default wasn't confidently proposed, and should be resolved with the product owner before the related phase, ideally before Milestone 1 given A19's cross-cutting nature.)

1. **At-rest encryption:** Should the local SQLite database be encrypted at rest (e.g. SQLCipher), given this is sensitive personal financial data, even though the source doc doesn't explicitly request it? This has architectural implications (driver choice) best decided before Phase 1.
2. **Account hard-delete policy:** Is "block delete if any transaction history exists, archive-only" (Assumption A3) the desired behavior, or should there be a "delete and reassign transactions to another account" flow instead?
3. **Backup/restore beyond CSV/QIF:** Is a full raw-database backup/restore (distinct from CSV/QIF, useful for exact device-to-device migration) desired in v1, or is CSV/QIF export considered sufficient for the "no lock-in" principle? (Currently treated as In Scope only via CSV/QIF per source doc; a raw DB backup/restore would be an addition beyond the literal checklist.)
4. **Budget scope on Income accounts:** Source doc says budgets apply to Expense "(and optionally Income)" accounts — is Income budgeting required for v1 or genuinely optional/deferrable? Currently scoped as In Scope per the literal wording, but flagged since "optionally" is ambiguous as a requirement-strength signal.

## 15.3 Glossary
- **Double-entry bookkeeping:** An accounting method where every transaction is recorded as two or more balanced entries (debits and credits) across accounts, so the books always self-check.
- **Split:** One line/leg of a transaction, referencing a single account and a signed amount; a transaction is composed of two or more splits that sum to zero.
- **Ledger:** The complete set of accounts and transactions that make up the user's financial records.
- **Register:** The per-account view of all transactions touching that account, with a running balance.
- **Reconciliation:** The process of confirming that recorded transactions match an external source of truth (e.g. a bank statement).
- **Rollup / rolled-up balance:** A parent account's balance including the sum of all its descendant (child) accounts' balances.
- **Payee:** Metadata on a transaction identifying who was paid or who paid the user; not an account.
- **Tag:** A free-form, multi-select, cross-cutting label on a transaction, used for filtering/reporting only, with no accounting effect.
- **Recurring schedule:** A template transaction plus a repeat frequency, used to auto-generate or prompt for future transactions.

## 15.4 Acronyms
- **PRD** — Product Requirements Document
- **KMP** — Kotlin Multiplatform
- **CMP** — Compose Multiplatform
- **CSV** — Comma-Separated Values
- **QIF** — Quicken Interchange Format
- **DI** — Dependency Injection
- **MVVM** — Model-View-ViewModel
- **NFR** — Non-Functional Requirement
- **FK** — Foreign Key
- **PK** — Primary Key
- **ANR** — Application Not Responding (Android)

---

# 16. Requirements Traceability Matrix

Every numbered requirement from the source document's functional checklist (§6, items 1–29), plus the goals/non-goals/NFRs that carry implementation weight, mapped to module, phase, acceptance criteria, and status.

| Req # | Requirement (source doc) | Module | Phase | Acceptance Criteria Ref | Status |
|---|---|---|---|---|---|
| 1 | Create/edit/delete transactions with 2+ balanced splits | Transactions | Phase 2 (validation), Phase 7 (UI) | Phase 2 & 7 AC | Planned |
| 2 | Simplified entry modes: Expense, Income, Transfer | Transactions | Phase 7 | Phase 7 AC | Planned |
| 3 | Full split-transaction editor (toggle) | Transactions | Phase 8 | Phase 8 AC | Planned |
| 4 | Quick-add flow, accessible anywhere, contextual defaults | Transactions | Phase 9 | Phase 9 AC | Planned |
| 5 | Optional payee attachment | Transactions / Payees | Phase 6 (entity), Phase 7 (UI) | Phase 7 AC | Planned |
| 6 | Optional multi-tag attachment | Transactions / Tags | Phase 6 (entity), Phase 7 (UI) | Phase 7 AC | Planned |
| 7 | Optional note/memo attachment | Transactions | Phase 7 | Phase 7 AC | Planned |
| 8 | Account CRUD under 5 types | Accounts | Phase 4 | Phase 4 AC | Planned |
| 9 | Nested/hierarchical accounts | Accounts | Phase 4 | Phase 4 AC | Planned |
| 10 | Account register (transactions + running balance) | Accounts | Phase 5 | Phase 5 AC | Planned |
| 11 | Current + rolled-up balances | Accounts | Phase 5 | Phase 5 AC | Planned |
| 12 | Reconciled vs. Unreconciled status | Reconciliation | Phase 10 | Phase 10 AC | Planned |
| 13 | Inline reconcile mode in register | Reconciliation | Phase 10 | Phase 10 AC | Planned |
| 14 | Auto-mark imported transactions reconciled on match | Reconciliation / Import-Export | Phase 16 | Phase 16 AC | Planned |
| 15 | Create budgets against Expense (optionally Income) accounts, defined period | Budgeting | Phase 11 | Phase 11 AC | Planned |
| 16 | Actual-vs-budget progress per account | Budgeting | Phase 11 | Phase 11 AC | Planned |
| 17 | Rollover/reset budgets period-to-period | Budgeting | Phase 11 | Phase 11 AC | Planned |
| 18 | Recurring transaction template (daily/weekly/monthly/custom) | Recurring | Phase 12 | Phase 12 AC | Planned |
| 19 | Auto-create or prompt-confirm recurring transactions | Recurring | Phase 12 | Phase 12 AC | Planned |
| 20 | Edit/cancel existing recurring schedule | Recurring | Phase 12 | Phase 12 AC | Planned |
| 21 | Import from CSV with column mapping | Import/Export | Phase 14 | Phase 14 AC | Planned |
| 22 | Import from QIF | Import/Export | Phase 15 | Phase 15 AC | Planned |
| 23 | Export transactions/accounts to CSV | Import/Export | Phase 13 | Phase 13 AC | Planned |
| 24 | Export transactions/accounts to QIF | Import/Export | Phase 13 | Phase 13 AC | Planned |
| 25 | Duplicate detection during import | Import/Export | Phase 16 | Phase 16 AC | Planned |
| 26 | Income vs. expense report, selectable date range | Reporting | Phase 17 | Phase 17 AC | Planned |
| 27 | Net worth / balance-by-account-type report | Reporting | Phase 17 | Phase 17 AC | Planned |
| 28 | Spending-by-category breakdown, chart-based | Reporting | Phase 18 | Phase 18 AC | Planned |
| 29 | Tag-filterable reports (data model only; UI deferred) | Reporting / Tags | Phase 6 (schema), Phase 18 (noted, not built) | Phase 6 AC (schema supports it) | Planned (schema only — feature explicitly deferred) |
| Goal | Fast transaction entry as top priority | Transactions | Phase 7, Phase 9 | Phase 7 & 9 AC | Planned |
| Goal | Full double-entry engine under the hood | Domain/Ledger | Phase 2 | Phase 2 AC | Planned |
| Goal | 100% local-first, no account/server/internet dependency | Architecture-wide | Phase 0–3 (foundation), verified Phase 22 | Section 14 DoD #2 | Planned |
| Goal | No vendor lock-in, portable open formats | Import/Export | Phases 13–16 | Section 14 DoD #4 | Planned |
| NFR | Performance at scale (years of history, thousands of txns) | Cross-cutting | Phase 20 | Section 14 DoD #5 | Planned |
| NFR | No ads, no telemetry-by-default, no account requirement | Cross-cutting / Settings | Verified throughout, signed off Phase 21–22 | Section 14 DoD #9 | Planned |
| Non-goal | No business accounting features | — | Out of Scope (Section 4) | N/A | Excluded (by design) |
| Non-goal | No cloud sync / multi-device / server | — | Out of Scope (Section 4) | N/A | Excluded (by design) |
| Non-goal | No desktop/tablet layouts (phone-only v1) | — | Out of Scope (Section 4) | N/A | Excluded (by design) |
| Non-goal | No investment/stock tracking | — | Out of Scope (Section 4) | N/A | Excluded (by design) |
| Non-goal | No loan amortization schedules | — | Out of Scope (Section 4) | N/A | Excluded (by design) |
| Deferred | Friend-splitting | — | Future Enhancements (Section 13) | N/A | Deferred (post-v1) |

---

*End of document.*
