# Section 1 / Day 4 — Practice

Day 4. Product: Smart Kitchen Assistant. Chosen model: Agile. These are my task answers.

## Task 1 — Case Study

The product is a smart kitchen assistant for one family. It uses a kitchen panel to track food inventory by scanning shopping receipts, recommend recipes from the ingredients at home, and control the kitchen lights and air conditioner.

1. The family says the assistant does not recognize one member's voice. In the next two-week cycle, we improve only voice recognition. The inventory screen, recipes, lights, and AC do not change in that cycle.
2. The family finds the inventory screen confusing. In the next two-week cycle, we simplify only the inventory screen. Voice recognition, recipes, lights, and AC do not change in that cycle.
3. The family says the receipt scanner often misses food items. In the next two-week cycle, we improve only receipt scanning. The other features do not change in that cycle.
4. The family says the recipe suggestions do not match their food preferences. In the next two-week cycle, we improve only the recipe recommendations. The inventory, voice assistant, lights, and AC do not change in that cycle.
5. The family finds the voice commands for the lights difficult to use. In the next two-week cycle, we improve only the light-control commands. The inventory, recipes, voice recognition, and AC do not change in that cycle.

## Task 2 — Phase Checklist

| Phase | Artifact |
| --- | --- |
| Requirements | Requirements document. The family's shopping habits, food preferences, voice assistant, and inventory-update needs are recorded. |
| Design | System design document. The plan shows how a scanned receipt updates the inventory and how voice commands control the lights and air conditioner. |
| Implementation | Working Smart Kitchen Assistant prototype with receipt scanning, inventory, recipes, voice assistant, and light and AC control. |
| Testing | Test report. It records whether the features work, which errors were found, and what must be fixed. |
| Release | Released product. The tested assistant is available for the family to use. |
| Maintenance | Bug fixes and system updates after the family starts using it. |

## Task 3 — Risk Flag

**Data security.** The system processes private family data: voice recordings, shopping information, and household habits. This risk is handled in Design by planning what data is collected, how it is stored, and who can access it. Those rules are then implemented in the code.

**Device integration.** Problems with the lights or air conditioner can cause errors or affect the devices. This risk is handled in Design and Implementation by checking device compatibility and testing the integration in a controlled environment before connecting it to the family's home systems.

## Task 4 — Teach-back

First, we choose an SDLC model. We choose Agile because we are developing the product for one family, and we can understand and meet their needs better by collecting feedback. First, we collect the family's requirements. Then, we design the system based on their needs and consider possible risks. Next, we move to Implementation and write the code. We develop the product in small steps, show the results to the family, and make improvements based on their feedback. After Testing, we release the product to the family. During Maintenance, we fix problems and update the system when needed. This way, we follow the SDLC process and improve the Smart Kitchen Assistant based on the family's needs.

## Dictionary

| English | Türkçesi | Açıklama |
| --- | --- | --- |
| Case Study | Vaka çalışması | Karar verme pratiği yapmak için kullanılan örnek olay. |
| Artifact | Çıktı / ürün | Geliştirme sırasında hazırlanan doküman, diyagram veya ürün parçası. |
| Mitigation | Risk azaltma | Bir riskin etkisini veya gerçekleşme olasılığını azaltan eylem. |
| impact | etki | Bir riskin veya olayın sonucu üzerindeki etkisi. |
| likelihood | olasılık | Bir olayın gerçekleşme ihtimali. |
| produced during development | geliştirme sırasında üretilen | Geliştirme sürecinde ortaya çıkarılan. |
