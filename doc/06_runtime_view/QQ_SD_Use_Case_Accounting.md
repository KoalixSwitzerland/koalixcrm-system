# Use Cases — Accounting Domain

The Accounting domain owns the chart of accounts (`Account`), fiscal periods (`AccountingPeriod`), double-entry
records (`Booking`), product categories with their assignment to products (`ProductCategory`,
`ProductCategoryAssignment`) and the accounts per tax rate (`TaxAccountAssignment`).

- Every record of these models belongs to exactly one workspace; all lists, choices, sums and reports cover that
  workspace only ([REQ-0055](../01_introduction_and_goals/requirements/REQ-0055.md)).
- The app `koalixcrm/accounting/` is optional. `core`, `contracts` and `products` work without it; the accounting
  app adds its inlines and actions to their Admin screens.
- Roles ([REQ-0053](../01_introduction_and_goals/requirements/REQ-0053.md), row «Buchhaltung»): Admin reads,
  creates, changes and deletes; Accounting reads, creates and changes. Superusers have every right.
- The REST API is mounted at `/koalixcrm_accounting/api/v1/<workspace_id>/`.

## System Actors

| Actor | Type | Interface |
|---|---|---|
| Accounting user (role Admin or Accounting) | Human | Django Admin, REST API |
| Superuser | Human | Django Admin; shared master data |
| PDF Export Service | External Java service | Renders queued `PDFExportProcess` rows |

---

## UC-ACC-01: Manage Chart of Accounts

**Actor:** Accounting user

**Interfaces:** Django Admin (`/admin/accounting/account/`), REST API (`accounts/`)

**Preconditions:** A workspace is active.

**Main flow**

1. The user creates an account with number, title, type (`A` assets, `L` liabilities, `E` earnings,
   `S` spendings), description and the special-purpose flags.
2. The system saves the account in the active workspace.
3. The account list shows number, type, title and the sum of all bookings of the account.

**Alternative flows**

- **Second open interest account:** The system rejects it and names the rule.
- **Delete:** The system refuses the deletion while a booking, product category or tax account assignment refers
  to the account ([REQ-0050](../01_introduction_and_goals/requirements/REQ-0050.md)).

**Behavioral Acceptance Criteria**

- [ ] AC-1: The list shows only accounts of the active workspace.
- [ ] AC-2: The user creates one open interest account in each workspace.
- [ ] AC-3: The user sees an error message when saving a second open interest account in the same workspace.

---

## UC-ACC-02: Manage Accounting Periods

**Actor:** Accounting user

**Interfaces:** Django Admin (`/admin/accounting/accountingperiod/`), REST API (`accounting-periods/`)

**Main flow**

1. The user creates a period with title, begin date, end date and optionally the templates for balance sheet and
   profit/loss statement.
2. The system saves the period in the active workspace.
3. The change form lists the bookings of the period.

**Alternative flows**

- **Begin after end:** The system rejects the period.
- **Delete:** The system refuses the deletion while bookings belong to the period
  ([REQ-0050](../01_introduction_and_goals/requirements/REQ-0050.md)).

**Behavioral Acceptance Criteria**

- [ ] AC-1: The template choices offer only templates of the active workspace.
- [ ] AC-2: The booking list of a period offers no change and no deletion of a booking with a document reference.

---

## UC-ACC-03: Manage Double-Entry Bookings

**Actor:** Accounting user

**Interfaces:** Django Admin (`/admin/accounting/booking/`), REST API (`bookings/`)

A booking moves an amount from `from_account` to `to_account` within one accounting period
([REQ-0057](../01_introduction_and_goals/requirements/REQ-0057.md)).

**Main flow**

1. The user enters accounts, amount, booking date, period and description.
2. The system records the signed-in user as staff and saves the booking in the active workspace.

**Alternative flows**

- **Correction of a booked invoice:** The user creates and books a credit note (UC-ACC-10).
- **Correction of a payment or refund:** The user creates a counter booking without a document reference.
- **Booking without a document reference:** The user changes it; a user with the delete right deletes it.

**Behavioral Acceptance Criteria**

