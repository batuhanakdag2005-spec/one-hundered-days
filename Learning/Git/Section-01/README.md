# Section 1

Birinci gün. Yerel depoda dal açma, birleştirme ve çakışma çözme.

Deneme klasörü: `~/C:Usersbatuhangit-practice`. Akademi deposuna dokunulmadı.

## Section Overview

Boş bir depo kuruldu. `feature-not` dalında ayrı bir commit alındı, bu commit `main` dalına fast-forward ile alındı. Ardından aynı dosyanın aynı satırı iki dalda farklı yazıldı ve oluşan merge conflict elle kapatıldı.

## Learning Objectives

- Branch açıp o hatta geçmek.
- Bir daldaki commit'i bulunduğun dala almak.
- Git durduğunda conflict işaretlerini silip merge'i bitirmek.

## Topics Covered

- Scenario 5: Branching
- Scenario 6: Merging
- Scenario 7: Resolving Merge Conflicts

Başlamak için bir kez `git init`, `git add` ve `git commit` de kullanıldı. Ayrı bir senaryo dersi olarak işlenmedi.

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git init` | Bulunulan klasörde yerel depo açar |
| `git add` | Değişikliği staging area'ya alır |
| `git commit` | Staging area'dakini geçmişe yazar |
| `git branch` | Dal listeler veya yeni dal oluşturur |
| `git switch` | Başka bir dala geçer |
| `git checkout` | Dal değiştirir. Bu bölümde `main` dalına dönmek için kullanıldı |
| `git merge` | Bulunulan dala, yazdığın dalın geçmişini alır |
| `git log --graph --oneline --all` | Dalların ayrıldığı çizgiyi gösterir |
| `git status` | Yarım kalmış merge'i ve çakışan dosyayı gösterir |

## Practical Exercises

1. `notes.txt` oluşturuldu. İçine `Ilk not` yazılıp commit edildi.
2. `feature-not` dalı açıldı, o dala geçildi, dosyaya `Feature notu` eklenip commit edildi.
3. `main` üzerinde `git merge feature-not` çalıştırıldı. Git `Fast-forward` yaptı. Ayrı bir merge commit oluşmadı.
4. `conflict-deneme` ve `main` aynı satırı farklı yazdı. Merge conflict çıktı. Dosya `Main satiri ve Conflict dali` olarak temizlendi ve merge commit ile kapatıldı.

## Step-by-Step Implementation

İlk kayıt, dal açılabilsin diye:

```bash
git init
echo "Ilk not" > notes.txt
git add notes.txt
git commit -m "Ilk notu kaydet"
```

Dal:

```bash
git branch feature-not
git switch feature-not
echo "Feature notu" >> notes.txt
git add notes.txt
git commit -m "Feature notunu ekle"
git log --graph --oneline --all
```

Birleştirme. Komut `main` üzerindeyken çalıştırıldı. `feature-not`, `main` dalına alındı. Tersi yapılmadı.

```bash
git checkout main
git merge feature-not
```

Çakışma:

```bash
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

Üst blok `main`, alt blok `conflict-deneme`. İşaretler silindi. Yerine tek satır yazıldı. Sonra:

```bash
git add notes.txt
git commit -m "Notlardaki catismayi coz"
```

`git status` sonucu: `On branch main`, `nothing to commit, working tree clean`.

## Problems Encountered & Solutions

- `git branch feature-not` şu hatayı verdi: `fatal: not a valid object name: 'main'`. Depoda henüz commit yoktu. İstem `(main)` gösterse de `git branch` boştu. Önce ilk commit alındı, dal ondan sonra açıldı.
- `printf` satırında tırnak kapanmadığı için Git Bash `>` isteminde bekledi. `Ctrl+C` ile çıkıldı. Komut `printf 'Conflict dali\n'` olarak yeniden yazıldı.
- `git merge conflict-deneme` ev klasöründe çalışınca `not something we can merge` dedi. Komut deneme deposunun içinde tekrarlandı.
- `LF will be replaced by CRLF` bir conflict değildir. Windows satır sonu uyarısıdır.

## What I Learned

Branch, bağımsız bir hattır. `git branch` dalı oluşturur, o hatta geçirmez. Geçiş `git switch` ile olur.

`git merge`, bulunulan dala diğer dalın işini alır. `main` üzerinde `git merge feature-not` yazılır.

İki dal aynı yeri farklı yazarsa Git durur. Dosyayı sen temizlersin. `git add`, sonra `git commit`.

## Key Takeaways

1. Commit yoksa dal da yoktur.
2. Merge, bulunduğun dalın üstüne yapılır.
3. `<<<<<<<`, `=======`, `>>>>>>>` satırları dosyada kalamaz.
