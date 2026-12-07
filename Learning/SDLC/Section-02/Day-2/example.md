# Section 2 / Day 2 — User Stories and Acceptance Criteria

Course day 6. Product: Smart Kitchen Assistant. These are my task answers.

## Task 1 — User Stories

1. As a family member, I want to scan a shopping receipt on the kitchen panel, so that new food items can be added to the inventory without typing each item.
2. As a family member, I want to view the current food inventory, so that I can check what we have at home.
3. As a family member, I want to correct the quantity of a food item, so that the inventory stays accurate when we use or remove food.
4. As a family member, I want to add a food item manually, so that I can update the inventory when receipt scanning is unavailable.
5. As a family member, I want to see the product name and quantity from a scanned receipt before saving, so that I can check the information and correct mistakes.

## Task 2 — Acceptance Criteria

**Story 1**

- **Given:** The family member has a shopping receipt.
- **When:** The family member scans the receipt using the kitchen panel.
- **Then:** The system displays the food items detected on the receipt.

**Story 2**

- **Given:** Food items have been added to the inventory.
- **When:** The family member opens the inventory on the kitchen panel.
- **Then:** The system displays the current food items.

Each story has one criterion. The criteria show that a result appears on the panel. They do not yet test that scanned items are saved, or that each inventory line shows a name and a quantity.

## Task 3 — Split an Epic

**Epic:** As a family member, I want a Smart Kitchen Assistant that helps me manage kitchen tasks and home devices, so that I can make daily life easier.

1. **Recipe suggestions:** As a family member, I want to receive recipe suggestions based on my food preferences, so that I can decide what to cook more easily.
2. **Light control:** As a family member, I want to control the kitchen lights using voice commands, so that I can adjust the lighting without using a switch.
3. **AC control:** As a family member, I want to control the kitchen air conditioner using the kitchen panel, so that I can adjust the temperature conveniently.

## Task 4 — Priority

1. **Inventory.** Stock information is the base for recipe suggestions.
2. **Recipe suggestions.** This gives the family direct value and depends on the inventory.
3. **Light control.** The risk of a wrong command should be tested early.
4. **AC control.** It is expected to be used less than light control, so it has lower priority.
