# Проверенные команды доп. инструментов (macOS)

Все команды ниже **необязательные**. Перед запуском добавь `export PATH="$HOME/.local/bin:$PATH"` и проверь `command -v <инструмент>`. При отсутствии, лимите (`429`), капче или `UPSTREAM_BROKEN` не зацикливайся — сразу переключайся на встроенный поиск и встроенный браузер Antigravity.

## YouTube: поиск и субтитры на 4 языках (без входа)
- **Субтитры** (передавать ID после `v=`, не всю ссылку; если языка нет — `--list-transcripts`):
  ```bash
  youtube_transcript_api <VIDEO_ID> --languages ru hi en zh-Hans --format text
  ```
- **Субтитры с таймкодами** (чтобы дать мастеру точную секунду с прибором):
  ```bash
  youtube_transcript_api <VIDEO_ID> --languages ru hi en zh-Hans --format json
  ```
- **Быстрый список роликов** (устойчивее к проверкам YouTube):
  ```bash
  yt-dlp --ignore-config --flat-playlist --print '%(id)s %(duration)s %(title)s' 'ytsearch6:<запрос>'
  ```

## Веб и Китай через `agent-reach` (бесплатно, без ключей)
- **Смысловой поиск (Exa) и чистое чтение страницы (Exa / Jina)** — часто читает даже сайты, где обычный `curl` получает `403` (ChinaFix, Repair.wiki, GSMHosting, 4PDA):
  ```bash
  agent-reach web search '<запрос>' --limit 5
  agent-reach web read '<URL>'
  ```
  *(Внимание: у бесплатного Exa бывают паузы при частых запросах подряд — держи бюджет 3–4 запроса и используй встроенный поиск Antigravity основным.)*
- **Bilibili без входа (поиск видео):**
  ```bash
  agent-reach bilibili search '<китайский запрос>' --limit 5
  ```
- **Обновление `agent-reach`:**
  `agent-reach update --check` → при необходимости `uv tool install --force https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip`

## Открытые API без ключей
- **iFixit (поиск гайдов):**
  ```bash
  curl -fsSG --max-time 8 'https://www.ifixit.com/api/2.0/suggest/<URL-запрос>?doctypes=guide'
  ```

## Встроенный браузер Antigravity (для закрытых сайтов)
- Используй встроенный браузер, когда нужно открыть HD-фото на ChinaFix, вложения на VLab/GSMHosting, посты Xiaohongshu или сайты с Cloudflare.
- **Только чтение.** Запрещено без явного «да» мастера тратить баллы форумов (`迅维币`, баллы VLab); запрещено публиковать сообщения, комментировать и скачивать/запускать исполняемые файлы (`.exe`, `.dmg`, `.pkg`).
