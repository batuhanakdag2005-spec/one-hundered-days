# Section 4 / Day 1 — Interactive Rebase

Scenario 13. Lab klasörü: `~/git-practice-clone`. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Bu lab sırasında commit’ler GitHub’daki `main` dalına push edilmedi.

## Section Overview

İki dağınık commit `squash` ile tek kayıtta toplandı. Ardından o kaydın adı `reword` ile değiştirildi. Dosya içeriği durdu, mesaj değişince commit numarası da değişti.

## Learning Objectives

- Son birkaç commit için interactive rebase açmak.
- İki commit’i tek commit’te birleştirmek.
- Bir commit’in yalnızca mesajını değiştirmek.

## Topics Covered

- Scenario 13: Interactive Rebase

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git rebase -i HEAD~2` | Son iki commit için düzenleme listesini açar |
| `squash` | Listede ikinci commit’i bir öncekiyle birleştirir |
| `git rebase -i HEAD~1` | Yalnızca son commit’i açar |
| `reword` | Commit’in dosyasını bırakır, mesajını değiştirmeye açar |

## Labs

Lab klasörü `~/git-practice-clone`.

1. **Lab 1 — İki commit.** `rebase1.txt` commit’i `bbff806` `add first rebase practice` olarak kaldı. Squash’te kullanılan çift `262d3ab` `add first rebase practice` ve `0cea5bf` `Add second rebase practice` oldu.
2. **Lab 2 — Squash.** `GIT_SEQUENCE_EDITOR=notepad GIT_EDITOR=notepad git rebase -i HEAD~2` açıldı. İlk satır `pick`, ikinci satır `squash` yapıldı. Birleşik mesaj `Combine rebase practice commits` oldu. Sonuç `28ff16c`.
3. **Lab 3 — Reword.** `git rebase -i HEAD~1` ile yalnızca `28ff16c` açıldı. `pick` kelimesi `reword` yapıldı. Yeni mesaj `Rename combined rebase practice` oldu. Sonuç `6ec1398`. `bbff806` ve `fc9ff92` aynı kaldı.

## Practical Exercises

Lab 1 düzenlenecek kayıtları hazırladı. Lab 2 iki commit’i birleştirdi. Lab 3 birleşen kaydın yalnızca adını değiştirdi. `HEAD~2` komutu Lab 3’te yeniden çalıştırılmadı.

## Step-by-Step Implementation

```bash
cd ~/git-practice-clone
GIT_SEQUENCE_EDITOR=notepad GIT_EDITOR=notepad git rebase -i HEAD~2
GIT_SEQUENCE_EDITOR=notepad GIT_EDITOR=notepad git rebase -i HEAD~1
git log --oneline -3
```

Reword sonrası log:

```text
6ec1398 (HEAD -> main) Rename combined rebase practice
bbff806 add first rebase practice
fc9ff92 Revert denemesini tek kayitta topla
```

## Problems Encountered & Solutions

İlk Notepad denemesinde ortam değişkenlerinin alt çizgisi silinince Git `SEQUENCE` kelimesini komut sandı. Doğru yazım `GIT_SEQUENCE_EDITOR` ve `GIT_EDITOR` şeklindedir. Reword penceresinde eski mesaj duruyordu. İlk satır `Rename combined rebase practice` yapıldı. `#` ile başlayan satırlar mesaja girmedi.

## What I Learned

`pick` commit’i olduğu gibi alır. `squash` onu bir önceki commit ile birleştirir. `reword` dosyayı korur ve mesajı değiştirir. Mesaj değişince commit numarası da değişir.

## Key Takeaways

1. Lab bitince en üstteki kayıt `6ec1398` oldu.
2. `262d3ab`, `0cea5bf` ve `28ff16c` ayrı satır olarak logda kalmadı.
3. Bu üç lab commit’i o anda GitHub’daki `main` dalına gönderilmedi.
