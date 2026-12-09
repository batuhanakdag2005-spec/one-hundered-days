# Section 2 / Day 3 — High-Level Design and Architecture Sketch

Course day 7. Product: Smart Kitchen Assistant. These are my task answers and study notes.

## Study notes

**Architecture:** Yazılım sisteminin en üst seviye yapısıdır. Yazılım sisteminin parçalarını oluşturur ve bu parçaların sorumluluklarını gösterir. Henüz kod yazılmaz. Sistemin hangi parçalara ayrılacağı düşünülür.

Smart Kitchen Assistant için ana parçalar şöyle olabilir:

- **Kitchen Panel:** Ailenin sistemi kullandığı ekran.
- **Receipt Scanner:** Fişteki ürünleri okur.
- **Inventory:** Evdeki yiyeceklerin listesini ve miktarlarını tutar.
- **Database:** Ürün bilgilerini saklar.

**Context diagram:** Sistemin dış dünya ile ilişkisini gösterir. Sistemi kim kullanıyor, sistem kimle ilişki kuruyor ve veri nereye gidip geliyor sorularını karşılar.

**Component:** Sistemin içinde belirli bir sorumluluğu olan ana parçadır.

- **UI:** Ekranda bilgileri gösterir ve kullanıcıdan giriş alır.
- **API:** Sistem parçaları arasında istek ve veri taşır.
- **Database:** Verileri saklar.
- **Receipt Scanner:** Fişten ürün bilgilerini çıkarır.

Context diagram sistemin dışarıyla ilişkisini gösterir. Component sketch sistemin içindeki ana parçaları gösterir.

**Data sketch:** Sistemin hangi verileri sakladığını ve bu verilerin nasıl bağlandığını gösterir.

**Trade-off:** Bir tasarımda bir yönden avantaj kazanırken başka bir yönden ödün vermektir.

- **Karar:** İlk sürümde yalnızca mevcut mutfak panelini kullanmak.
- **Avantaj:** Ek cihaz satın alma ihtiyacı azalır.
- **Ödün:** Panelin özellikleri veya performansı yetersiz kalabilir.
- **Alternatif:** Yeni bir cihaz kullanmak.

## Task 1 — Context Diagram

```text
Family
   |
   | Shopping receipt
   v
+-------------------------+
|  Smart Kitchen Assistant|
+-------------------------+
   |
   | Updated inventory
   v
Family
```

Family is the user. The shopping receipt is the outside input. The assistant returns the updated inventory to the family. No cloud service is in this picture. Lights and the air conditioner are not connected in the first version.

## Task 2 — Component Sketch

1. **Database:** It stores the updated inventory.
2. **User Interface:** It allows the user to scan a receipt and view the updated inventory.
3. **Receipt Reader:** It extracts product names and quantities from the receipt.

## Task 3 — Data Sketch

1. **Receipt:** ReceiptDate, ReceiptNumber.
2. **ReceiptLine:** ProductName, ReceiptQuantity.
3. **InventoryItem:** ProductName, CurrentQuantity.

A receipt line updates the inventory item's current quantity by adding the receipt quantity.

## Task 4 — Trade-off

We will develop the app specifically for one family and store their receipt and inventory data on the kitchen panel.

We will not use a cloud service because we want to keep the family's data on the panel and protect their privacy.
