# 05. Splitwise

## 1. Problem Statement

Design an expense-sharing system that supports group creation, expense splitting, cumulative balance tracking, and full or partial settlements.

## 2. Clarifying Questions

- Can users create groups and add members?
- What information is required for an expense?
- Which splitting methods are supported?
- Who records settlements?
- Are partial settlements allowed?
- Are balances maintained per group or globally?
- Is payment integration required?

Assumptions:

- One payer per expense.
- Equal, exact-amount, and percentage-based splits are supported.
- Expenses and settlements are manually recorded.
- Balances are independent across groups.
- Two-member groups can represent individual friendships.

Out of scope: UI, debt simplification, payment integration, multiple currencies, expense editing/deletion, and concurrency.

## 3. Functional Requirements

- Create groups and add members using unique IDs.
- Record expenses with name, amount, payer, and participants.
- Calculate shares using equal, exact, or percentage-based splits.
- Maintain net balances between users within each group.
- Display how much each member owes or is owed.
- Record full or partial settlements.
- Maintain expense and settlement history.

## 4. Classes and Methods

| Class | Responsibility | Methods |
|---|---|---|
| `Group` | Groups and members | `create_group()`, `add_members()` |
| `Expense` | Expense records and share calculation | `create_expense()`, `split_equal()`, `split_percent()`, `split_amount()` |
| `Balance` | Cumulative outstanding debts | `update_balance()`, `get_balance()` |
| `Settlement` | Repayments and settlement history | `settle()` |

`Expense` and `Settlement` use `Balance` to update outstanding debts.

## 5. Data Structures

Groups store member IDs and names:

```text
group_id
    ├── group_name
    └── participants
          └── user_id: name
```

Expenses store each participant's calculated share:

```text
group_id
    └── expense_id
          ├── expense_name
          ├── total_amount
          ├── payer_id
          └── participants
                └── user_id: share_amount
```

Balances are indexed as `group → creditor → debtor`:

```python
balances = {
    1: {
        "B": {"A": 20},   # A owes B $20
        "A": {"C": 40},   # C owes A $40
    },
    2: {
        "B": {"A": 100},  # A owes B $100
    },
}
```

```python
from collections import defaultdict

balances = defaultdict(
    lambda: defaultdict(lambda: defaultdict(int))
)
```

Maintain a separate settlement history containing group ID, debtor, creditor, and amount. Store money as integer cents.

## 6. Core Logic

Expense creation:

- Validate group membership and split details.
- Calculate every participant's share.
- Save the expense in the expense dictionary.
- For each participant except the payer, add a debt from that participant to the payer.

Net the two directions so only one balance remains positive:

```python
def update_balance(self, group_id, creditor_id, debtor_id, amount):
    b = self.balances[group_id]

    forward = b[creditor_id][debtor_id]
    reverse = b[debtor_id][creditor_id]
    net = forward + amount - reverse

    if net >= 0:
        b[creditor_id][debtor_id] = net
        b[debtor_id][creditor_id] = 0
    else:
        b[debtor_id][creditor_id] = abs(net)
        b[creditor_id][debtor_id] = 0
```

Example: if A owes B `$50` and a new expense causes B to owe A `$70`, the net result is B owing A `$20`.

Settlement:

```python
def settle(self, group_id, debtor_id, creditor_id, amount):
    b = self.balances[group_id]
    outstanding = b[creditor_id][debtor_id]

    if amount <= 0 or amount > outstanding:
        return False

    b[creditor_id][debtor_id] -= amount
    return True
```

After a successful settlement, record it in settlement history.

## 7. Concurrency and Design Considerations

- No concurrency handling is required in the initial design.
- Use unique IDs for groups, users, expenses, and settlements.
- Validate exact amounts and ensure percentages sum to `100%`.
- Handle rounding when splitting equally.
- Maintain balances incrementally instead of recalculating all historical expenses.
- Pairwise balance update: `O(1)` average.
- Settlement: `O(1)` average.
- Expense creation: `O(K)`, where `K` is the number of participants.
- Retrieve a user's balances: `O(M)`, where `M` is the number of group members.

Extensibility:

- Use a Strategy Pattern for equal, exact, percentage, and future split types.
- Debt simplification can reduce chains such as `A → B → C`; it is out of scope initially.
