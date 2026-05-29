# Implementation Plan: Expense Tracker

## Overview

Implement a single-page expense tracker using vanilla HTML/CSS/JavaScript following the MVC pattern. The app is built in four modules — `store.js` (model), `validator.js` (validation), `renderer.js` (view), and `app.js` (controller) — with Chart.js v4 for the pie chart and Vitest + fast-check for property-based testing.

## Tasks

- [ ] 1. Set up project structure and test configuration
  - Create `src/` directory with `store.js`, `validator.js`, `renderer.js`, `app.js` as empty module stubs
  - Create `index.html` with the four layout regions: balance display, input form, transaction list, and chart canvas
  - Add `vitest.config.js` with `environment: 'jsdom'` and `include: ['src/**/*.test.js']`
  - Install `vitest` and `fast-check` as dev dependencies
  - Add Chart.js v4 via CDN `<script>` tag in `index.html`
  - _Requirements: 1.1, 3.1, 5.1, 6.1_

- [ ] 2. Implement the data store (`store.js`)
  - [ ] 2.1 Implement `addTransaction`, `deleteTransaction`, `getTransactions`
    - Maintain a private `transactions` array
    - `addTransaction(tx)` pushes the transaction and keeps the array sorted by `createdAt` descending
    - `deleteTransaction(id)` filters out the matching entry; no-op if ID not found
    - `getTransactions()` returns a shallow copy sorted by `createdAt` descending
    - _Requirements: 1.2, 3.1, 4.1, 4.2_

  - [ ]* 2.2 Write property test for `addTransaction` (Property 1)
    - **Property 1: Adding a transaction increases the list length by exactly one**
    - **Validates: Requirements 1.2**
    - Use `fc.array(validTx)` for initial state and `fc.record(validTxFields)` for the new transaction
    - Assert `getTransactions().length === before + 1` and the new transaction is present

  - [ ]* 2.3 Write property test for newest-first ordering (Property 7)
    - **Property 7: Transaction list ordering — newest first**
    - **Validates: Requirements 3.1**
    - Use `fc.array(validTx, { minLength: 2 })` with distinct `createdAt` values
    - Assert each consecutive pair satisfies `tx[i].createdAt >= tx[i+1].createdAt`

  - [ ] 2.4 Implement `computeBalance`
    - Sum the `amount` field of all stored transactions; return `0` when the list is empty
    - _Requirements: 5.2, 5.3, 5.4_

  - [ ]* 2.5 Write property test for balance correctness (Property 6)
    - **Property 6: Balance always equals the arithmetic sum of all stored transaction amounts**
    - **Validates: Requirements 5.2, 5.3, 5.4**
    - Use `fc.array(validTx, { minLength: 0, maxLength: 50 })` with `numRuns: 500`
    - Assert `computeBalance() === transactions.reduce((s, t) => s + t.amount, 0)` after every add/delete

  - [ ] 2.6 Implement `computeCategoryTotals`
    - Return `{ Food: number, Transport: number, Fun: number }` by summing amounts per category
    - _Requirements: 6.1, 6.2, 6.3_

  - [ ]* 2.7 Write property test for category totals consistency (Property 8)
    - **Property 8: Category totals are consistent with stored transactions**
    - **Validates: Requirements 6.1, 6.2, 6.3**
    - Use `fc.array(validTx)` with `numRuns: 500`
    - Assert each category total equals the per-category sum and the grand total equals `computeBalance()`

  - [ ]* 2.8 Write property test for delete correctness (Property 9)
    - **Property 9: Deleting a transaction removes it and updates all derived state**
    - **Validates: Requirements 4.2, 4.3, 4.4**
    - Use `fc.array(validTx, { minLength: 1 })`, pick a random entry to delete
    - Assert the deleted ID is absent from `getTransactions()`, excluded from `computeBalance()`, and excluded from `computeCategoryTotals()`

- [ ] 3. Checkpoint — store tests
  - Ensure all store unit and property tests pass; ask the user if questions arise.

- [ ] 4. Implement the validator (`validator.js`)
  - [ ] 4.1 Implement `validateForm(fields)`
    - Accept `{ name: string, amount: string, category: string }`
    - Return `{ valid: boolean, errors: { name?, amount?, category? } }`
    - Reject blank/whitespace-only names with an error on `errors.name`
    - Reject non-numeric or negative amounts with `errors.amount = "Amount must be a number ≥ 0"`
    - Reject missing/invalid category with an error on `errors.category`
    - Accept amount of `0` as valid
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ]* 4.2 Write property test for whitespace/empty name rejection (Property 3)
    - **Property 3: Empty and whitespace-only names are rejected with an error indicator**
    - **Validates: Requirements 2.1, 2.2**
    - Use `fc.string().filter(s => s.trim() === '')` for the name field
    - Assert `valid === false` and `errors.name` is defined

  - [ ]* 4.3 Write property test for negative/non-numeric amount rejection (Property 4)
    - **Property 4: Negative and non-numeric amounts are rejected with the correct error message**
    - **Validates: Requirements 2.3, 2.4**
    - Use `fc.oneof(fc.float({ max: -0.01 }), fc.string().filter(s => isNaN(Number(s))))` for the amount field
    - Assert `valid === false` and `errors.amount === "Amount must be a number ≥ 0"`

  - [ ]* 4.4 Write property test for non-negative amount acceptance (Property 5)
    - **Property 5: Zero and positive amounts are accepted when all other fields are valid**
    - **Validates: Requirements 2.5**
    - Use `fc.float({ min: 0 })` combined with a valid name and category
    - Assert `valid === true` with no errors

