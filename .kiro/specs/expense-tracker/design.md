# Design Document: Expense Tracker

## Overview

The Expense Tracker is a client-side web application built with vanilla HTML, CSS, and JavaScript (no framework required). It allows users to record daily spending transactions, view them in a scrollable list, delete entries, monitor a running total balance, and visualize category-level spending through an interactive pie chart.

All state is managed in-memory in the browser. There is no backend or persistent storage — the application resets on page reload. The UI is a single-page layout with four main regions: the balance display at the top, the input form, the transaction list, and the pie chart.

### Technology Choices

| Concern | Choice | Rationale |
|---|---|---|
| Language | Vanilla JavaScript (ES6+) | No build tooling needed; straightforward for a single-page app |
| Charting | [Chart.js](https://www.chartjs.org/) (v4) | Lightweight, well-documented, easy pie/doughnut chart support |
| Styling | Plain CSS | Keeps dependencies minimal |
| Testing | [Vitest](https://vitest.dev/) + [fast-check](https://fast-check.io/) | Vitest for unit/property tests; fast-check for property-based testing |

---

## Architecture

The application follows a simple **Model → View → Controller** pattern without a framework:

```
┌─────────────────────────────────────────────────────────┐
│                        index.html                        │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Balance UI  │  │  Input Form  │  │  Chart.js     │  │
│  │  (view)      │  │  (view)      │  │  Pie Chart    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬────────┘  │
│         │                 │                  │           │
│  ┌──────▼─────────────────▼──────────────────▼────────┐  │
│  │                   app.js (Controller)               │  │
│  │  - handleAddTransaction()                           │  │
│  │  - handleDeleteTransaction()                        │  │
│  │  - renderAll()                                      │  │
│  └──────────────────────┬──────────────────────────────┘  │
│                         │                                 │
│  ┌──────────────────────▼──────────────────────────────┐  │
│  │              store.js (Model / State)                │  │
│  │  - transactions: Transaction[]                       │  │
│  │  - addTransaction(tx)                                │  │
│  │  - deleteTransaction(id)                             │  │
│  │  - getTransactions()                                 │  │
│  │  - computeBalance()                                  │  │
│  │  - computeCategoryTotals()                           │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

**Data flow:**
1. User interacts with the Input Form or Transaction List.
2. The controller (`app.js`) calls the appropriate store function.
3. The store updates its in-memory array.
4. The controller calls `renderAll()`, which re-renders the balance, list, and chart from the current store state.

---

## Components and Interfaces

### 1. Store (`store.js`)

Manages the canonical in-memory state. Exported as a plain object/module.

```js
// store.js public API
addTransaction(transaction: Transaction): void
deleteTransaction(id: string): void
getTransactions(): Transaction[]
computeBalance(): number
computeCategoryTotals(): CategoryTotals
```

### 2. Validator (`validator.js`)

Pure functions that validate form input before submission. Returns structured error objects so the UI can display inline messages.

```js
// validator.js public API
validateForm(fields: FormFields): ValidationResult

// Types
FormFields  = { name: string, amount: string, category: string }
ValidationResult = { valid: boolean, errors: FieldErrors }
FieldErrors = { name?: string, amount?: string, category?: string }
```

### 3. Renderer (`renderer.js`)

Pure functions that take state and produce DOM mutations. No direct state access — all data is passed in.

```js
// renderer.js public API
renderBalance(balance: number): void
renderTransactionList(transactions: Transaction[]): void
renderPieChart(categoryTotals: CategoryTotals, chartInstance: Chart): Chart
```

### 4. Controller (`app.js`)

Wires DOM events to store operations and triggers re-renders.

```js
// app.js responsibilities
- Attach submit listener to Input_Form
- Attach delegated click listener to Transaction_List for delete controls
- Call validator before any store mutation
- Call renderAll() after every state change
```

### 5. Pie Chart (`chart.js` via CDN or npm)

Chart.js is used to render the pie chart. The renderer creates or updates a single `Chart` instance on a `<canvas>` element.

---

## Data Models

### Transaction

```ts
interface Transaction {
  id: string;          // UUID v4 — generated at creation time
  name: string;        // Item name, 1–100 characters
  amount: number;      // Non-negative float, max 2 decimal places
  category: Category;  // "Food" | "Transport" | "Fun"
  createdAt: number;   // Date.now() timestamp — used for ordering (newest first)
}
```

### Category

```ts
type Category = "Food" | "Transport" | "Fun";
```

### CategoryTotals

```ts
interface CategoryTotals {
  Food: number;
  Transport: number;
  Fun: number;
}
```

### FormFields

```ts
interface FormFields {
  name: string;
  amount: string;   // Raw string from input before parsing
  category: string; // Raw string from select before validation
}
```

### ValidationResult

```ts
interface ValidationResult {
  valid: boolean;
  errors: {
    name?: string;
    amount?: string;
    category?: string;
  };
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Adding a transaction increases the list length by exactly one

*For any* existing list of transactions and any valid new transaction (non-empty name, non-negative amount, valid category), calling `addTransaction` SHALL result in `getTransactions()` returning a list whose length is exactly one greater than before, and the new transaction SHALL be present in the returned list.

**Validates: Requirements 1.2**

---

### Property 2: Form reset after valid submission

*For any* valid set of form field values, after a successful submission the Input_Form fields SHALL all return to their default/empty state (name = `""`, amount = `""`, category = unselected placeholder).

**Validates: Requirements 1.3**

---

### Property 3: Empty and whitespace-only names are rejected with an error indicator

*For any* string composed entirely of whitespace characters (or the empty string) used as the item name, the Validator SHALL return `valid === false`, the `errors` object SHALL contain an entry for the `name` field, and the transaction list SHALL remain unchanged.

**Validates: Requirements 2.1, 2.2**

---

### Property 4: Negative and non-numeric amounts are rejected with the correct error message

*For any* amount value that is either not parseable as a number or is strictly less than zero, the Validator SHALL return `valid === false`, `errors.amount` SHALL contain a message stating the amount must be a number greater than or equal to zero, and the transaction list SHALL remain unchanged.

**Validates: Requirements 2.3, 2.4**

---

### Property 5: Zero and positive amounts are accepted when all other fields are valid

*For any* amount value that is a number greater than or equal to zero, combined with a non-empty name and a valid category, the Validator SHALL return `valid === true` with no errors.

**Validates: Requirements 2.5**

---

### Property 6: Balance always equals the arithmetic sum of all stored transaction amounts

*For any* sequence of add and delete operations on the transaction store, `computeBalance()` SHALL always equal the arithmetic sum of the `amount` fields of all currently stored transactions. This holds after every individual operation, including the initial empty state (balance = 0).

**Validates: Requirements 5.2, 5.3, 5.4**

---

### Property 7: Transaction list ordering — newest first

*For any* sequence of transactions added at distinct timestamps, `getTransactions()` SHALL return them ordered by `createdAt` descending (most recently added first).

**Validates: Requirements 3.1**

---

### Property 8: Category totals are consistent with stored transactions

*For any* set of transactions, `computeCategoryTotals()` SHALL return an object where each category's value equals the sum of amounts of all transactions in that category, and the sum of all category totals SHALL equal `computeBalance()`.

**Validates: Requirements 6.1, 6.2, 6.3**

---

### Property 9: Deleting a transaction removes it and updates all derived state

*For any* transaction that exists in the store, after calling `deleteTransaction(id)`, `getTransactions()` SHALL not contain that transaction, `computeBalance()` SHALL exclude its amount, and `computeCategoryTotals()` SHALL exclude its contribution to its category.

**Validates: Requirements 4.2, 4.3, 4.4**

---

### Property 10: Amount currency formatting round-trip

*For any* valid transaction amount (non-negative number with up to 2 decimal places), formatting it as a currency string SHALL produce a string with exactly two digits after the decimal point, and parsing the numeric portion back SHALL yield a value equal to the original amount rounded to 2 decimal places.

**Validates: Requirements 3.1, 5.5**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Empty name field | Validator returns `errors.name`; UI shows inline error adjacent to field |
| Empty amount field | Validator returns `errors.amount`; UI shows inline error adjacent to field |
| No category selected | Validator returns `errors.category`; UI shows inline error adjacent to field |
| Amount is negative | Validator returns `errors.amount` with message "Amount must be a number ≥ 0" |
| Amount is non-numeric | Validator returns `errors.amount` with message "Amount must be a number ≥ 0" |
| Delete non-existent ID | `deleteTransaction` is a no-op; no error thrown (defensive guard) |
| Chart with no data | Renderer shows a "No spending data to visualize" message instead of rendering the canvas |
| Chart.js not loaded | Graceful degradation: chart section shows a load-error message |

Error indicators on the form persist until the user corrects the corresponding field. Errors are cleared field-by-field as the user fills them in, not all at once on re-submit.

---

## Testing Strategy

### Unit Tests (Vitest)

Focus on specific examples, edge cases, and integration points between components.

**store.js**
- Adding a transaction stores it and updates balance
- Deleting a transaction removes it and updates balance
- Empty store returns balance of 0.00
- `computeCategoryTotals` returns correct per-category sums

**validator.js**
- Empty name → invalid
- Whitespace-only name → invalid
- Negative amount → invalid with correct message
- Non-numeric amount → invalid with correct message
- Amount of 0 → valid
- All fields valid → valid result

**renderer.js**
- Balance of 0 renders as "0.00"
- Balance of 12.5 renders as "12.50"
- Transaction list renders newest-first order
- Empty transaction list renders empty-state message
- Empty category totals renders no-data message

### Property-Based Tests (Vitest + fast-check)

Each property test runs a minimum of **100 iterations**. Each test is tagged with a comment referencing the design property.

```
// Feature: expense-tracker, Property N: <property text>
```

**Properties to implement:**

| Property | Module | fast-check Arbitraries |
|---|---|---|
| P1: Add increases list length by 1 and transaction is present | store.js | `fc.array(validTx)`, `fc.record(validTxFields)` |
| P2: Form resets after valid submission | renderer.js / app.js | `fc.record(validFormFields)` |
| P3: Whitespace/empty names rejected with error indicator | validator.js | `fc.string().filter(s => s.trim() === '')` |
| P4: Negative/NaN amounts rejected with correct message | validator.js | `fc.oneof(fc.float({max: -0.01}), fc.string().filter(s => isNaN(Number(s))))` |
| P5: Non-negative amounts accepted | validator.js | `fc.float({min: 0})` |
| P6: Balance = sum of amounts (after any sequence of ops) | store.js | `fc.array(validTx, {minLength: 0, maxLength: 50})` |
| P7: Newest-first ordering | store.js | `fc.array(validTx, {minLength: 2})` |
| P8: Category totals consistent with transactions | store.js | `fc.array(validTx)` |
| P9: Delete removes transaction and updates derived state | store.js | `fc.array(validTx, {minLength: 1})` |
| P10: Amount format round-trip with exactly 2 decimal places | renderer.js | `fc.integer({min: 0, max: 999999}).map(n => n / 100)` |

### Integration / Smoke Tests

- Page loads without JS errors (smoke)
- Submitting the form end-to-end adds a row to the DOM list
- Clicking delete removes the row from the DOM list
- Chart canvas is present when at least one transaction exists

### Test Configuration

```js
// vitest.config.js
export default {
  test: {
    environment: 'jsdom',
    include: ['src/**/*.test.js'],
  }
}
```

Property tests use `fc.assert(fc.property(...), { numRuns: 100 })` as the minimum. Increase `numRuns` to 500 for critical financial calculation properties (P6, P8, P10).
