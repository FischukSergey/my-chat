# Sprint 12 — безопасность, согласованность, эксплуатация

Источник: внешний статический аудит от 13.12.2026, пакет `review/my-chat-sprint12-cursor.zip`.  
База аудита и текущий HEAD: `b140134b57bc593c0d4c10b8e5d321133f73a4bf` (diff пустой, кроме неотслеживаемого `review/`).  
Сверка с кодом: 14.12.2026. Код, миграции и CI этим документом не меняются.

**Статус:** PLANNED  
**Порядок:** 12A → 12B → 12C. Sprint 9 остаётся после 12C. Код 12A не начинать, пока открыт незакрытый P0 предыдущего этапа.

## 1) Цель

Закрыть подтверждённые дефекты приватного мессенджера, не расширяя продукт: те же четыре сервиса, Go, PostgreSQL, PWA. Без Kafka, Redis, Kubernetes и новых сервисов.

| Этап | Документы | Результат |
|------|-----------|-----------|
| 12A | `docs/sprint-12a-plan.md`, `docs/sprint-12a-checklist.md` | Доступ к read, ротация сессий, логи, Docker socket, WS, JWT, logout |
| 12B | `docs/sprint-12b-plan.md`, `docs/sprint-12b-checklist.md` | Транзакции send/read/delete, идемпотентность, delivered/push |
| 12C | `docs/sprint-12c-plan.md`, `docs/sprint-12c-checklist.md` | CD по SHA, секреты, health, backup, lint, rate limit, frontend CI |
| 13 | `docs/sprint-13-plan.md` | Надёжная доставка и курсор истории |
| 14 | `docs/sprint-14-plan.md` | Хранение секретов на клиенте и WebAuthn |
| 9 | уже есть | At-rest и модель угроз для outbox/backup |

Оценка аудита (один разработчик, не замерена): 12A 22–37 ч, 12B 26–41 ч, 12C 20–35 ч.

Проект контрактов, которые появятся в 12A/12B: `docs/api-sprint-12.md`. Файл — черновик, эндпоинты ещё не реализованы.

## 2) Сверка замечаний

Статусы ниже — по исходникам HEAD, не по оценке риска. Production-логи, дампы и факт backup на VPS не читались.