- [ ] 5. Checkpoint — validator tests
  - Ensure all validator unit and property tests pass; ask the user if questions arise.

- [ ] 6. Implement the renderer (`renderer.js`)
  - [ ] 6.1 Implement `renderBalance(balance)`
    - Select the balance display element and set its text to `balance.toFixed(2)`
    - _Requirements: 5.1, 5.5_

  - [ ]* 6.2 Write property test for amount currency formatting round-trip (Property 10)
    - **Property 10: Amount currency formatting round-trip**
    - **Validates: Requirements 3.1, 5.5**
    - Use `fc.integer({ min: 0, max: 999999 }).map(n => n / 100)` with `numRuns: 500`
    - Assert the formatted string has exactly two digits after the decimal point and parsing the numeric portion back yields the original value rounded to 2 decimal places

  - [ ] 6.3 Implement `renderTransactionList(transactions)`
    - Clear the list container and re-render all transaction rows (name, formatted amount, category, delete button)
    - Render an empty-state message when the array is empty
    - Rows appear in the order provided (newest-first ordering is the store's responsibility)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 4.1_

  - [ ] 6.4 Implement `renderPieChart(categoryTotals, chartInstance)`
    - If all category totals are zero, destroy any existing chart and show the no-data message; return `null`
    - If a `chartInstance` exists, update its data in place; otherwise create a new `Chart` on the canvas
    - Assign unique colors per category (Food, Transport, Fun)
    - Return the (new or updated) `Chart` instance
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

- [ ] 7. Checkpoint — renderer tests
  - Ensure all renderer unit and property tests pass; ask the user if questions arise.

- [ ] 8. Implement the controller and wire everything together (`app.js`)
  - [ ] 8.1 Implement `handleAddTransaction(event)`
    - Prevent default form submission
    - Read `name`, `amount`, `category` from the form fields
    - Call `validateForm`; if invalid, render inline errors and return early
    - Build a `Transaction` object with a UUID v4 `id` and `Date.now()` timestamp
    - Call `store.addTransaction(tx)`, then `renderAll()`
    - Reset the form fields to their default/empty state
    - _Requirements: 1.2, 1.3, 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ]* 8.2 Write property test for form reset after valid submission (Property 2)
    - **Property 2: Form reset after valid submission**
    - **Validates: Requirements 1.3**
    - Use `fc.record(validFormFields)` to generate valid inputs
    - Simulate form submission and assert all fields return to their default/empty state

  - [ ] 8.3 Implement `handleDeleteTransaction(event)`
    - Use event delegation on the transaction list container
    - Identify the delete button click and extract the transaction `id` from a `data-id` attribute
    - Call `store.deleteTransaction(id)`, then `renderAll()`
    - _Requirements: 4.2, 4.3, 4.4_

  - [ ] 8.4 Implement `renderAll()`
    - Call `renderBalance(store.computeBalance())`
    - Call `renderTransactionList(store.getTransactions())`
    - Call `renderPieChart(store.computeCategoryTotals(), chartInstance)` and update the stored `chartInstance`
    - _Requirements: 3.4, 4.3, 4.4, 5.3, 5.4, 6.2, 6.3_

  - [ ] 8.5 Bootstrap the app on `DOMContentLoaded`
    - Attach the submit listener to the Input_Form
    - Attach the delegated click listener to the Transaction_List container
    - Call `renderAll()` once to set the initial UI state (balance 0.00, empty list, no-data chart message)
    - _Requirements: 5.2, 3.3, 6.4_

- [ ] 9. Final checkpoint — full integration
  - Ensure all unit, property, and integration tests pass; ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at each layer boundary
- Property tests use `fc.assert(fc.property(...), { numRuns: 100 })` minimum; use `numRuns: 500` for P6, P8, and P10 (financial calculations)
- Unit tests and property tests are complementary — both should be present for critical modules
- All property test files must include the comment `// Feature: expense-tracker, Property N: <property text>`

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2", "2.3", "2.4"] },
    { "id": 3, "tasks": ["2.5", "2.6", "2.7", "2.8"] },
    { "id": 4, "tasks": ["4.1", "6.1"] },
    { "id": 5, "tasks": ["4.2", "4.3", "4.4", "6.2", "6.3"] },
    { "id": 6, "tasks": ["6.4"] },
    { "id": 7, "tasks": ["8.1", "8.3"] },
    { "id": 8, "tasks": ["8.2", "8.4"] },
    { "id": 9, "tasks": ["8.5"] }
  ]
}
```
