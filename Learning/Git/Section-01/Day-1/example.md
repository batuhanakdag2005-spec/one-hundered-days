# Section 1 / Day 1 — Branching

Scenario 5. Deneme klasörü: `~/C:Usersbatuhangit-practice`.

## Section Overview

Boş bir depo açıldı, ilk commit alındı, sonra `feature-not` dalında ayrı bir commit oluşturuldu.

## Learning Objectives

- Branch açmak.
- O hatta geçmek.
- Yeni daldaki commit'in `main` dalından ayrıldığını görmek.

## Topics Covered

- Scenario 5: Branching
- Başlamak için bir kez `git init`, `git add` ve `git commit`

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git init` | Bulunulan klasörde yerel depo açar |
| `git add` | Değişikliği staging area'ya alır |
| `git commit` | Staging area'dakini geçmişe yazar |
| `git branch` | Dal listeler veya yeni dal oluşturur. O dala geçirmez |
| `git switch` | Başka bir dala geçer |
| `git log --graph --oneline --all` | Dalların ayrıldığı çizgiyi gösterir |

## Practical Exercises

1. `notes.txt` içine `Ilk not` yazılıp commit edildi.
2. `feature-not` açıldı ve o dala geçildi.
3. Dosyaya `Feature notu` eklenip o dalda commit edildi.

## Step-by-Step Implementation

```bash
git init
echo "Ilk not" > notes.txt
git add notes.txt
git commit -m "Ilk notu kaydet"
git branch feature-not
git switch feature-not
echo "Feature notu" >> notes.txt
git add notes.txt
git commit -m "Feature notunu ekle"
git log --graph --oneline --all
```

## Problems Encountered & Solutions

`git branch feature-not` şu hatayı verdi: `fatal: not a valid object name: 'main'`. Depoda henüz commit yoktu. İstem `(main)` gösterse de `git branch` boştu. Önce ilk commit alındı.

## What I Learned

Branch, bağımsız bir hattır. `git branch` dalı oluşturur, o hatta geçirmez. Geçiş `git switch` ile olur.

## Key Takeaways

Commit yoksa dal da yoktur.
