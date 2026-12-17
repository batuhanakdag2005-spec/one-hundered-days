# Section 3 / Day 3 — Testing in the Life Cycle

Course day 11. Product: Smart Kitchen Assistant. These task notes follow the official day and the mini-spec.

## Task 1 — Testing Levels

**Unit test.** One piece is tested alone. Example: `Receipt Reader` receives one receipt line and returns `ProductName` and `ReceiptQuantity`. The screen and the database are not involved.

**Integration test.** Two pieces are tested together. Example: a readable receipt line passes through `Receipt Reader` into `Database`, and `InventoryItem.CurrentQuantity` increases by `ReceiptQuantity`.

**End-to-end test.** The family uses the real panel path. Example: a family member scans a receipt and then sees the new name and quantity on the inventory screen.

## Task 2 — Map to Stories

Story: As a family member, I want to view the current food inventory, so that I can check what we have at home.

- **Unit:** The database read returns the stored name and quantity for one item.
- **Integration:** The user interface asks the local database for the inventory and receives that list.
- **End-to-end:** The family opens the inventory on the panel and sees the same names and quantities that were saved.

## Task 3 — Bug Life Cycle

Bug: after a receipt scan, milk shows a quantity of 4 even though the receipt says 2.

1. **Report:** The family says which product, which receipt, and what the screen shows.
2. **Triage:** This is high severity because the family may buy food they already have. It is fixed before new features.
3. **Fix:** The receipt quantity is added once. A second write of the same line is removed.
4. **Verify:** The integration test scans a receipt with milk 2 and expects `CurrentQuantity` to increase by 2, not by 4.
5. **Close:** The family scans the same kind of receipt and the screen shows the expected quantity. The bug is closed.

## Task 4 — Quality Is Not Only QA

The developer owns quality before handoff. For this panel, the developer writes the unit and integration tests, checks that data stays on the device, and tries one unclear voice command. QA then runs the end-to-end path with a real receipt. QA does not receive an untested scan button.
