# Section 3 / Day 1 — Pulling Changes

Scenario 10. Lab deposu: [git-project-directory-practice](https://github.com/batuhanakdag2005-spec/git-project-directory-practice). Uygulama eski pratik klasöründe yapıldı: `~/C:Usersbatuhangit-practice`. Not deposuna dokunulmadı.

## Section Overview

GitHub'daki `main` dalında bilgisayarda olmayan bir **Initial commit** vardı. Push iki kez reddedildi. `git pull` o kaydı indirip yerel `main` dalına birleştirdi. `README.md` çakıştı, tek başlık seçildi ve birleştirme commit'i GitHub'a gönderildi.

## Learning Objectives

- GitHub'daki yeni commit'i açık olan dala indirmek.
- Ayrı başlayan iki geçmişi birleştirmek.
- İki tarafta da eklenmiş bir dosyadaki çakışmayı kapatıp push edebilmek.

## Topics Covered

- Scenario 10: Pulling Changes

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git pull origin main --allow-unrelated-histories --no-rebase --no-edit` | GitHub'daki ayrı geçmişi indirip `main` dalına birleştirir |
| `git add README.md` | Çakışması çözülen dosyayı birleştirmeye dahil eder |
| `git commit --no-edit` | Birleştirme commit'ini varsayılan mesajla kaydeder |
| `git push -u origin main` | Birleşmiş `main` dalını GitHub'a yükler |

## Labs

Lab adresi: https://github.com/batuhanakdag2005-spec/git-project-directory-practice

1. **Lab 1 — Push reddi.** `git push -u origin main` önce `fetch first`, sonra `non-fast-forward` ile durdu. GitHub'da `e335d6b` **Initial commit** vardı.
2. **Lab 2 — Pull.** `git pull origin main --allow-unrelated-histories --no-rebase --no-edit` GitHub'daki kaydı yerel `main` dalına indirdi.
3. **Lab 3 — README çakışması.** Dosya `both added` kaldı. Yerel başlık `# Git Project Directory Practice`, GitHub başlığı `# git-project-directory-practice` idi. İşaretler silindi ve yerel başlık bırakıldı.
4. **Lab 4 — Birleştirme ve push.** `d87841b` oluştu. Push çıktısı `e335d6b..d87841b main -> main` oldu.

## Practical Exercises

Lab 1'den Lab 4'e kadar olan sıra yukarıdadır. Pull, indirme ve birleştirmedir. Push ancak bu birleştirme kaydedildikten sonra kabul edildi.

## Step-by-Step Implementation

```bash
git push -u origin main
git pull origin main --allow-unrelated-histories --no-rebase --no-edit
printf '# Git Project Directory Practice\n' > README.md
git add README.md
git commit --no-edit
git push -u origin main
```

Birleştirme commit'i:

```text
d87841b Merge branch 'main' of https://github.com/batuhanakdag2005-spec/git-project-directory-practice
```

## Problems Encountered & Solutions

İlk lab deposu GitHub'da 404 verdi. Aynı isimle yeniden açıldı. Açılırken oluşan **Initial commit**, yerel 7 commit'ten ayrı bir geçmişti. Pull yarıda kalınca `README.md` unmerged kaldı ve yeni pull `unresolved conflict` dedi. Dosya tek başlığa indirilip `git add` ve `git commit --no-edit` ile birleştirme kapatıldı.

## What I Learned

Pull, GitHub'daki commit'i açık olan klasöre indirip o dala birleştirir. GitHub'da sende olmayan bir commit varken push, o kaydın üzerine yazmaz.

## Key Takeaways

1. Bu lab `Learning/Git` not deposunda yapılmadı.
2. `d87841b` hem bilgisayardaki `main` dalının hem GitHub'daki `main` dalının ucu oldu.
3. `--allow-unrelated-histories` yalnızca ayrı kurulmuş iki geçmiş içindi.