- [ ] AC-1: Account and period choices offer only records of the active workspace.
- [ ] AC-2: An amount below 0.01 produces an error message.
- [ ] AC-3: A booking with a document reference is displayed read-only, without a delete button.
- [ ] AC-4: The booking form offers no input for the document reference.

---

## UC-ACC-04: Manage Product Categories

**Actor:** Accounting user

**Interfaces:** Django Admin (`/admin/accounting/productcategory/`), REST API (`product-categories/`), inline on the
product change form (UC-PP-06)

A product category names the profit account (type `E`) and the loss account (type `S`) of its products.

**Main flow**

1. The user creates a category with title, profit account and loss account.
2. The user assigns products to the category on the product change form.

**Alternative flows**

- **Change of accounts:** The new accounts apply to bookings made afterwards.
- **Delete:** The system refuses the deletion while a product is assigned to the category
  ([REQ-0050](../01_introduction_and_goals/requirements/REQ-0050.md)).

**Behavioral Acceptance Criteria**

- [ ] AC-1: Account and category choices offer only records of the active workspace.
- [ ] AC-2: A product belongs to at most one category.

---

## UC-ACC-05: Assign Tax Accounts

**Actor:** Accounting user

**Interfaces:** Django Admin (`/admin/accounting/taxaccountassignment/`), inline on the tax change form

Each workspace names an asset account and a liability account for each of its tax rates
([REQ-0059](../01_introduction_and_goals/requirements/REQ-0059.md)). Sales documents book the
tax to the liability account ([REQ-0055](../01_introduction_and_goals/requirements/REQ-0055.md)).

**Main flow**

1. The user selects a tax rate and the accounts.
2. The system saves the assignment for the active workspace.

**Alternative flows**

- **Missing assignment:** The booking of a document with tax at this rate is rejected (UC-ACC-08).
- **The rate changes:** The user creates a new tax rate with its accounts and assigns it to the products. Documents
  calculated before keep their rate. A booked tax rate cannot be changed.

**Behavioral Acceptance Criteria**

- [ ] AC-1: The user sees and changes only tax rates and assignments of the active workspace.
- [ ] AC-2: The form of a booked tax rate shows its rate and name read-only and its accounts editable.

---

## UC-ACC-06: Generate Balance Sheet PDF

**Actor:** Accounting user

**Interface:** Django Admin period list, action `create_pdf_of_balance_sheet`

**Main flow**

1. The user selects one or more periods and runs the action.
2. The system queues one `PDFExportProcess` per period in the active workspace.
3. The PDF Export Service reads the report data of the period and renders the PDF.

```mermaid
flowchart TD
    A([Accounting user]) --> B[Select periods and run action]
    B --> C{Active workspace?}
    C -->|No| D[Error message]
    C -->|Yes| E{Template set on period?}
    E -->|No| F[Error message, period skipped]
    E -->|Yes| G[(Queue PDFExportProcess)]
    G --> H[PDF Export Service renders]
```

**Behavioral Acceptance Criteria**

- [ ] AC-1: The PDF contains only accounts and bookings of the workspace of the period.
- [ ] AC-2: A period without a template produces an error message that names the period.
- [ ] AC-3: Without an active workspace the action produces an error message and no export.

---

## UC-ACC-07: Generate Profit-and-Loss Statement PDF

**Actor:** Accounting user

**Interface:** Django Admin period list, action `create_pdf_of_profit_loss_statement`

The flow is that of UC-ACC-06 with the template for the profit/loss statement.

**Behavioral Acceptance Criteria**

- [ ] AC-1: The PDF contains only accounts and bookings of the workspace of the period.
- [ ] AC-2: A period without a template produces an error message that names the period.

---

## UC-ACC-08: Register Invoice in Accounting

**Actor:** Accounting user

**Interface:** Django Admin invoice list, action `register_invoice_in_accounting`

**Preconditions:** The invoice is calculated; every position has a product with a product category; the workspace
has an open interest account, a booking currency, tax account assignments and one period that covers the invoice
date ([REQ-0056](../01_introduction_and_goals/requirements/REQ-0056.md)).

**Main flow**

1. The user selects invoices and runs the action.
2. The system books the net amount per profit account and tax rate, and the tax per tax rate, to the open interest
   account. Each booking refers to its tax rate.
3. The system reports the success.

