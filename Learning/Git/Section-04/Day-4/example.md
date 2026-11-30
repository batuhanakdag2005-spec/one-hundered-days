# Section 4 / Day 4 — Tagging Releases

Scenario 16. Lab klasörü: `~/git-practice-clone`. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Etiket sayfası: https://github.com/batuhanakdag2005-spec/git-project-directory-practice/tags

## Section Overview

Son commit `40c6b83` önce `v1.0` adı ile işaretlendi ve bu etiket GitHub’a gönderildi. Aynı commit’e not taşıyan `v1.1` etiketi eklendi ve o da gönderildi. GitHub’daki `main` dalının ucu `d87841b` olarak kaldı, çünkü `git push origin main` çalıştırılmadı.

## Learning Objectives

- Bir commit’e kalıcı sürüm adı vermek.
- Etiketi GitHub’da görünür yapmak.
- Not taşıyan annotated tag ile yalnızca isim olan etiketi ayırmak.

## Topics Covered

- Scenario 16: Tagging Releases

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git tag v1.0` | Açık commit’e isim etiketi koyar |
| `git push origin v1.0` | Yalnızca bu etiketi ve onun gösterdiği eksik commit’leri gönderir |
| `git tag -a v1.1 -m "Ilk surum notu"` | Etikete mesaj ekler |
| `git show v1.1 --no-patch` | Etiketin notunu ve bağlı olduğu commit’i gösterir |

## Labs

Lab klasörü `~/git-practice-clone`. İki etiket de `40c6b83` `Tek bir duzeltme` commit’ine bağlı.

1. **Lab 1 — İsim etiketi.** `git tag v1.0` sonrası log satırı `40c6b83 (HEAD -> main, tag: v1.0)` oldu. Kaydedilmemiş `Yarim kalan is` satırı etikete girmedi.
2. **Lab 2 — Etiketi gönderme.** `git push origin v1.0` çıktısı `* [new tag] v1.0 -> v1.0` oldu. Etiket şu sayfada göründü: https://github.com/batuhanakdag2005-spec/git-project-directory-practice/tags
3. **Lab 3 — Notlu etiket.** `git tag -a v1.1 -m "Ilk surum notu"` sonrası `git show v1.1 --no-patch` içinde `Tagger: Batuhan Akdağ` ve `ılk surum notu` göründü. `git push origin v1.1` çıktısı `* [new tag] v1.1 -> v1.1` oldu.

## Practical Exercises

Lab 1 commit’e sabit bir isim verdi. Lab 2 o ismi GitHub etiket sayfasına koydu. Lab 3 aynı commit’e mesajlı ikinci bir etiket ekledi. Depo ana sayfasındaki dosya listesi etiketleri göstermez.

## Step-by-Step Implementation

```bash
cd ~/git-practice-clone
git tag v1.0
git push origin v1.0
git tag -a v1.1 -m "Ilk surum notu"
git show v1.1 --no-patch
git push origin v1.1
```

## Problems Encountered & Solutions

Etiket push edildikten sonra depo ana sayfasında bir etiket satırı görünmedi. Etiketler dosya listesinde durmaz. Görünen yer tags sayfasıdır. `v1.1` push edilmeden önce o sayfada yoktu.

## What I Learned

Tag, dal gibi ilerlemez. Verildiği commit’te kalır. `git tag v1.0` yalnızca isim koyar. `git tag -a` aynı işe bir mesaj ekler. Etiket push’u, `main` dalını GitHub’da ilerletmez.

## Key Takeaways

1. GitHub’da `v1.0` ve `v1.1` duruyor. İkisi de `40c6b83` commit’ini gösteriyor.
2. GitHub’daki `main` dalının ucu `d87841b`. Yerel `main` bundan 4 commit önde.
3. `cherry.txt` içindeki `Yarim kalan is` satırı commit edilmedi.
