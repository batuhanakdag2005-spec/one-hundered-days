# Section 2 / Day 2 — Pushing Changes

Scenario 9. `main` ve `feature-not` GitHub'daki `origin` adresine yüklendi.

## Section Overview

İlk `git push` reddedildi. GitHub'daki kayıt alındıktan sonra `main` gitti. Ardından `feature-not` GitHub'da yeni dal olarak açıldı.

## Learning Objectives

- Yerel commit'leri uzak depoya yüklemek.
- Bilgisayarda duran bir dalı GitHub'da da görünür yapmak.

## Topics Covered

- Scenario 9: Pushing Changes

Push reddedilince bir kez `git pull` kullanıldı. Pull ayrı bir senaryo olarak işlenmedi.

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git push -u origin main` | `main` commit'lerini GitHub'a yükler ve eşleşmeyi hatırlar |
| `git push -u origin feature-not` | Yerel dalı GitHub'da yeni dal olarak açar |
| `git pull origin main --allow-unrelated-histories` | Ayrı kurulmuş iki geçmişi birleştirip yerel depoya alır |

## Practical Exercises

1. `git push -u origin main` ilk denemede reddedildi.
2. Pull sonrası aynı push `main -> main` oldu.
3. `git push -u origin feature-not` yeni dal açtı.

## Step-by-Step Implementation

```bash
git push -u origin main
git pull origin main --allow-unrelated-histories --no-edit
git push -u origin main
git push -u origin feature-not
```

Başarılı satırlar:

```text
9b8b921..02540a0  main -> main
branch 'main' set up to track 'origin/main'.
* [new branch]      feature-not -> feature-not
branch 'feature-not' set up to track 'origin/feature-not'.
```

GitHub'ın verdiği pull request linki açılmadı.

## Problems Encountered & Solutions

`git push -u origin main` şu hatayla döndü: `rejected`, `fetch first`. Uzak `main` dalında yerel kopyada olmayan iş vardı. Depo bilgisayarda ve GitHub'da ayrı kurulduğu için pull komutuna `--allow-unrelated-histories` eklendi.

## What I Learned

`-u`, dalın `origin` üzerindeki karşılığını hatırlar. `[new branch]`, o dalın GitHub'da o an oluştuğunu gösterir.

## Key Takeaways

1. Push, yerel commit'in kopyasını GitHub'a koyar. Yerel dosyalar durur.
2. Uzakta sende olmayan bir commit varsa Git üzerine yazmaz. Önce o kayıt alınır.
