# Section 4 / Day 3 — Stashing Changes

Scenario 15. Lab klasörü: `~/git-practice-clone`. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Bu değişiklik commit edilmedi ve GitHub’a gitmedi.

## Section Overview

`cherry.txt` dosyasına yarım bir satır eklendi. `git stash` bu satırı commit etmeden kenara aldı. Başka bir dala geçildikten sonra `main` dalına dönülüp `git stash pop` ile satır geri geldi.

## Learning Objectives

- Commit edilmemiş bir değişikliği geçici rafa kaldırmak.
- Raf dururken başka bir dala geçmek.
- Aynı değişikliği eski dala geri almak.

## Topics Covered

- Scenario 15: Stashing Changes

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git stash` | Commit edilmemiş değişikliği kenara alır ve klasörü son commit’e döndürür |
| `git stash pop` | Kenara alınan değişikliği açık olan dala geri koyar ve raftan siler |

## Labs

Lab klasörü `~/git-practice-clone`, dal `main`, son commit `40c6b83`.

1. **Lab 1 — Yarım değişiklik.** `cherry.txt` dosyasına `Yarim kalan is` satırı eklendi. `git status -sb` çıktısı `M cherry.txt` oldu.
2. **Lab 2 — Stash.** `git stash` şu satırı verdi: `Saved working directory and index state WIP on main: 40c6b83 Tek bir duzeltme`. Ardından status temizdi.
3. **Lab 3 — Dal değişimi.** `git switch tek-duzeltme` sonrası status `## tek-duzeltme` oldu. Yarım satır bu dalda görünmedi.
4. **Lab 4 — Pop.** `main` dalına dönülüp `git stash pop` çalıştı. `cherry.txt` yine `modified` oldu. Raftan silme satırı: `Dropped refs/stash@{0}`.

## Practical Exercises

Lab 1 işi yarım bıraktı. Lab 2 onu commit etmeden kaldırdı. Lab 3 başka dala geçişi gösterdi. Lab 4 aynı değişikliği `main` dalına geri getirdi.

## Step-by-Step Implementation

```bash
cd ~/git-practice-clone
printf 'Yarim kalan is\n' >> cherry.txt
git stash
git switch tek-duzeltme
git switch main
git stash pop
git status -sb
```

Pop sonrası durum:

```text
## main...origin/main [ahead 4]
 M cherry.txt
```

## Problems Encountered & Solutions

Bu labda komut hatası oluşmadı. `M cherry.txt` satırı, değişikliğin durduğunu ve commit edilmediğini gösterdi.

## What I Learned

`git stash` yarım işi commit geçmişine yazmaz. `git stash pop` onu açık olan dalın çalışma klasörüne geri koyar ve raf kaydını siler.

## Key Takeaways

1. Yarım satır `Yarim kalan is` hâlâ commit edilmedi.
2. Stash kaydı `12236d9` pop ile düşürüldü.
3. Bu satır GitHub’a gönderilmedi.
