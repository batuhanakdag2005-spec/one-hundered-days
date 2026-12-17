# Section 3 / Day 4 — Release Readiness and CI Basics

Course day 12. Product: Smart Kitchen Assistant, first release on the existing kitchen panel. These task notes follow the official day and the mini-spec.

## Task 1 — Release Checklist

Go-live for the first panel version:

1. Copy the current panel database to a backup before the new version starts.
2. Confirm the build contains receipt scan, inventory view, manual entry, and voice add or reduce.
3. Confirm the build contains no cloud address and no light or air-conditioner control.
4. Keep voice behind a switch on the panel so inventory view still works if voice fails.
5. Run the smoke test: scan one readable receipt, open the inventory, add one item by hand, and reduce one item by voice.
6. Keep the previous panel version ready to restore.
7. Tell the family the first version stays on this panel and does not leave the house.

## Task 2 — CI Purpose

Continuous integration builds and tests every change before it merges. For this product, CI runs the receipt reader unit test, the inventory update integration test, and the voice command test that refuses a quantity below zero. A red test stops the merge. The family is not the first person to discover a broken scan.

## Task 3 — Rollback Plan

If the new version shows wrong quantities or sends data off the panel:

1. Stop using the new version.
2. Install the previous panel version.
3. Restore the database backup taken before go-live.
4. Open the inventory and check one known item.
5. Leave voice off until the bad command is fixed.
6. Write down what the family saw, then fix it on a branch and review it again.

## Task 4 — Version Note

**v1.0 — Kitchen inventory on the panel**

- The family can scan a receipt, view name and quantity, add an item by hand, and add or reduce a quantity by voice.
- Unreadable receipt lines and unclear voice commands do not change the inventory.
- Data stays on the panel. Cloud services, lights, and the air conditioner are not in this version.
