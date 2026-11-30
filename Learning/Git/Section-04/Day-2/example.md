# Section 4 / Day 2 — Cherry-Picking

Scenario 14. Lab klasörü: `~/git-practice-clone`. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice).

## Section Overview

`tek-duzeltme` dalında tek bir commit oluşturuldu. `main` dalına geçilip yalnızca o commit kopyalandı. Dalın tamamı birleştirilmedi.

## Learning Objectives

- Başka bir daldaki tek commit’i seçmek.
- O commit’i açık olan dala `git cherry-pick` ile uygulamak.

## Topics Covered

- Scenario 14: Cherry-Picking

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git switch -c tek-duzeltme` | Yeni dalı açar ve o dala geçer |
| `git cherry-pick 6530528` | Seçilen tek commit’i açık olan dala kopyalar |

## Labs

Lab klasörü `~/git-practice-clone`.

1. **Lab 1 — Kaynak commit.** `tek-duzeltme` dalında `cherry.txt` dosyası oluşturuldu. Commit `6530528` `Tek bir duzeltme`. Bu kayıt o anda yalnızca o daldaydı. `main` hâlâ `6ec1398` üzerindeydi.
2. **Lab 2 — Cherry-pick.** `git switch main` sonrası `git cherry-pick 6530528` çalıştı. `main` dalında yeni kayıt oluştu: `40c6b83` `Tek bir duzeltme`. `cherry.txt` bu dala eklendi.

## Practical Exercises

Lab 1 kopyalanacak tek kaydı üretti. Lab 2 o kaydı `main` dalına yeni bir numara ile uyguladı. `tek-duzeltme` dalındaki `6530528` yerinde kaldı.

## Step-by-Step Implementation

```bash
cd ~/git-practice-clone
git switch -c tek-duzeltme
printf 'Tek commit kopyasi\n' > cherry.txt
git add cherry.txt
git commit -m "Tek bir duzeltme"
git switch main
git cherry-pick 6530528
git log --oneline -3
```

Sonuç:

```text
40c6b83 (HEAD -> main) Tek bir duzeltme
6ec1398 Rename combined rebase practice
bbff806 add first rebase practice
```

## Problems Encountered & Solutions

İlk deneme `git cherry pick 6530528` oldu. Arada kısa çizgi olmadığı için Git `pick` kelimesini commit numarası sandı ve `unknown commit pick` dedi. Doğru komut `git cherry-pick 6530528`.

## What I Learned

Cherry-pick, bir dalın tamamını almaz. Seçilen commit’i açık olan dalda yeni bir commit olarak uygular. İçerik aynı kalır, numara değişir.

## Key Takeaways

1. Kaynak commit `6530528`, kopya commit `40c6b83`.
2. İkisinin mesajı da `Tek bir duzeltme`.
3. Bu adımda GitHub’a push yapılmadı.
