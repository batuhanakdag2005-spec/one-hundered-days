# Section 2

İkinci gün. Yerel depoyu GitHub'a bağlama ve commit'leri oraya gönderme.

Aynı deneme klasörü kullanıldı: `~/C:Usersbatuhangit-practice`.

Uzak depo, bir gün önce açılmıştı:

`https://github.com/batuhanakdag2005-spec/git-project-directory-practice`

## Section Overview

Yerel `main` dalı `origin` adıyla bu GitHub deposuna bağlandı. Bağlantı `git remote -v` ile kontrol edildi. `main` ve `feature-not` dalları GitHub'a push edildi.

## Learning Objectives

- Yerel depo ile GitHub deposu arasındaki bağı kaydetmek.
- Yerel commit'leri uzak depoya yüklemek.
- Bilgisayarda duran bir dalı GitHub'da da görünür yapmak.

## Topics Covered

- Scenario 8: Connecting to a Remote
- Scenario 9: Pushing Changes

Push geri çevrilince, GitHub'daki kaydı almak için bir kez `git pull` kullanıldı. Pull ayrı bir senaryo olarak işlenmedi.

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git remote add origin <adres>` | Uzak depoya `origin` adını verip bağlantıyı kaydeder |
| `git remote -v` | Kayıtlı fetch ve push adreslerini gösterir |
| `git push -u origin main` | `main` commit'lerini GitHub'a yükler ve eşleşmeyi hatırlar |
| `git push -u origin feature-not` | Yerel dalı GitHub'da yeni dal olarak açar |
| `git pull origin main --allow-unrelated-histories` | Ayrı kurulmuş iki geçmişi birleştirip yerel depoya alır |

## Practical Exercises

1. Yeni bir GitHub deposu açılmadı. Var olan `git-project-directory-practice` kullanıldı.
2. `git remote add origin` ile bağlantı kaydedildi. Bu adım kod göndermez.
3. `git remote -v` fetch ve push için aynı adresi gösterdi.
4. `git push -u origin main` ilk denemede reddedildi. Pull sonrası tekrarlandı ve `main -> main` oldu.
5. `git push -u origin feature-not` GitHub'da yeni dal açtı.

## Step-by-Step Implementation

Bağlantı:

```bash
git remote add origin https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git
git remote -v
```

Görülen çıktı:

```text
origin  https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git (fetch)
origin  https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git (push)
```

`fetch` oradan alma adresidir. `push` oraya gönderme adresidir.

İlk push:

```bash
git push -u origin main
```

GitHub'da yerel depoda olmayan bir commit vardı. Push reddedildi. O kayıt alındı, sonra push tekrarlandı:

```bash
git pull origin main --allow-unrelated-histories --no-edit
git push -u origin main
```

Başarılı satırlar:

```text
9b8b921..02540a0  main -> main
branch 'main' set up to track 'origin/main'.
```

İkinci dal:

```bash
git push -u origin feature-not
```

```text
* [new branch]      feature-not -> feature-not
branch 'feature-not' set up to track 'origin/feature-not'.
```

GitHub'ın verdiği pull request linki bu derste açılmadı.

## Problems Encountered & Solutions

- `git push -u origin main` şu hatayla döndü: `rejected`, `fetch first`. Uzak `main` dalında yerel kopyada olmayan iş vardı. `git pull origin main --allow-unrelated-histories --no-edit` ile alındı. `--allow-unrelated-histories` gerekti, çünkü depo bilgisayarda ve GitHub'da ayrı ayrı kurulmuştu.
- Pull request sayfası açılmadı. Bu bölümün görevi dalı göndermekti.

## What I Learned

`git remote add` yalnızca adresi kaydeder. Kod GitHub'a `git push` ile gider.

`-u`, dalın `origin` üzerindeki karşılığını hatırlar. Sonraki sefer bu daldayken `git push` yeter.

`[new branch]`, o dalın GitHub'da o an oluştuğunu gösterir.

## Key Takeaways

1. `origin` uzak deponun adıdır.
2. Push, yerel commit'in kopyasını GitHub'a koyar. Yerel dosyalar durur.
3. Uzakta sende olmayan bir commit varsa Git üzerine yazmaz. Önce o kayıt alınır.
