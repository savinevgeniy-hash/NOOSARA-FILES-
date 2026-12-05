# NOOSARA Telegram File Gateway — рабочая инструкция

**Статус:** проверено реальной отправкой фотографии 05.12.2026.  
**Репозиторий:** `savinevgeniy-hash/NOOSARA-FILES-`  
**Ветка:** `main`  
**Бот:** [@NoosaraFilesBot](https://t.me/NoosaraFilesBot)

## 1. Назначение и рабочая схема

Отправляйте боту фотографию или документ. Google Apps Script получает файл через Telegram Bot API, загружает его в этот репозиторий в каталог `files/`, затем отправляет пользователю прямую ссылку на файл.

Поток:

`Telegram → Google Apps Script (polling) → Telegram getFile → GitHub Contents API → ссылка от бота`

Файлы хранятся в `files/`. Репозиторий публичный: **не отправляйте боту конфиденциальные, личные или секретные материалы**.

## 2. Подтверждённая конфигурация

- Telegram-бот: `@NoosaraFilesBot` (NOOSARA Files).
- Google Apps Script project: `NOOSARA Telegram Gateway`.
- Основной скрипт: `Code.gs`.
- Получение обновлений: long polling через time-driven trigger, не webhook.
- Интервал триггера: примерно 1 минута.
- Максимальный размер файла в текущей реализации: 10 MB.
- Поддерживаются фотографии и документы.
- Фото сохраняются с именем вида `photo_YYYYMMDD_HHMMSS.jpg`.
- Путь в GitHub формируется как `files/<updateId>_<timestamp>_<safeName>`.
- Перед загрузкой скрипт проверяет существование пути, чтобы не создавать повторный файл при повторной обработке update.

## 3. Script Properties

В Google Apps Script откройте **Project Settings → Script Properties**. Должны быть заданы:

| Свойство | Значение |
|---|---|
| `BOT_TOKEN` | токен именно бота `@NoosaraFilesBot` |
| `GITHUB_TOKEN` | fine-grained GitHub PAT с доступом только к репозиторию `NOOSARA-FILES-` и правом Contents: Read and write |
| `ALLOWED_USER_ID` | Telegram numeric user ID владельца |

`WEBHOOK_SECRET` для текущего polling-варианта не используется.

**Безопасность:** никогда не помещайте значения этих свойств в Git, README, Issues, скриншоты или переписку. Не публикуйте Bot Token и GitHub PAT. Если секрет раскрыт — отзовите/перевыпустите его и обновите Script Properties.

## 4. Запуск и управление

В редакторе Apps Script выберите функцию и нажмите Run:

- `startPolling()` — отключает webhook с сохранением ожидающих updates, удаляет прежние триггеры `pollTelegram`, создаёт один минутный триггер и сразу выполняет опрос.
- `pollTelegram()` — вручную выполнить один цикл получения и обработки updates.
- `checkPolling()` — проверить информацию о webhook и количество polling-триггеров.
- `stopPolling()` — остановить polling, удалив триггеры `pollTelegram`.

Обычная работа не требует ручного запуска `pollTelegram()`: установленный триггер вызывает её автоматически. После изменения Script Properties или восстановления скрипта запустите `startPolling()` заново.

## 5. Проверка работы

1. Откройте [@NoosaraFilesBot](https://t.me/NoosaraFilesBot).
2. Отправьте небольшую тестовую фотографию или документ.
3. Дождитесь ответа бота с прямой ссылкой на GitHub.
4. Откройте ссылку и убедитесь, что файл доступен.
5. Проверьте, что файл появился в [каталоге files](https://github.com/savinevgeniy-hash/NOOSARA-FILES-/tree/main/files).

### Зафиксированный успешный тест

05.12.2026 фотография была отправлена через бота и доступна в GitHub:

[Открыть тестовую фотографию](https://raw.githubusercontent.com/savinevgeniy-hash/NOOSARA-FILES-/main/files/274177281_20261205_101848_photo_20261205_101847.jpg)

Это подтверждает прохождение цепочки Telegram → Apps Script → GitHub и доступность результата по raw-ссылке.

## 6. Диагностика

Если бот не отвечает:

1. В Apps Script откройте **Executions** и проверьте последний запуск `pollTelegram` или `startPolling`.
2. Запустите `checkPolling()`; убедитесь, что polling trigger существует.
3. Проверьте наличие и корректность Script Properties: `BOT_TOKEN`, `GITHUB_TOKEN`, `ALLOWED_USER_ID`.
4. Убедитесь, что сообщение отправлено именно боту `@NoosaraFilesBot` и с разрешённого Telegram-аккаунта.
5. Проверьте лимит 10 MB и доступность GitHub-репозитория.
6. После исправления настроек выполните `startPolling()` и отправьте новый тестовый файл.

Если бот вернул ссылку, но файл не открывается, проверьте путь и наличие файла в `files/`. Не публикуйте диагностические журналы, если в них могут присутствовать токены или другие секреты.

## 7. Важные эксплуатационные правила

- Не включайте webhook одновременно с polling. Текущая рабочая схема — polling.
- Не меняйте имя репозитория: `NOOSARA-FILES-` (дефис в конце).
- Не меняйте default branch `main` без обновления конфигурации скрипта.
- Не удаляйте `files/` и загруженные материалы без отдельной проверки.
- Ссылки на raw-файлы публичны и доступны всем, у кого есть ссылка.
- Храните резервную копию `Code.gs` и секреты отдельно от публичного репозитория.
