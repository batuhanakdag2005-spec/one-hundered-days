# Section 2 / Day 4 — Practice Project and Review

Course day 8. Product: Smart Kitchen Assistant. This is the one-page spec.

## Çalışma sırası

1. Önce problemi tanımla. Hangi soruna çözüm üretileceğini listele.
2. Kullanıcıları belirle.
3. `As a family member, I want to …, so that …` kalıbında user story yaz.
4. Her story için kabul şartı yaz.
5. Kısıtları, tasarım eklerini ve gözden geçirmeyi ekle.

## 1. Problem

The family often buys more food than needed, forgets which food items are already at home, and has difficulty keeping inventory quantities up to date.

## 2. Users

Family members.

## 3. User Stories

1. As a family member, I want to scan a shopping receipt on the kitchen panel, so that new food items can be added to the inventory without typing each item.
2. As a family member, I want to view the current food inventory, so that I can check what we have at home.
3. As a family member, I want to add a food item manually, so that I can update the inventory when receipt scanning is unavailable.
4. As a family member, I want to add food items to the inventory using voice commands, so that I can update the inventory without typing.
5. As a family member, I want to reduce an item's quantity using voice commands, so that the inventory stays up to date when we use food.

## 4. Acceptance Criteria

- When a family member scans a shopping receipt, the system extracts the product names and quantities and adds them to the inventory.
- If a receipt line has no readable product name or quantity, that line is not added. The panel lists it so the family can add it manually.
- The inventory displays the food items currently stored in the system, including each product's name and quantity.
- When a family member manually adds a food item, the system saves the product name and quantity in the inventory.
- When a family member gives a voice command to add a food item, the system identifies the product and quantity and updates the inventory without asking for confirmation.
- When a family member gives a voice command to reduce an item's quantity, the system identifies the product and quantity and updates the inventory.
- A voice command that would reduce the quantity below zero does not change the inventory.
- If the system cannot understand a voice command, it asks the user to repeat it and does not change the inventory.

## 5. Constraints

- The first version is designed for one family.
- The first version runs on the existing kitchen panel.
- Receipt and inventory data are stored on the panel and are not sent to a cloud service.
- The first version includes receipt scanning, inventory viewing, manual item entry, and voice commands to add or reduce inventory quantities.
- The first version does not include cloud services or integration with other smart home devices.

## 6. Design Attachments

**Context diagram:** The family provides a shopping receipt or a voice command to the Smart Kitchen Assistant. The system returns the updated inventory to the family. Voice is an input from the family, not a separate external system.

**Component sketch:**

- **User Interface:** allows the user to scan a receipt, speak a command, and view the updated inventory.
- **Receipt Reader:** extracts product names and quantities from the receipt.
- **Voice Interpreter:** turns a spoken command into a product name and a quantity to add or subtract.
- **Database:** stores the updated inventory.

**Data sketch:**

- **Receipt:** ReceiptDate, ReceiptNumber
- **ReceiptLine:** ProductName, ReceiptQuantity
- **InventoryItem:** ProductName, CurrentQuantity

A receipt line, a manual entry, or a voice command to add matches an InventoryItem by ProductName and adds the quantity to CurrentQuantity. A voice command to reduce subtracts from CurrentQuantity for the same ProductName.

## 7. Review Pass

Unclear before revision:

- A receipt line that cannot be read had no result.
- A voice command that would make the quantity negative had no result.
- Voice was in the stories, but no component was responsible for it.
- The data relationship only described adding a receipt quantity.

Revision: unreadable lines stay out of the inventory and wait for manual entry. A reduction below zero is refused. Voice Interpreter is a component. Add and reduce both name the InventoryItem they change.

## 8. Ready-to-Build Check

A developer can identify the intended users, the problem, the first-version features, the acceptance criteria, the constraints, and the main system components and data. The specification is ready for implementation planning.
