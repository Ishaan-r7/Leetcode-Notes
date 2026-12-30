# 04. Vending Machine

## 1. Problem Statement

Design a vending machine that supports product selection, multiple items per order, cash or card payments, dispensing, inventory management, and owner notifications.

## 2. Clarifying Questions

- How are products and slots configured?
- Can customers purchase multiple items?
- Which payment methods are supported?
- How are out-of-stock products handled?
- Should the owner receive restocking notifications?
- Can multiple customers interact simultaneously?

Assumptions:

- One customer interacts with the machine at a time.
- A transaction can contain multiple items.
- Cash or card is supported, but not both in one transaction.
- Cancellation is allowed before payment.
- Dispensing succeeds in the initial design.

Out of scope: UI, payment gateway integration, payment retries, and concurrency.

## 3. Functional Requirements

- Configure slots with product details, price, and quantity.
- Add or remove items from a cart within available inventory.
- Calculate and display the total price.
- Process cash or card payments and return cash change.
- Maintain order history and payment status.
- Dispense items only after successful payment and update inventory.
- Notify the owner when a slot becomes empty and support restocking.
- Reset the machine after completion, cancellation, or payment failure.

## 4. Classes and Methods

| Class | Responsibility | Methods |
|---|---|---|
| `Inventory` | Product configuration and stock | `__init__()`, `update_stock()`, `restock()` |
| `Order` | Cart, order IDs, totals, and history | `add_items()`, `delete_items()`, `checkout()`, `cancel_order()` |
| `Payment` | Payment routing and outcomes | `payment_mode()`, `cash()`, `card()`, `payment_outcome()` |
| `Dispense` | Dispensing and inventory coordination | `dispense_items()` |
| `NotifyOwner` | Empty-slot notifications | `check_empty()`, `send_message()` |

## 5. Data Structures

Inventory is indexed by slot ID, so different slots can contain the same product:

```python
inventory = {
    "A1": {
        "item_id": 101,
        "item_name": "Coke",
        "item_price": 2,
        "item_count": 5,
    },
    "A2": {
        "item_id": 102,
        "item_name": "Chips",
        "item_price": 3,
        "item_count": 5,
    },
}
```

```python
# Active cart: slot_id → selected quantity
cart = {"A1": 2, "A2": 1}

# Order history indexed by order ID.
orders = {
    1: {
        "items": {"A1": 2, "A2": 1},
        "total": 7,
        "payment_status": "SUCCESS",
        "dispensed": True,
    }
}
```

Use an incrementing order ID. The `dispensed` flag prevents duplicate dispensing. Dictionary lookups and quantity updates are `O(1)` on average.

## 6. Core Logic

Add items while validating cumulative quantity:

```python
def add_items(self, order_id, slot_id, count):
    cart = self.orders[order_id]["items"]
    total_count = cart.get(slot_id, 0) + count

    if count > 0 and total_count <= self.inventory[slot_id]["item_count"]:
        cart[slot_id] = total_count
        return True

    return False
```

Delete items by decreasing quantity and removing the slot when its quantity reaches zero. Calculate the total as:

```text
total = Σ(item_price × selected_quantity)
```

Dispense only after successful payment and only once:

```python
def dispense_items(self, order_id):
    order = self.orders[order_id]

    if order["payment_status"] != "SUCCESS" or order["dispensed"]:
        return False

    for slot_id, count in order["items"].items():
        # Physically dispense items; assumed successful initially.
        self.inventory.update_stock(slot_id, count)

        if self.notify_owner.check_empty(slot_id):
            self.notify_owner.send_message(slot_id)

    order["dispensed"] = True
    return True
```

Failed payments retain order history, clear the active cart, and leave inventory unchanged.

## 7. Concurrency and Design Considerations

Transaction state machine:

```text
IDLE → SELECTING → PAYMENT → DISPENSING → IDLE
           ↓          ↓
        Cancel     Failure
           ↓          ↓
          IDLE       IDLE
```

- Cart editing and cancellation are allowed only during `SELECTING`.
- Dispensing requires successful payment.
- Cancellation is not allowed after successful payment.
- No mutex is required because the initial design supports one customer at a time.
- Keep inventory, order, payment, dispensing, and notification responsibilities separate.
- Use a common payment interface so cash and card implementations can be extended independently.

If partial dispensing failure is added later:

- Refund failed items only.
- Decrement inventory only for successfully dispensed items.
- Mark the jammed slot unavailable and notify the owner.
- Store `dispensed_items`, `failed_items`, `refund_amount`, and `dispense_status` in the order.

Payment success and dispensing success should remain separate states.
