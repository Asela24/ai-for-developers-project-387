# EasyBook

**Демо: https://easybook-zcmj.onrender.com** (бесплатный инстанс Render засыпает при простое, первое открытие может занять до минуты)

[![hexlet-check](https://github.com/Asela24/ai-for-developers-project-387/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/Asela24/ai-for-developers-project-387/actions)

Разработайте совместно с ИИ сервис для бронирования звонков

Учебный проект Хекслета: https://ru.hexlet.io/programs/ai-for-developers
Как это должно работать: https://files.hexlet.app/a/2ipc5m

## Стек

- Typescript, vite. shadcn/ui, react, tanstack router
- Testing: vitest
- Docker
- Nodejs for backend
- SDK is @hey-api/openapi-ts
-  TypeSpec → OpenAPI
  ├─ фронт: openapi-typescript + openapi-fetch (или hey-api / orval)
  └─ бек:   Fastify + fastify-openapi-glue + openapi-typescript для типов
            + Schemathesis в CI


## Установка

```bash
git clone https://github.com/Asela24/ai-for-developers-project-387.git
cd ai-for-developers-project-387
mise install
pnpm install
```

## Использование

```bash
mise run dev
```

Приложение: http://localhost:5173. API проксируется под `/api`.

## Docker

Один образ из корневого `Dockerfile`: сервер отдаёт собранный фронтенд и API под `/api` на порту из переменной `PORT`.

```bash
docker build -t easybook .
docker run --rm -e PORT=8080 -p 8080:8080 easybook
```

Приложение: http://localhost:8080.

## Данные

Данные хранятся в памяти сервера и **сбрасываются при каждом перезапуске**: брони пропадают, типы событий возвращаются к стандартным. На бесплатном тарифе Render инстанс засыпает после простоя, и пробуждение — это тоже перезапуск.

## Деплой

Публичная ссылка: https://easybook-zcmj.onrender.com

Приложение развёрнуто на [Render](https://render.com) как Web Service (Docker, бесплатный тариф) из ветки `main`, каждый коммит в `main` деплоится автоматически. `PORT` Render задаёт сам.

## CI и релизы

Эти воркфлоу работают без модели: секрета Claude у них нет.

### Тесты и линтер (`ci`)

Воркфлоу [`.github/workflows/ci.yml`](.github/workflows/ci.yml) запускается на каждый push в любую ветку, в том числе в ветки PR. Он ставит инструменты из `mise.toml` и выполняет `mise run check`, то есть те же проверки, что и локально: форматирование, линтер, типы, knip, syncpack, API-тесты, расхождение контракта, booking-rule probe, Playwright e2e на реальном сервере и сборку. Новый push в ту же ветку отменяет устаревший прогон.

- **Где смотреть:** [Actions → ci](https://github.com/Asela24/ai-for-developers-project-387/actions/workflows/ci.yml), в PR это проверка `check`.

Автотесты Хекслета (`hexlet-check.yml`) идут отдельно, на каждый push в любую ветку и тег. Их статус показывает бейдж в начале README.

### Релизы (`release-please`)

Воркфлоу [`.github/workflows/release-please.yml`](.github/workflows/release-please.yml) запускается на каждый push в `main`. [release-please](https://github.com/googleapis/release-please) читает коммиты в формате Conventional Commits (их проверяет commitlint в хуке `commit-msg`), затем создаёт или обновляет release-PR с новой версией и `CHANGELOG.md`. Версия и настройки лежат в [`.release-please-manifest.json`](.release-please-manifest.json) и [`release-please-config.json`](release-please-config.json).

- **Что попадает в релиз:** `feat:` поднимает minor, `fix:` поднимает patch, `!` после типа (`feat!:`) или футер `BREAKING CHANGE:` поднимает major (из `0.x` сразу в `1.0.0`). Коммиты `chore:`, `docs:`, `ci:` и `test:` release-PR не создают. Старые коммиты в другом формате (`Add README.md`) release-please пропускает, переписывать историю не нужно.
- **Мерж release-PR** делает человек: тогда release-please ставит тег и создаёт GitHub Release.
- **Где смотреть:** прогоны на странице [Actions → release-please](https://github.com/Asela24/ai-for-developers-project-387/actions/workflows/release-please.yml), release-PR в [списке PR](https://github.com/Asela24/ai-for-developers-project-387/pulls?q=is%3Apr+label%3A%22autorelease%3A+pending%22).

## Проверка сценариев

Воркфлоу [`.github/workflows/verify.yml`](.github/workflows/verify.yml) на каждом PR проверяет доработку независимо от сессии, которая её писала. Это отдельное задание CI без секрета модели, логика лежит в [`scripts/verify-scenarios.sh`](scripts/verify-scenarios.sh).

1. **Какой коммит проверен.** Задание забирает сам head PR (`ref: head.sha`, а не merge-коммит) и печатает `git rev-parse HEAD`. Если SHA не совпадает с head PR, проверка падает.
2. **Какие сценарии.** В описании PR указана спецификация (`Спецификация: #N`). Из её раздела `## Verification Scenarios` берутся основной и соседний сценарии: названия Playwright-тестов, выбранные при согласовании спеки (скилл `to-spec`). Для правок документации и CI пишут `Спецификация: нет`.
3. **Head:** оба сценария должны пройти. Trace записывается явно (`--trace on`), иначе для успешного прогона его не будет.
4. **Base**, для PR `fix:` и `feat:`. E2e-тесты из head запускаются на приложении базового коммита. Основной сценарий должен упасть: тест действительно ловит ошибку или отсутствие новой возможности. Для `fix:` соседний сценарий обязан пройти и там.
5. **Свидетельство:** артефакт `verification-pr<N>-<sha>` с `sha.txt`, `verdict.txt`, `result.md`, логами и trace. Сводка дублируется в Summary прогона.

После нового push старый артефакт остаётся свидетельством прежней версии, и проверка запускается заново. Авторевью идёт параллельно и может ещё не видеть артефакт. Поэтому перед мержем человек сверяет SHA артефакта с текущим head PR и открывает результат (trace: `npx playwright show-trace trace.zip` или https://trace.playwright.dev).

## MCP

В `.mcp.json` лежит проектная конфигурация MCP для Claude Code: [Render MCP](https://render.com/docs/mcp-server) для управления деплоем, логов и статуса сервиса. Ключа в файле нет, он берётся из переменной окружения.

1. Создайте API key в Render: **Account Settings → API Keys → Create API Key**.
2. Добавьте его в окружение, например в `~/.zshrc`, не в репозиторий:
   ```bash
   export RENDER_API_KEY=rnd_...
   ```
3. Запустите Claude Code в корне репозитория и разрешите проектный сервер `render`. `/mcp` покажет его статус.
4. Выберите workspace: «Set my Render workspace to <имя>».

## ИИ-агент в issues и PR (`@claude`)

Воркфлоу [`.github/workflows/claude.yml`](.github/workflows/claude.yml) запускает [Claude Code](https://github.com/anthropics/claude-code-action) прямо в GitHub: агент берёт задачу из комментария, работает на свежем раннере и отвечает в том же issue или PR.

- **Событие:** новый комментарий в issue или PR (`issue_comment` и `pull_request_review_comment`, только `types: [created]`).
- **Команда (mentions):** только `@claude`. Других триггеров нет: `/claude`, назначение исполнителя и метки не настроены.
- **Кто может запустить:** только люди с ролью OWNER, MEMBER или COLLABORATOR. Комментарии ботов игнорируются, PR из форков отклоняются до использования секретов.
- **Модель:** `claude-opus-5-5`, авторизация через подписку Claude (секрет `CLAUDE_CODE_OAUTH_TOKEN` в GitHub Secrets).
- **Назначение:** отвечать на вопросы по коду, ревьюить PR, разбирать обращения, вести задачи по процессу первого проекта. В `.claude/skills/` лежат скиллы `triage`, `to-spec`, `to-tickets`, `implement-spec` и `tdd` (из [mattpocock/skills](https://github.com/mattpocock/skills)). Настройки трекера берутся из `docs/agents/` через `AGENTS.md`.
- **Результат:** один комментарий агента, который обновляется по ходу работы. Изменения в коде агент пушит в ветку `claude/…` и даёт ссылку на создание PR. Сам PR не создаёт и в `main` не мержит. Прогон виден во вкладке Actions.
- **Ограничения:** одновременно работает не больше одного агента на весь репозиторий (`concurrency` на уровне job, `cancel-in-progress: false`): новый запрос ждёт, пока закончится текущий. У GitHub в очереди одно место, поэтому если пришло несколько запросов, ждёт только последний. Тайм-аут 30 минут.
- **Решение по share:** share выключен, публичных ссылок на сессию нет. Ход работы виден в комментарии агента и в логе прогона в Actions.

Примеры:

```text
@claude объясни, как устроена проверка пересечений броней
@claude разбери обращение по скиллу triage, предложи следующий шаг, код пока не меняй
@claude /to-spec по обсуждению выше
@claude /to-tickets #12
@claude /implement-spec #12
```

### Автотриаж новых issue

Воркфлоу [`.github/workflows/claude-triage.yml`](.github/workflows/claude-triage.yml) запускается событием `issues: opened`, без комментария. Инструкция лежит в `prompt` воркфлоу: запустить скилл `triage` на новом issue. Агент пересказывает обращение в терминах глоссария, задаёт вопросы, если данных не хватает (метка `needs-info`), и предлагает следующий шаг. Код не меняет, метку `ready-for-agent` не ставит: брать ли задачу в работу, решает человек.

- **Что пропускается:** issue от ботов (тикеты, которые `claude[bot]` создал через `to-tickets`) и issue, у которых при создании уже есть метка триажа (`ready-for-agent`, `needs-info`, `wontfix`). Метки описаны в [`docs/agents/triage-labels.md`](docs/agents/triage-labels.md).
- **Кто может запустить:** автор issue с ролью OWNER, MEMBER или COLLABORATOR.
- **Инструменты агента:** чтение кода и `gh issue view/list/comment/edit`. Без `git`, `pnpm` и `mise`.
- **Повторный разбор** после ответов автора: комментарий `@claude разбери обращение по скиллу triage` в том же issue.

### Анализ устаревших зависимостей

Воркфлоу [`.github/workflows/claude-deps.yml`](.github/workflows/claude-deps.yml) ищет устаревшие зависимости. Список собирает `pnpm outdated -r` без модели и кладёт его в Summary прогона. Агент читает этот отчёт, по коду оценивает, как обновление затронет проект, и ведёт один issue с меткой `outdated-deps`.

- **Когда:** в ночь с понедельника на вторник в ноябре 2026 года (понедельник 22:00 UTC, 01:00 по Москве). С учётом срока жизни (ниже) полезный плановый запуск один: 23 ноября 2026. В cron нет поля года, поэтому первый шаг пропускает плановые запуски вне ноября 2026. Вручную воркфлоу запускается из вкладки Actions (`workflow_dispatch`) до 26 ноября 2026 включительно.
- **Результат:** один issue «Устаревшие зависимости» на всё время. Если он закрыт, его снова открывает шаг перед запуском агента. В теле issue текущий список: по каждой зависимости проблема, как она затронет наш код, предлагаемое действие и ссылка на отчёт (прогон). За каждый запуск добавляется один комментарий только о новом или изменившемся. Если устаревших зависимостей нет, агент тоже пишет об этом.
- **Прогоны:** все запуски и кнопка ручного запуска (Run workflow) находятся на странице [Actions → claude-deps](https://github.com/Asela24/ai-for-developers-project-387/actions/workflows/claude-deps.yml). Ссылка на конкретный прогон выглядит как `https://github.com/Asela24/ai-for-developers-project-387/actions/runs/<run_id>`. Агент ставит её в issue как «отчёт».
- **Где хранится результат:**
  - Отчёт `pnpm outdated -r` в JSON лежит в Summary прогона, на его странице в Actions. GitHub хранит его вместе с прогоном (по умолчанию 90 дней).
  - Анализ лежит в issue с меткой [`outdated-deps`](https://github.com/Asela24/ai-for-developers-project-387/issues?q=label%3Aoutdated-deps). В теле — текущий список устаревших зависимостей, в комментариях — история запусков со ссылками на прогоны.
  - В репозиторий ничего не коммитится. Файл `outdated.json` существует только на раннере во время прогона.
- **Ограничения:** тайм-аут 15 минут, одновременно идёт один анализ (`concurrency`, `cancel-in-progress: false`). Из mise ставятся только node и pnpm.
- **Защита от чужих комментариев:** репозиторий публичный, и комментировать issue может кто угодно. Поэтому issue находит, создаёт или открывает заново шаг без модели. Агенту передаётся только тело issue и комментарии прошлых запусков от `github-actions[bot]` (файл `issue-state.md`). Доступа к GitHub у агента нет: он пишет файлы `report-body.md` и `report-comment.md`, а в issue их публикует следующий шаг без модели. Если агент упал или не уложился в тайм-аут, issue остаётся прежним.
- **Инструменты агента:** `Read`, `Grep`, `Glob`, `Write`. Код не меняет, `gh`, `pnpm` и `git` не запускает.
- **Срок жизни:** воркфлоу временный. С пятницы, 27 ноября 2026 (00:00 UTC), шаг-гейт пропускает любой запуск, плановый или ручной, поэтому плановый запуск 30 ноября ничего не делает. Сам файл и этот раздел удаляются по issue [#18](https://github.com/Asela24/ai-for-developers-project-387/issues/18).

### Автоматическое ревью PR

Воркфлоу [`.github/workflows/claude-review.yml`](.github/workflows/claude-review.yml) запускается событием `pull_request` (`opened`, `synchronize`, `reopened`, `ready_for_review`), без комментария. Ревьюер независим от автора PR, будь то человек или `@claude`: это отдельная сессия, которая видит только diff, код, критерии из [`REVIEW.md`](REVIEW.md) и согласованную спецификацию из GitHub Issues, а не переписку автора. Результат сверяется со спекой по пунктам: решения, пользовательские истории, решения о тестах, Out of Scope и выбранные сценарии. Замечания он оставляет inline с уровнем (🔴 блокер, 🟡 стоит исправить, 🟢 мелочь) и заканчивает итоговым комментарием с вердиктом. PR не одобряет и изменений не запрашивает: решение о мерже остаётся за человеком.

- **Чьи PR проверяются:** только открытые владельцем репозитория или `claude[bot]`. PR других авторов токен Claude не тратят.
- **Что пропускается:** черновики (ревью начнётся на `ready_for_review`) и PR из форков (на `pull_request` им не дают секретов).
- **Предел запусков:** 4 ревью на PR. Первый шаг задания считает кодом, без модели, прошлые запуски этого воркфлоу для PR: запуски `pull_request` из ветки head с момента открытия PR, кроме пропущенных черновиков. После исчерпания задание падает до вызова модели. Причина, SHA head и ссылка на логи прогона выводятся в аннотации и в Summary вместе со списком прошлых запусков. Шаг написан прямо в воркфлоу, а не скриптом в ветке: токен App выдаётся, только если воркфлоу совпадает с `main`, поэтому PR не может ослабить предел. Дальше ревьюят вручную или через `@claude`.
- **Отмена устаревшего ревью:** одно ревью на PR (`concurrency` по номеру PR, `cancel-in-progress: true`). Новый пуш отменяет идущее ревью, и проверяется уже новый head.
- **Тайм-аут:** 20 минут.
- **Права:** `GITHUB_TOKEN` только на чтение (`contents`, `pull-requests`, `issues`, `actions`, `checks`, `statuses`: `read`), `id-token: write` для токена Claude GitHub App, от имени которого публикуются комментарии.
- **Инструменты агента:** `Read`, `Grep`, `Glob`, `gh pr view/diff/comment`, `gh issue view` (спека), `gh run list/view` (прогон `verify`) и inline-комментарии. Без `git`, `pnpm` и `mise`, поэтому код PR не выполняется в задаче с токеном Claude.
- **Повторное ревью** без нового пуша: комментарий `@claude проверь PR по REVIEW.md`.

### GitHub App

На репозиторий установлено [Claude GitHub App](https://github.com/apps/claude). Воркфлоу обменивает OIDC-токен прогона на короткоживущий токен приложения. Этот токен действует только в этом репозитории и только до конца прогона. От имени `claude[bot]` агент комментирует, пушит ветки и работает с issues. Собственный `GITHUB_TOKEN` прогона остаётся только на чтение.

### Отличие от OpenCode

Сначала в проекте был агент [OpenCode](https://opencode.ai/docs/github/) (`.github/workflows/opencode.yml`, issue #1). Его заменил Claude Code с теми же сценариями: ответы в issue/PR и скиллы `to-spec` → `to-tickets` → `implement-spec`. Различия:

| | OpenCode (было) | Claude Code (сейчас) |
| --- | --- | --- |
| Команда | `/oc`, `/opencode` | `@claude` |
| GitHub App | OpenCode App | Claude GitHub App (`claude[bot]`) |
| Модель | `opencode/big-pickle` | `claude-opus-5-5` |
| Ключ в Secrets | `OPENCODE_API_KEY` | `CLAUDE_CODE_OAUTH_TOKEN` (подписка Claude) |
| Инструкции проекта | читает `AGENTS.md` напрямую | читает `CLAUDE.md`, который подключает `AGENTS.md` |
| Скиллы | из окружения агента | закоммичены в `.claude/skills/`, поэтому есть на свежем раннере |
| Права агента | полный набор инструментов | только явно разрешённые команды (`gh`, `pnpm`, `mise run`, `git`) |
| Результат | сам открывает PR | пушит ветку `claude/…` и даёт ссылку на создание PR |
| Share | может публиковать ссылку на сессию | публичных ссылок нет, лог только в Actions |
| PR из форков | не проверялись | отклоняются до использования секретов |

## Pull request

Описание PR заполняется по шаблону [`.github/pull_request_template.md`](.github/pull_request_template.md): что и зачем со ссылкой `Refs #N` на тикет, выполненные проверки, уровень риска и способ отката. GitHub подставляет шаблон в каждый новый PR, в том числе созданный по ссылке от `@claude`.

## Самооценка

Личные выводы о том, как на деле работал GitHub-агент (доработка: issue [#7](https://github.com/Asela24/ai-for-developers-project-387/issues/7) → спека [#9](https://github.com/Asela24/ai-for-developers-project-387/issues/9) → тикет [#10](https://github.com/Asela24/ai-for-developers-project-387/issues/10) → PR [#16](https://github.com/Asela24/ai-for-developers-project-387/pull/16)).

1. Всё было круто, но он часто бежал впереди паровоза, и его нужно было прям останавливать. Часто делал слишком много, но мне очень понравились скиллы и то, как он помогает всё триажить.

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
