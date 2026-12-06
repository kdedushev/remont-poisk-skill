# Инструкция для агента Antigravity (macOS): установка, обновление и откат

Этот файл написан **для агента**. Выполняй шаги сам, объясняя пользователю простыми словами только те моменты, где нужно его действие (нажать «Разрешить», открыть папку или войти на сайт). Не используй в общении с пользователем слова «скилл», «терминал», «промпт», «репозиторий», «субагент».

## 1. Установка и безопасная замена (подходит и для первой, и для повторной установки)

Не используй `git` и системный `python3` (на чистом Mac они могут вызвать многогигабайтную установку Xcode Command Line Tools). Используй встроенные в macOS `curl` и `tar`.

1. Скачай архив во временную папку и проверь, что все обязательные файлы на месте:
   ```bash
   set -euo pipefail
   TMP_DIR="$(mktemp -d)"
   curl -fsSL "https://github.com/kdedushev/remont-poisk-skill/archive/refs/heads/main.tar.gz" | tar -xz -C "$TMP_DIR"
   SRC_DIR="$(find "$TMP_DIR" -maxdepth 1 -mindepth 1 -type d | head -n 1)"
   for req in VERSION CHANGELOG.md USTANOVKA.md \
     .agents/skills/remont/SKILL.md \
     .agents/skills/remont/references/mesta-start.md \
     .agents/skills/remont/references/slovar.md \
     .agents/skills/remont/references/proverka.md \
     .agents/skills/remont/references/instrumenty-mac.md; do
     test -f "$SRC_DIR/$req"
   done
   ```
2. Подготовь папки в `~/Remont` (не внутри `~/Documents`, чтобы iCloud не выгружал файлы). **Если помощник уже был установлен, сначала сделай полный снимок в `~/Remont/arhiv/`:**
   ```bash
   mkdir -p "$HOME/Remont/.agents/skills" "$HOME/Remont/kejsy" "$HOME/Remont/arhiv" "$HOME/.gemini/config/skills"
   if [ -d "$HOME/Remont/.agents/skills/remont" ]; then
     SNAP="$HOME/Remont/arhiv/$(date +%Y%m%d-%H%M%S)-obnovlenie"
     mkdir -p "$SNAP"
     cp -R "$HOME/Remont/.agents/skills/remont" "$SNAP/remont"
     printf "type=supply\nreason=install-or-update\n" > "$SNAP/opisanie.txt"
   fi
   ```
3. Собери свежую копию рядом (`remont.new`), положи внутрь также `VERSION`, `CHANGELOG.md` и `USTANOVKA.md`, и безопасно замени обе точки (проект `~/Remont/.agents/skills/remont` и глобальный резерв `~/.gemini/config/skills/remont`):
   ```bash
   STAGE="$TMP_DIR/remont-stage"
   cp -R "$SRC_DIR/.agents/skills/remont" "$STAGE"
   cp "$SRC_DIR/VERSION" "$SRC_DIR/CHANGELOG.md" "$SRC_DIR/USTANOVKA.md" "$STAGE/"

   rm -rf "$HOME/Remont/.agents/skills/remont.new" "$HOME/.gemini/config/skills/remont.new"
   cp -R "$STAGE" "$HOME/Remont/.agents/skills/remont.new"
   cp -R "$STAGE" "$HOME/.gemini/config/skills/remont.new"

   rm -rf "$HOME/Remont/.agents/skills/remont" "$HOME/.gemini/config/skills/remont"
   mv "$HOME/Remont/.agents/skills/remont.new" "$HOME/Remont/.agents/skills/remont"
   mv "$HOME/.gemini/config/skills/remont.new" "$HOME/.gemini/config/skills/remont"
   ```
4. Создай личные файлы пользователя **только если их ещё нет** (существующие никогда не перезаписывай!):
   - `~/Remont/mesta.md`: если отсутствует, скопируй из `$HOME/Remont/.agents/skills/remont/references/mesta-start.md`.
   - `~/Remont/GEMINI.md`: если отсутствует, создай со стартовым текстом:
     ```markdown
     # Мои правила помощника по ремонту

     В этой папке любой вопрос о поломках, диагностике, пайке, схемах, маркировках микросхем и ремонтных сайтах разбирай по инструкции из `.agents/skills/remont/SKILL.md`.
     Правила ниже имеют приоритет над базовыми правилами и сохраняются при обновлениях.
     Говори просто, по-русски, как мастер с мастером. Без жаргона программистов.

     ## Мои личные предпочтения и доработки
     (Заполнится после короткого знакомства и будет пополняться по моим просьбам.)
     ```
