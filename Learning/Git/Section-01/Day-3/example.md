# Section 1 / Day 3 — Resolving Merge Conflicts

Scenario 7. Aynı dosyanın aynı satırı iki dalda farklı yazıldı. Git birleştirmeyi durdurdu.

## Section Overview

`conflict-deneme` ve `main` çakıştırıldı. `notes.txt` elle temizlendi. `git add` ve `git commit` ile merge kapatıldı.

## Learning Objectives

- Git'in otomatik birleştiremediği bir durum görmek.
- Conflict işaretlerini okumak.
- Dosyayı temizleyip merge'i bitirmek.

## Topics Covered

- Scenario 7: Resolving Merge Conflicts

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git merge` | Çakışma varsa durur ve dosyayı sana bırakır |
| `git status` | `both modified` satırıyla çakışan dosyayı gösterir |
| `git add` | Çakışmanın çözüldüğünü işaretler |
| `git commit` | Yarım kalan merge'i kapatır |

## Practical Exercises

1. `conflict-deneme` dosyaya `Conflict dali` yazdı.
2. `main` dosyaya `Main satiri` yazdı.
3. Merge conflict çıktı.
4. Dosya `Main satiri ve Conflict dali` olarak kaydedildi.
5. `git status` sonunda `working tree clean` görüldü.

## Step-by-Step Implementation

```bash
git checkout main
git branch conflict-deneme
git switch conflict-deneme
printf 'Conflict dali\n' > notes.txt
git add notes.txt
git commit -m "Conflict dalinda notu degistir"
git checkout main
printf 'Main satiri\n' > notes.txt
git add notes.txt
git commit -m "Main dalinda notu degistir"
git merge conflict-deneme
```

Dosyada şunlar göründü:

```text
<<<<<<< HEAD
Main satiri
=======
Conflict dali
>>>>>>> conflict-deneme
```

Üst blok `main`, alt blok `conflict-deneme`. İşaretler silindi. Sonra:

```bash
printf 'Main satiri ve Conflict dali\n' > notes.txt
git add notes.txt
git commit -m "Notlardaki catismayi coz"
```

## Problems Encountered & Solutions

- `printf` tırnağı kapanmayınca Git Bash `>` isteminde bekledi. `Ctrl+C` ile çıkıldı.
- Ev klasöründe `git merge conflict-deneme` şu hatayı verdi: `not something we can merge`. Komut deneme deposunda tekrarlandı.
- `LF will be replaced by CRLF` bir conflict değildir. Windows satır sonu uyarısıdır.

## What I Learned

İki dal aynı yeri farklı yazarsa Git durur. Dosyayı sen temizlersin. `git add`, sonra `git commit`.

## Key Takeaways

`<<<<<<<`, `=======` ve `>>>>>>>` satırları dosyada kalamaz.
