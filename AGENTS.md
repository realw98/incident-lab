# AGENTS.md

## Назначение

- Ошибки в базовой версии ожидаемы и создаются самим приложением. Отсутствие новых Sentry-событий не доказывает исправление: сверяйте и `requests.jsonl`, и успешный контрольный трафик.

## Команды

- Инструменты заданы в `mise.toml`: Node 26 (встроенный `node:sqlite`), pnpm 12, `mise install && mise run setup`. Для работы через Docker Node/pnpm на хосте не нужны.
- CI-эквивалент проверок — `mise run check` (`hk check --all` + `pnpm test`), не `make check`: Makefile-вариант проверяет только lint + test. CI дополнительно делает container smoke: `make up`, `make traffic`, `docker compose run --rm --no-deps app pnpm test`.
- `pnpm lint` уже включает typecheck, oxlint и проверку формата oxfmt; отдельно: `pnpm typecheck`, `pnpm test`, один тест — `pnpm exec vitest run tests/application.test.ts -t "имя теста"`.
- TypeScript strict + `erasableSyntaxOnly`: не используйте enums, namespaces и parameter properties.
- `hk` pre-commit автофиксит быстрые шаги; `mise run fix` запускает полный fix. commit-msg требует conventional commit, pre-push прогоняет полный набор проверок.
- Docker: `make up`, `make down`, `make traffic`, `make events`, `make reset`; порт меняется через `APP_PORT=8088 make up`; нагрузка управляется `ROUNDS` (целое 1..1000) и `RUN_ID`/`TRAFFIC_RUN_ID`.
- Текущий `make up` запускает Compose в foreground — `make traffic` и `make events` выполняйте в другом терминале.
- Для контрольной проверки: закоммитьте изменения, затем `RELEASE=$(git rev-parse HEAD) RUN_ID=<id> make up` и `RUN_ID=<id> make traffic`. Значение `RELEASE=local` подходит только для знакомства со стендом.
- `make reset` останавливает приложение и удаляет только артефакты в `var/`; после него снова нужен `make up`.

## Устройство

- HTTP entrypoint — `src/server.ts`; запуск напрямую через Node 26 (`pnpm start`), без сборки. Отдельного сервера SQLite нет.
- `public/api.js#searchUrl` используют и браузерный клиент, и `scripts/traffic.ts`: изменение функции меняет поведение обоих.
- Sentry SDK пишет envelopes/events в `var/` через локальный file transport; облачный Sentry, сервер, аккаунт и токен не нужны. `requests.jsonl` ведёт сам сервер; `/health` в журнал не попадает.
- `var/` смонтирован в контейнер и исключён из Git; одна строка JSONL = одна запись. Фильтруйте по `release` и `tags.run_id`; связывайте запрос и событие через `tags.request_id` ↔ `requestId`. `make events` уважает `FILTER_RUN_ID` и `FILTER_RELEASE`.
- Тесты сами поднимают сервер во временном `DATA_DIR` с `PORT=0`, `RELEASE=test-sha`, `RUN_ID=test-run`, `ENABLE_TEST_ERROR=1` и читают логи из этой директории. Не запускайте два процесса с одним `DATA_DIR`; для изолированных ручных запусков задавайте разные `DATA_DIR`, `PORT`, `RELEASE`, `RUN_ID`.

## Контракт и соглашения

- Цены в копейках. Каталог показывает только активные товары; поиск — частичное совпадение без учёта регистра. Сохранённая корзина может содержать снятый с продажи товар id 4: он не должен ломать остальные позиции и не входит в сумму. Промокод необязателен, `WELCOME` даёт скидку 10%.
- Существующие тесты проверяют только базовую работоспособность; на исправляемое поведение добавляйте регрессионный тест.
- Заголовки PR проверяются как Conventional Commits; сообщения коммитов проверяет CI.
- Не добавляйте API-ключи моделей и GitHub-токены в Compose/Actions этого приложения: публикация — отдельный компонент.
- Для GitHub CLI задайте этот репозиторий по умолчанию и явно передавайте `--repo`, как описано в README.
