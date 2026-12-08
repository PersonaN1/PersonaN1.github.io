# PersonaN1.github.io

Корень домена `personan1.github.io`. Здесь только то, что GitHub Pages может отдать лишь из корневого репозитория;
сами сайты и код приложений — в их репозиториях (`/TrainingLoop/`, `/SetLoop/`).

- `.well-known/apple-app-site-association` — Universal Links: ссылки тренера `/TrainingLoop/s#…` открывают TrainingLoop.
  Страница для тех, у кого приложения нет, и её тесты — в репозитории TrainingLoop (`site/s/`, docs/TECH.md T14).
- `.nojekyll` — чтобы GitHub Pages отдавал папку `.well-known`.
- `index.html` — указатель на приложения.

Путь `/TrainingLoop/s` не меняется: ссылки живут в переписках.
