# Section 1 / Day 2 — Merging

Scenario 6. Aynı deneme deposu. `feature-not` dalındaki commit `main` dalına alındı.

## Section Overview

`main` üzerinde `git merge feature-not` çalıştırıldı. Git bunu fast-forward yaptı. Ayrı bir merge commit oluşmadı.

## Learning Objectives

- Birleştirmeden önce ana dala dönmek.
- Feature dalındaki işi bulunulan dala almak.
- Sonucu log ve dosya içeriğiyle doğrulamak.

## Topics Covered

- Scenario 6: Merging

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git checkout main` | `main` dalına döner |
| `git merge feature-not` | Bulunulan dala `feature-not` geçmişini alır |
| `cat notes.txt` | Dosyanın içini ekrana basar. Git komutu değildir |

## Practical Exercises

1. `main` dalına dönüldü.
2. `git merge feature-not` çalıştırıldı.
3. `notes.txt` içinde hem `Ilk not` hem `Feature notu` görüldü.

## Step-by-Step Implementation

```bash
git checkout main
git merge feature-not
git log --graph --oneline --all
cat notes.txt
```

`main`, dal ayrıldıktan sonra kendi commit'ini almadığı için Git `Fast-forward` yazdı. `main` işaretçisi `feature-not` commit'ine ilerledi.

## Problems Encountered & Solutions

Merge yönü karıştı. Komut `main` üzerindeyken çalışır. `feature-not`, `main` dalına alınır. `main`, feature dalına yapıştırılmaz.

## What I Learned

`git merge`, bulunulan dala diğer dalın işini alır.

## Key Takeaways

Merge, bulunduğun dalın üstüne yapılır.
