# Section 3 / Day 3 — Undoing Changes

Scenario 12. Lab klasörü: `~/git-practice-clone`. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Bu üç lab GitHub'daki eski commit'leri silmedi.

## Section Overview

Önce staged bir dosya listeden çıkarıldı. Sonra push edilmemiş bir deneme commit'i `git reset --hard` ile yerel geçmişten silindi. Ardından yeni bir commit `git revert` ile ters çevrildi. Revert, eski commit'i bırakıp yeni bir commit ekledi.

## Learning Objectives

- Commit edilmemiş bir dosyayı staged listesinden çıkarmak.
- Yalnızca bilgisayarda duran son commit'i geri almak.
- Paylaşılmış geçmişi silmeden bir commit'in tersini yeni kayıt olarak eklemek.

## Topics Covered

- Scenario 12: Undoing Changes

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git reset HEAD undo.txt` | Dosyayı staged listesinden çıkarır, dosyayı klasörde bırakır |
| `git reset --hard HEAD~1` | Push edilmemiş son commit'i yerel daldan siler |
| `git revert HEAD --no-edit` | Son commit'in tersini yeni bir commit olarak ekler |

## Labs

Lab klasörü `~/git-practice-clone`. Bu labların commit'leri GitHub'a push edilmedi.

1. **Lab 1 — Unstage.** `undo.txt` içine `Geri alinacak not` yazıldı ve `git add` ile staged yapıldı. `git reset HEAD undo.txt` sonrası dosya untracked kaldı. `main`, `origin/main` ile aynı yerdeydi.
2. **Lab 2 — Reset.** `undo.txt` commit edildi: `4b3190d` `geri alınılcak deneme`. Bu commit yalnızca bilgisayardaydı. `git reset --hard HEAD~1` dalı `d87841b` noktasına aldı ve `undo.txt` klasörden silindi. `git status` çıktısı `up to date with 'origin/main'` oldu.
3. **Lab 3 — Revert.** `revert.txt` commit edildi: `81fa5bc` `Revert denemesi`. `git revert HEAD --no-edit` yeni commit açtı: `5c2cdf7` `Revert "Revert denemesi"`. Bu commit `revert.txt` dosyasını sildi. `81fa5bc` logda kaldı. `origin/main` yine `d87841b` üzerinde.

## Practical Exercises

Lab 1 dosyayı commit etmeden geri çekti. Lab 2, GitHub'a gitmemiş commit'i yerel geçmişten sildi. Lab 3, commit'i silmek yerine ters bir commit ekledi. Lab 2 ve Lab 3'ten GitHub'a bir push yapılmadı.

## Step-by-Step Implementation

```bash
cd ~/git-practice-clone
printf 'Geri alinacak not\n' > undo.txt
git add undo.txt
git reset HEAD undo.txt

git add undo.txt
git commit -m "geri alınılcak deneme"
git reset --hard HEAD~1

printf 'Revert denemesi\n' > revert.txt
git add revert.txt
git commit -m "Revert denemesi"
git revert HEAD --no-edit
```

Revert sonrası log:

```text
5c2cdf7 (HEAD -> main) Revert "Revert denemesi"
81fa5bc Revert denemesi
d87841b (origin/main, origin/HEAD) Merge branch 'main' ...
```

## Problems Encountered & Solutions

İlk `git log` çıktısında revert commit'i yoktu. Çalışan komut yalnızca `git log` idi. `git revert HEAD --no-edit` ayrıca çalıştırılınca `5c2cdf7` oluştu ve `revert.txt` silindi.

## What I Learned

`git reset --hard` bu uygulamada yalnızca yerel dalı bir commit geri aldı. GitHub değişmedi, çünkü silinen commit push edilmemişti. `git revert` eski kaydı bırakır ve onun etkisini kaldıran yeni bir kayıt ekler.

## Key Takeaways

1. Lab 1'den sonra `undo.txt` untracked kaldı.
2. Lab 2'den sonra yerel `main` tekrar `d87841b` oldu.
3. Lab 3'ten sonra yerelde iki yeni commit var: `81fa5bc` ve `5c2cdf7`. İkisi de bu not yazılırken GitHub'a gönderilmedi.
