# Section 3 / Day 2 — Code Review and Collaboration

Course day 10. Product: Smart Kitchen Assistant, first version on the kitchen panel. These task notes follow the official day and the mini-spec.

## Task 1 — Review Checklist

A reviewer uses this list before the inventory change merges into `main`.

1. A scanned line with a readable name and quantity is added to `InventoryItem`.
2. A line with no readable name or quantity is not added.
3. The inventory screen shows each product name and the current quantity.
4. A voice add updates the matching `ProductName` without a confirmation step.
5. A voice reduce never takes `CurrentQuantity` below zero.
6. An unclear voice command leaves the inventory unchanged and asks for a repeat.
7. Receipt and inventory data stay on the panel. The diff contains no cloud call.
8. Tests cover the screen values and the rejected voice command.
9. Names in the UI match the names stored in the database.
10. The change is small enough to read in one review. Secrets are absent.

## Task 2 — Give Feedback

Sample diff: the receipt reader sends the photo to a cloud service and writes every line into inventory, including blank lines.

Kind comment: "The scan path is easy to follow, and the inventory update sits in one place."

Necessary critical comment: "This is a blocking issue. The mini-spec says unreadable lines are not saved, and receipt data must stay on the panel. Please drop the cloud call and skip lines that have no name or quantity."

## Task 3 — Receive Feedback

Review comment: "Voice updates without confirmation can change the wrong food. Please ask the family to confirm every voice command."

Professional response: "I understand the risk. The acceptance criteria say an understood add or reduce updates the inventory without confirmation, and an unclear command changes nothing. I will keep that behavior and add the test that a command below zero is refused. If we want confirmation, we should change the story first."

## Task 4 — PR Hygiene

A good pull request description for this change includes:

- The story: view and update the food inventory on the panel.
- What changed: local read, receipt lines, and voice quantity updates.
- What did not change: no cloud, no lights, no air conditioner.
- How to test: scan a readable receipt, scan a blank line, give a clear voice command, and give an unclear one.
- The risk: a wrong voice match can change the wrong `ProductName`.
