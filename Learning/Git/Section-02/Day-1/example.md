# Section 2 / Day 1 — Connecting to a Remote

Scenario 8. Yerel deneme deposu, daha önce açılmış GitHub deposuna bağlandı.

Uzak adres:

`https://github.com/batuhanakdag2005-spec/git-project-directory-practice`

## Section Overview

`origin` adıyla bağlantı kaydedildi. Bu adım kod göndermez. Kontrol `git remote -v` ile yapıldı.

## Learning Objectives

- Yerel depo ile GitHub deposu arasındaki bağı kaydetmek.
- Fetch ve push adresinin aynı `origin` olduğunu görmek.

## Topics Covered

- Scenario 8: Connecting to a Remote

## Important Git Commands

| Komut | Ne işe yarar |
| --- | --- |
| `git remote add origin <adres>` | Uzak depoya `origin` adını verip bağlantıyı kaydeder |
| `git remote -v` | Kayıtlı fetch ve push adreslerini gösterir |

## Practical Exercises

1. Yeni bir GitHub deposu açılmadı. Var olan depo kullanıldı.
2. `git remote add origin` çalıştırıldı.
3. `git remote -v` iki satır döndü.

## Step-by-Step Implementation

```bash
git remote add origin https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git
git remote -v
```

```text
origin  https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git (fetch)
origin  https://github.com/batuhanakdag2005-spec/git-project-directory-practice.git (push)
```

`fetch` oradan alma adresidir. `push` oraya gönderme adresidir.

## Problems Encountered & Solutions

Bu adımda komut hatası olmadı. Kod henüz GitHub'a gitmemişti. Gönderme bir sonraki günün işi.

## What I Learned

`git remote add` yalnızca adresi kaydeder.

## Key Takeaways

`origin` uzak deponun adıdır.
