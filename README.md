# PersonaN1.github.io

Корневой сайт GitHub Pages для `personan1.github.io`. Проекты (`/TrainingLoop/`, `/SetLoop/`) живут в своих
репозиториях; здесь только то, что должно лежать в корне домена.

- `.well-known/apple-app-site-association` — Universal Links: ссылки `/s#…` открывают TrainingLoop.
  `.nojekyll` нужен, чтобы GitHub Pages отдавал папку `.well-known`.
- `s/` — страница Отправки тренера для тех, у кого нет TrainingLoop: раскодирует данные после `#` в браузере и
  показывает тренировки текстом. Данные на сервер не уходят.
  - `shipment.js` — декодер, те же правила, что `ShipmentCodec` в TrainingLoopCore (TrainingLoop TECH T14).
  - `catalog.json` — встроенные упражнения по номерам. Генерируется в репозитории TrainingLoop:
    `python3 tools/export_catalog.py ../PersonaN1.github.io/s/catalog.json`.
- `test/` — `node --test`: декодер читает общие тестовые ссылки приложения (`shipments-v1.json` копируется из
  TrainingLoop `Packages/TrainingLoopCore/Tests/TrainingLoopCoreTests/Fixtures/`).

Ссылки живут в переписках вечно: путь `/s` и формат v1 не меняются, аккаунт GitHub не переименовывается
(coach-research ADR 0001).
