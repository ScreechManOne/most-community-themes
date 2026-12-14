# Каталог тем сообщества для «Моста»

`themes.json` читает приложение ([ScreechManOne/message-agregator](https://github.com/ScreechManOne/message-agregator)) в разделе «Темы сообщества».

## Как добавить свою тему
1. Сделайте открытый репозиторий с `manifest.json` и `theme.css` (удобно начать с [most-theme-template](https://github.com/ScreechManOne/most-theme-template)).
2. Откройте pull request, добавив строку в `themes.json`:
   ```json
   { "id": "my-theme", "repo": "me/my-repo" }
   ```
   `id`: `a-z`, `0-9`, `-`, `_`, до 64 символов, уникальный. Необязательное поле `"ref"` закрепляет ветку, метку или коммит.
3. Название, автора, версию и описание приложение берёт из `manifest.json` вашей темы.

Тема это только CSS. `@import`, сетевые `url()` и код приложение отклоняет. Не добавляйте темы, чей CSS вы не вправе распространять: сохраняйте лицензию и авторство оригинала.