| ID | Приоритет | Этап | Сверка | Что в коде |
|----|-----------|------|--------|------------|
| CR-001 | P0 | 12A | Подтверждён | `MarkRead` не проверяет участника диалога. `ReceiptRepository.MarkRead` делает upsert на любую пару `(message_id, user_id)`. Чужой read может создать receipt и запустить TTL. |
| CR-002 | P0 | 12A | Подтверждён | `RotateSession`: `UPDATE … revoked_at IS NULL` без `RowsAffected`, затем `INSERT` всегда. Комментарий репозитория это прямо описывает. Два параллельных refresh одного токена могут оставить двух активных потомков. |
| CR-003 | P0 | 12A | Конфигурация подтверждена | PWA подключается как `/ws/connect?token=`. `log_format main` пишет `$request`, то есть query попадает в access log. Содержимое реальных логов не проверялось. |
| CR-004 | P1 | 12B | Подтверждён | `SendMessage`: `Create`, `Ensure`, outbox — отдельные вызовы. Ошибка receipt оставляет сообщение. `POST` всегда берёт новый UUID. Outbox при ошибке молча пропускается. |
| CR-005 | P1 | 12B | Подтверждён | `Hub.Send` возвращает true, если соединение зарегистрировано, даже когда все `Write` завершились ошибкой. Тогда push не ставится, а отправителю уходит `message_delivered`. В БД `delivered_at` на этом пути не пишется. |
| CR-006 | P1 | 12B | Подтверждён с поправкой | `read_at` перезаписывается каждым read. TTL стартует отдельным вызовом после read. `ListByDialog` / `GetByID` фильтруют только `deleted_at`, истёкшие строки видны до expirer. Гонки перезаписи `expires_at` нет: `SetExpiresAt` обновляет строку только при `expires_at IS NULL`. |
| CR-007 | P1 | 12B | Подтверждён | Expirer сначала коммитит soft-delete, затем отдельно пишет `ws_event_outbox`. Ручной unsend шлёт WS мимо outbox (это уже в `docs/known-limitations-sprint-10.md`). Сбой enqueue не откатывает удаление. |
| CR-008 | P1 | 13 | Риск подтверждён | `ws_event_outbox.ClaimBatch` без `FOR UPDATE SKIP LOCKED`. `notification_outbox` такой блокировкой уже пользуется. Событие помечается processed и при офлайне. Сейчас поллер один; второй потребитель гонку проявит. |
| CR-009 | P1 | 12A | Подтверждён | `InsecureSkipVerify: true`. JWT проверяется один раз на upgrade, сессия в `auth_sessions` не смотрится. У `Conn.write` нет собственного write deadline. |
| CR-010 | P1 | 12A | Подтверждён | `parseClaims` принимает любой HMAC (`HS256/384/512`), не требует `exp` (`jwt/v5` v5.3.1), не проверяет непустой `user_id`, не задаёт `iss`/`aud`. Подпись без секрета это не обходит: это ужесточение разбора. |
| CR-011 | P1 | 14, окно — 12A | Подтверждён | Токены в Capacitor Preferences. PIN — 4 цифры, verifier — `SHA-256(salt\|\|PIN)`. `rotateSession` и `finishUnlockWithPlainRefresh` сначала пишут plaintext refresh, затем ciphertext. Полное хранилище и WebAuthn — Sprint 14. |
| CR-012 | P1 | 12A | Подтверждён | `handleLogout`: при `enc:v1:` `apiLogout` не вызывается. То же уже записано в `docs/known-limitations-sprint-8.md` §4. |
| CR-013 | P1 | 9 | Подтверждён узко | В `notification_outbox` лежит `preview` до 120 рун plaintext. Web Push на экран шлёт title = username и body = «Новое сообщение»; preview в alert не мапится (`internal/clients/push/webpush.go`). Утечка — строка outbox, dev-log и backup БД. |
| CR-014 | P0 | 12A | Конфигурация подтверждена | `nginx-reloader` монтирует `/var/run/docker.sock`. Это привилегия контейнера, равная доступу к Docker хоста. Факт взлома не установлен. |
| CR-015 | P1 | 12C | Подтверждён | CD делает `git pull origin main`, без SHA успешного CI, health gate и отката образа. |
| CR-016 | P1 | 12C | Конфигурация подтверждена | `postgres`, `main-service`, `auth-proxy`, `notification-worker`, `message-expirer` читают один `../../.env`. |
| CR-017 | P1 | 9 | Уже принято | Soft-delete не стирает `body`. Так зафиксировано в Sprint 10 и в out of scope Sprint 9. Физическое уничтожение Sprint 12 не обещает. |
| CR-018 | P2 | 12C | Подтверждён | Healthcheck worker: `test -f /proc/1/status`. Зависший процесс остаётся healthy. У expirer уже есть проверка `/metrics`. |
| CR-019 | P2 | 13 | Ограничение подтверждено | После reconnect клиент вызывает `loadChatHistory`. Отдельного event cursor нет. Архитектурный план это уже относит к отложенному replay. |
| CR-020 | P2 | 12C | Подтверждён | `task lint` запускает golangci-lint с `--fix`. CI workflow `--fix` не ставит, локальная команда меняет файлы. |
| CR-021 | P2 | 12C | Код подтверждён | `clientIP` берёт только `RemoteAddr`. `X-Forwarded-For` не читается, подделка заголовка лимит сейчас не обходит. За nginx все клиенты делят адрес прокси, то есть одну корзину. |
| CR-022 | P2 | 13 | Код подтверждён | Курсор истории — строго `created_at < $before`, без id. Равные timestamp на границе страницы пропускают строки. Частота совпадений не измерялась. |
| CR-023 | P1 | 12C | В репозитории нет | Скрипта backup/restore и цифр RPO/RTO в git нет. Состояние VPS не проверялось. |
| CR-024 | P2 | 12C | Подтверждён | Workflows: `ci.yml` и `cd.yml`. Job для `mobile/` (typecheck, `pin.test.ts`, build) нет. |

Положительное, что ревью не просит переписывать: слои handlers/services/store, `notification_outbox` с `SKIP LOCKED`, reuse detection на уже отозванном токене, `CountUnread` исключает soft-deleted, push title не равен тексту сообщения.

## 3) Инварианты, которые спринты сохраняют

Срок жизни сообщения задаёт сервер (`chat.message_ttl_seconds`). Отправитель и получатель свой TTL не выбирают. TTL на диалог и персональный TTL вне scope.

- Первое прочтение именно получателем ставит `expires_at = first_read_at + ttl`, где ttl — значение конфигурации на момент этого прочтения. Уже записанный `expires_at` не меняется. Повторный read timestamps не трогает. TTL = 0 таймер не запускает.
- Автор и посторонний read не создают receipt и не запускают TTL.
- Истёкшая или soft-deleted запись не отдаётся клиенту, даже если expirer ещё не проставил `deleted_at`.
- Автор удаляет только своё сообщение, у обоих участников. Soft-delete — логическая недоступность. Purge и шифрование at-rest остаются Sprint 9.
- Повтор отправки и повтор событий не создают вторую строку и не воскрешают удалённое.

Открытые вопросы аудита закрыты этими правилами для планирования. Production TTL и пользовательские данные не меняются.

## 4) Что не входит

- Реализация кода, миграции, правка CI, деплой, push в `main`.
- Индивидуальный TTL, группы, медиа, E2EE, новый брокер.
- Гарантированный replay (Sprint 13), смена хранилища токенов и WebAuthn (Sprint 14).
- Ответы, реакции, индикатор набора. Это продуктовый хвост после 12–14, отдельного чек-листа нет.

## 5) Приёмка этапов

Общие проверки — в чек-листах 12A/12B/12C (SEC, TX, TTL, WS, OPS). Этап закрывается тестом на изолированном PostgreSQL, отчётом с SHA и exit code. `task lint` до появления `lint` без `--fix` (12C) локально меняет файлы: до этого фикса его не использовать как доказательство «чистое дерево». Production-команды не запускать.