5. Удали временную папку: `rm -rf "$TMP_DIR"`.

## 2. Бесплатные доп. инструменты на Mac (необязательные — при сбое не останавливай установку!)

Если пользователь попросил поставить доп. набор (или согласился), ставь без `brew` и без `sudo`:

1. Всегда добавь `~/.local/bin` в `PATH` текущей команды, затем проверь `uv`:
   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   command -v uv >/dev/null || curl -LsSf https://astral.sh/uv/install.sh | sh
   export PATH="$HOME/.local/bin:$PATH"
   ```
2. Поставь `Agent-Reach` **строго по официальной ссылке GitHub** (никогда не ставь `agent-reach` с PyPI — там чужой пакет!), а также `youtube-transcript-api` и `yt-dlp`:
   ```bash
   uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
   agent-reach setup
   uv tool install youtube-transcript-api
   uv tool install yt-dlp
   ```
   *(Не удаляй автоматически никакие сторонние файлы пользователя.)*
3. **Реальная проверка в работе** (каждую команду запускай отдельно, ошибка не блокирует работу помощника):
   - Поиск по Китаю: `agent-reach bilibili search 'iPhone 维修' --limit 1`
   - Поиск роликов YouTube: `yt-dlp --ignore-config --flat-playlist --print '%(id)s %(title)s' 'ytsearch1:iPhone repair'`
   - Получение субтитров YouTube: `youtube_transcript_api ArvOzwf1e5w --languages hi en --format text | head -c 120`
   - Честно сообщи пользователю в 2–3 строках, что именно сработало, а что не запустилось — и подчеркни, что **помощник работает и через встроенный поиск и браузер Antigravity**.

## 3. Короткое знакомство после первой установки

1. Подскажи одной фразой: «Теперь открой в Antigravity папку **Remont** (Файл → Открыть папку → Remont) — в ней будут копиться все твои ремонты и настройки».
2. Задай 3–4 простых вопроса (чтобы можно было ответить свободно):
   - Какую технику и бренды приносят чаще всего?
   - Какими форумами, каналами или программами схем (например, XZZ, Borneo, JCID, ZXW, OpenBoardView) ты уже пользуешься?
   - На каких ремонтных сайтах уже есть аккаунт (например, 4PDA, VLab, GSMForum)?
   - Как удобнее получать ответ у стола: сначала коротко «что проверить первым», или сразу подробный разбор?
3. Перед записью ответов сделай один снимок обоих файлов в `~/Remont/arhiv/$(date +%Y%m%d-%H%M%S)-znakomstvo/` с `opisanie.txt` (`type=personal\nfiles=GEMINI.md,mesta.md`), затем аккуратно обнови `~/Remont/GEMINI.md` и `~/Remont/mesta.md`.

## 4. Обновление («обнови помощника»)

1. Выполни шаги 1–3 из раздела «Установка и безопасная замена» (они автоматически создадут снимок текущей версии в `~/Remont/arhiv/ГГГГММДД-ЧЧММСС-obnovlenie/`, проверят новый архив и обновят `SKILL.md`, `references/`, `VERSION`, `CHANGELOG.md` и `USTANOVKA.md`, не трогая `GEMINI.md`, `mesta.md` и `kejsy/`).
2. В 1–2 строках перескажи пользователю по свежему `CHANGELOG.md`, что изменилось.

## 5. Откат («верни как было» / «отмени последнее»)

1. Найди самый свежий каталог в `~/Remont/arhiv/` и прочитай в нём `opisanie.txt`:
   - Если `type=supply` — восстанови папку `remont` из этого снимка в `~/Remont/.agents/skills/remont` и `~/.gemini/config/skills/remont`.
   - Если `type=personal` — восстанови все файлы, перечисленные в `files=` (например, `GEMINI.md` и/или `mesta.md`), обратно в `~/Remont/`. Новые файлы в `~/Remont/kejsy/` никогда не удаляй.
2. Подтверди пользователю одной фразой, что именно вернул.
