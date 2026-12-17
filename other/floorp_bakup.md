Floorp — резервное копирование сессии (Kubuntu)

1. Где хранятся файлы сессии

Путь к моему профилю Floorp:

~/.var/app/one.ablaze.floorp/.floorp/8sixyev6.default-default/

Папка с резервными копиями сессии:

~/.var/app/one.ablaze.floorp/.floorp/8sixyev6.default-default/sessionstore-backups/

Основные файлы:

- "previous.jsonlz4" — предыдущая сохранённая сессия.
- "recovery.jsonlz4" — текущая восстанавливаемая сессия.
- "recovery.baklz4" — резервная копия текущей сессии.
- "upgrade.jsonlz4-*" — копии сессии, сохранённые при обновлении браузера.

2. Создать резервную копию

Перед копированием желательно полностью закрыть Floorp, чтобы файлы сессии не менялись во время копирования.

mkdir -p ~/Floorp-session-backup
cp -a ~/.var/app/one.ablaze.floorp/.floorp/8sixyev6.default-default/sessionstore-backups/. ~/Floorp-session-backup/

Копирование включает все файлы из папки "sessionstore-backups", в том числе файлы обновлений.

3. Проверить резервную копию

ls -lah --time-style=long-iso ~/Floorp-session-backup

Проверить исходную папку:

ls -lah --time-style=long-iso ~/.var/app/one.ablaze.floorp/.floorp/8sixyev6.default-default/sessionstore-backups/

4. Создать отдельную копию с датой

Чтобы не перезаписывать предыдущую резервную копию, можно создавать отдельную папку с текущей датой:

BACKUP="$HOME/Floorp-backup-$(date +%Y-%m-%d_%H-%M-%S)"
mkdir -p "$BACKUP"
cp -a ~/.var/app/one.ablaze.floorp/.floorp/8sixyev6.default-default/sessionstore-backups/. "$BACKUP/"
echo "Резервная копия сохранена в: $BACKUP"

5. Восстановить список URL из резервной копии

1. Открыть инструмент Session History Scrounger:
   
   https://www.jeffersonscher.com/ffu/scrounger.html

2. Открыть папку с нужной резервной копией в Dolphin.

3. Перетащить файл "previous.jsonlz4" в поле "Drop File".

4. Если нужных ссылок нет, проверить:
   
   - "recovery.baklz4"
   - "recovery.jsonlz4"
   - файлы "upgrade.jsonlz4-*"

5. Найти нужные URL и открыть их в Floorp.

Важно: Scrounger помогает извлечь URL из файла сессии, но сам по себе не восстанавливает окна Floorp целиком.

6. Найти папку сессии, если путь изменится

find ~/.var/app/one.ablaze.floorp ~/.floorp \
  -type d -name 'sessionstore-backups' -print 2>/dev/null

7. Найти файлы резервных сессий

find ~/.var/app/one.ablaze.floorp ~/.floorp \
  -type f \( \
    -name 'previous.jsonlz4' -o \
    -name 'recovery.jsonlz4' -o \
    -name 'recovery.baklz4' -o \
    -name 'sessionstore.jsonlz4' \
  \) -print 2>/dev/null

8. Правила безопасности

- Перед копированием полностью закрывать Floorp.
- Хранить резервные копии отдельно от исходного профиля.
- Не удалять и не заменять оригинальные файлы сессии до проверки резервных копий.
- Для важных рабочих сессий создавать отдельные резервные копии регулярно.
- Помнить, что файлы сессии могут содержать URL закрытых вкладок и другую приватную информацию.
