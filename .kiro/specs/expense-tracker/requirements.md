# Requirements Document

## Introduction

A personal expense tracker web application that allows users to record and manage their daily spending. Users can add transactions with a name, amount, and category, view a scrollable list of all transactions, delete individual entries, see their total balance update in real time, and visualize spending distribution across categories through an interactive pie chart.

## Glossary

- **App**: The personal expense tracker web application.
- **Transaction**: A single expense entry consisting of an item name, a monetary amount, and a category.
- **Transaction_List**: The scrollable UI component that displays all recorded transactions.
- **Input_Form**: The UI form component used to enter a new transaction's details.
- **Category**: A classification label for a transaction. Valid values are: Food, Transport, Fun.
- **Total_Balance**: The aggregate sum of all transaction amounts currently stored in the App.
- **Pie_Chart**: The visual chart component that displays the spending distribution broken down by category.
- **Validator**: The component responsible for checking that all required fields in the Input_Form are filled before submission.

---

## Requirements

### Requirement 1: Add a Transaction via Input Form

**User Story:** As a user, I want to fill in an item name, amount, and category and submit the form, so that the transaction is recorded in my expense list.

#### Acceptance Criteria

1. THE Input_Form SHALL provide a text field for Item Name (maximum 100 characters), a numeric field for Amount (accepting up to 2 decimal places), and a dropdown selector for Category with options: Food, Transport, and Fun, plus an unselected placeholder as the default state.
2. WHEN the user submits the Input_Form with all fields filled, THE App SHALL add the new Transaction to the Transaction_List.
3. WHEN the user submits the Input_Form with all fields filled, THE Input_Form SHALL reset the Item Name field to empty, the Amount field to empty, and the Category dropdown to its unselected placeholder state after the Transaction is added.

---

### Requirement 2: Input Validation

**User Story:** As a user, I want the form to prevent submission when fields are empty, so that I do not accidentally add incomplete transactions.

#### Acceptance Criteria

1. WHEN the user attempts to submit the Input_Form with one or more fields left empty, THE Validator SHALL prevent the Transaction from being added to the Transaction_List.
2. WHEN the user attempts to submit the Input_Form with one or more fields left empty, THE Validator SHALL display an inline error indicator adjacent to each empty field, and each error indicator SHALL persist until the corresponding field is filled.
3. WHEN the user attempts to submit the Input_Form with an Amount value that is not a number or is less than zero, THE Validator SHALL prevent the Transaction from being added to the Transaction_List.
4. WHEN the user attempts to submit the Input_Form with an Amount value that is not a number or is less than zero, THE Validator SHALL display an error message stating that the Amount must be a number greater than or equal to zero.
5. WHEN the user submits the Input_Form with an Amount value of zero or greater and all other fields filled, THE Validator SHALL allow the Transaction to be added to the Transaction_List.

---

### Requirement 3: Transaction List Display

**User Story:** As a user, I want to see all my recorded transactions in a scrollable list, so that I can review my spending history.

#### Acceptance Criteria

1. THE Transaction_List SHALL display each Transaction's item name, amount formatted as a currency value with two decimal places, and category, with the most recently added Transaction appearing first.
2. WHILE the number of Transactions exceeds the visible area of the Transaction_List, THE Transaction_List SHALL be scrollable to allow the user to view all entries.
3. WHILE no Transactions have been added, THE Transaction_List SHALL display an empty-state message indicating that no transactions exist yet.
4. WHEN a Transaction is added or deleted, THE Transaction_List SHALL update immediately to reflect the current set of Transactions without requiring a page refresh.

---

### Requirement 4: Delete a Transaction

**User Story:** As a user, I want to delete a transaction from the list, so that I can remove incorrect or unwanted entries.

#### Acceptance Criteria

1. THE Transaction_List SHALL display a delete control for each Transaction entry.
2. WHEN the user activates the delete control for a Transaction, THE App SHALL immediately and permanently remove that Transaction from the Transaction_List.
3. WHEN the user activates the delete control for a Transaction, THE App SHALL recalculate and update the Total_Balance to exclude the deleted Transaction's amount.
4. WHEN the user activates the delete control for a Transaction, THE App SHALL recalculate and update the Pie_Chart to reflect the revised spending distribution excluding the deleted Transaction.

---

### Requirement 5: Total Balance Display

**User Story:** As a user, I want to see my total spending balance at the top of the page, so that I always know how much I have spent in total.

#### Acceptance Criteria

1. THE App SHALL display the Total_Balance in the topmost section of the page, above the Input_Form and Transaction_List.
2. WHEN the App first loads with no Transactions, THE App SHALL display a Total_Balance of 0.00.
3. WHEN a Transaction is added, THE App SHALL immediately recalculate and update the Total_Balance to include the new Transaction's amount.
4. WHEN a Transaction is deleted, THE App SHALL immediately recalculate and update the Total_Balance to exclude the deleted Transaction's amount.
5. THE App SHALL display the Total_Balance formatted as a currency value with exactly two decimal places (e.g., 12.50, not 12.5 or 12.500).

---

### Requirement 6: Spending Distribution Pie Chart

**User Story:** As a user, I want to see a pie chart of my spending by category, so that I can understand where my money is going.

#### Acceptance Criteria

1. THE Pie_Chart SHALL display each Category (Food, Transport, Fun) that has at least one Transaction as a slice, where each slice represents that Category's percentage of the total spending, and each slice SHALL be labeled with the Category name.
2. WHEN a Transaction is added, THE Pie_Chart SHALL update to reflect the new spending distribution across all Categories.
3. WHEN a Transaction is deleted, THE Pie_Chart SHALL update to reflect the revised spending distribution across all Categories.
4. WHILE no Transactions have been added, THE Pie_Chart SHALL display a message stating that there is no spending data to visualize.
5. THE Pie_Chart SHALL assign a unique color to each Category such that no two Categories share the same color.
