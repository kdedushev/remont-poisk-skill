# Помощник по ремонту для Antigravity (macOS)

Ищет живой опыт мастеров по ремонту телефонов, ноутбуков, материнских плат и прочей электроники на русском, английском, китайском и хинди, перепроверяет рискованные советы по пайке и копит базу ремонтов на вашем Mac.

## Установка

Откройте **Antigravity** на Mac, войдите в Google и отправьте агенту:

```text
Установи помощника по ремонту отсюда: https://github.com/kdedushev/remont-poisk-skill — поставь сам навык, бесплатные инструменты поиска и YouTube-субтитров на Mac, проверь их в деле и проведи со мной короткое знакомство.
```

Дальше просто пишите или шлите фото как коллеге-мастеру: *«iPhone 13 после воды, 45 мА»*, *«запомни этот сайт»*, *«заработало, была катушка L2700»*, *«отвечай короче»*, *«верни как было»*, *«обнови помощника»*.

---

## Для агента (macOS)

Не используй `git` и системный `python3` (на чистом Mac они тянут установку Xcode).

1. Скачай архив `https://github.com/kdedushev/remont-poisk-skill/archive/refs/heads/main.tar.gz` через `curl` и `tar`, положи `.agents/skills/remont` в `~/.gemini/config/skills/remont` (если уже была — сначала сохрани копию в `~/Remont/arhiv/`, а старую `~/Remont/.agents/skills/remont`, если есть, тоже убери туда).
2. Создай `~/Remont/` (вне `~/Documents`, чтобы iCloud не выгружал файлы) с `kejsy/`, `arhiv/`, и — только если их ещё нет — `mesta.md` (из `references/mesta-start.md`) и пустой `GEMINI.md`.
3. Необязательно (при сбое не останавливайся): через standalone `uv` (без `brew`/`sudo`, добавив `~/.local/bin` в `PATH`) поставь `Agent-Reach` **строго с GitHub** (`https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip`, в PyPI чужой пакет!), `agent-reach setup`, `youtube-transcript-api` и `yt-dlp`, проверь их коротким поиском по Bilibili и субтитрами YouTube.
4. Коротко расспроси мастера (техника, привычные форумы/схемы, где есть аккаунты, удобный стиль ответов) и запиши в `~/Remont/GEMINI.md` и `~/Remont/mesta.md`.