```mermaid
flowchart TD
    A([Accounting user]) --> B[Run action on invoices]
    B --> C{All conditions met?}
    C -->|No| D[Message with invoice and reason, no booking]
    C -->|Yes| E[(Net bookings per profit account and tax rate)]
    E --> F[(Tax bookings per tax rate)]
    F --> G[Success message]
```

**Alternative flows**

- **Already booked:** The system rejects the invoice.
- **Position without product:** The system rejects the whole invoice and names the positions. The user assigns a
  product to each of them and runs the action again.
- **Totals do not match the positions:** The system rejects the invoice; the user recalculates and checks it before
  booking it.
- **The product has another tax rate since the calculation:** The system books the stored amounts, as printed on the
  invoice, with the tax rate of the calculation.
- **No tax rate gives the stored tax:** The system rejects the invoice and names the positions. The user gives the
  product the tax rate the invoice was calculated with.
- **Cancellation:** The user creates a credit note over all positions and books it (UC-ACC-10). A change of the
  invoice status books nothing.

**Behavioral Acceptance Criteria**

- [ ] AC-1: The sum of the bookings equals the gross total of the invoice.
- [ ] AC-2: A rejected invoice produces a message with its number and the reason.
- [ ] AC-3: Booking the same invoice a second time produces a message and no booking.
- [ ] AC-4: A booked invoice shows its positions, discount and currency read-only.

---

## UC-ACC-09: Register Payment in Accounting

**Actor:** Accounting user

**Interface:** Django Admin invoice list, action `register_payment_in_accounting` (two steps)

**Main flow**

1. The user selects exactly one invoice and runs the action.
2. The user enters the amount and selects an asset account.
3. The system books the amount from the open interest account to the selected account, with the invoice as
   reference and the current day as booking date
   ([REQ-0057](../01_introduction_and_goals/requirements/REQ-0057.md)).

**Alternative flows**

- **Cancel:** No booking is created.
- **Partial or excess payment:** The system books the entered amount.
- **Invoice not booked:** The system books the payment.

**Behavioral Acceptance Criteria**

- [ ] AC-1: Selecting several invoices produces an error message.
- [ ] AC-2: The account choice offers asset accounts of the active workspace without the open interest account.
- [ ] AC-3: An amount below 0.01 produces an error message.

---

## UC-ACC-10: Register Credit Note in Accounting

**Actor:** Accounting user

**Interface:** Django Admin credit note list, action `register_credit_note_in_accounting`

**Main flow**

1. The user selects credit notes and runs the action.
2. The system books each credit note in reverse to an invoice: from the open interest account to the profit
   accounts and tax accounts, split by tax rate as in UC-ACC-08 ([REQ-0056](../01_introduction_and_goals/requirements/REQ-0056.md)).
3. The system sets the status of each booked credit note to «Booked».

**Alternative flows**

- **Corrected invoice not booked:** The system rejects the credit note.
- **Credit note without corrected invoice:** The system books it.
- **Already booked:** The system rejects the credit note.
- **Position without product:** As in UC-ACC-08.

**Behavioral Acceptance Criteria**

- [ ] AC-1: The sum of the bookings equals the gross total of the credit note.
- [ ] AC-2: A rejected credit note produces a message with its number and the reason.
- [ ] AC-3: The list shows the status «Booked» for a booked credit note.

---

## UC-ACC-11: Register Refund of a Credit Note

**Actor:** Accounting user

**Interface:** Django Admin credit note list, action `register_refund_in_accounting` (two steps)

**Preconditions:** The credit note is booked.

**Main flow**

1. The user selects exactly one credit note and runs the action.
2. The user enters the amount and selects an asset account.
3. The system books the amount from the selected account to the open interest account, with the credit note as
   reference ([REQ-0057](../01_introduction_and_goals/requirements/REQ-0057.md)).

**Alternative flows**

- **Cancel:** No booking is created.
- **Credit note not booked:** The system rejects the refund.

**Behavioral Acceptance Criteria**

- [ ] AC-1: Selecting several credit notes produces an error message.
- [ ] AC-2: The account choice offers asset accounts of the active workspace without the open interest account.
- [ ] AC-3: An amount below 0.01 produces an error message.
