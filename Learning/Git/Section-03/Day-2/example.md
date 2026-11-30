# Section 3 / Day 2 — Cloning a Repository

Scenario 11. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Yeni klasör yalnızca bilgisayarda oluştu: `~/git-practice-clone`.

## Section Overview

GitHub'daki mevcut depo `git clone` ile ev klasörüne ikinci bir kopya olarak indirildi. Commit geçmişi ve `origin` bağlantısı bu klasöre geldi. GitHub'da yeni bir depo veya `git-practice-clone` adında bir klasör oluşmadı.

## Learning Objectives

- Var olan bir GitHub deposunun tam kopyasını bilgisayara indirmek.
- Kopyada geçmişin ve `origin` adresinin hazır geldiğini görmek.

## Topics Covered

- Scenario 11: Cloning a Repository

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git clone <url> git-practice-clone` | Depoyu yeni bir yerel klasöre, geçmişiyle birlikte indirir |
| `git remote -v` | Clone'un yazdığı `origin` adresini gösterir |
| `git log --oneline --all` | İnen commit geçmişini listeler |

## Labs

Lab adresi: https://github.com/batuhanakdag2005-spec/git-project-directory-practice

1. **Lab 1 — Clone.** Ev klasöründe şu komut çalıştı ve `git-practice-clone` açıldı. 24 obje indirildi.
2. **Lab 2 — Geçmiş kontrolü.** Yeni klasörde `HEAD`, `origin/main` ve `origin/HEAD` aynı commit'teydi: `d87841b`.
3. **Lab 3 — Yer kontrolü.** `git-practice-clone` yalnızca bilgisayarda. GitHub'daki tek depo aynı adreste kaldı. Eski pratik klasörü de duruyor.

## Practical Exercises

Lab 1 kopyayı indirdi. Lab 2, Scenario 10'da oluşan birleştirme commit'inin bu yeni klasöre de geldiğini gösterdi. Lab 3, clone'un GitHub'da ikinci bir depo açmadığını ayırdı.

## Step-by-Step Implementation

```bash
cd ~
git clone https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git git-practice-clone
cd ~/git-practice-clone
git remote -v
git log --oneline --all
```

Logun ilk satırı:

```text
d87841b (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/batuhanakdag2005-spec/git-project-directory-practice
```

## Problems Encountered & Solutions

GitHub sayfasında `git-practice-clone` diye bir klasör aranınca bir şey çıkmıyor. Bu bir hata değil. O isim indirilen yerel klasörün adı. Commit'ler şu adreste duruyor: https://github.com/batuhanakdag2005-spec/git-project-directory-practice/commits/main

## What I Learned

Clone, GitHub'daki depoyu yeni bir klasöre bütün geçmişiyle indirir. Push bilgisayardan GitHub'a, pull GitHub'dan açık klasöre, clone ise depoyu sıfırdan yeni bir klasöre alır.

## Key Takeaways

1. Bilgisayarda iki pratik klasör var: eski klasör ve `git-practice-clone`.
2. GitHub'da bir lab deposu var.
3. Üç yerde de aynı commit geçmişi görüldü.
