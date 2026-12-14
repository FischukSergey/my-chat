# Sprint 14 Checklist

Источник: `docs/sprint-14-plan.md`.

**Цель спринта:** убрать быстрый PIN verifier и хранение refresh в Preferences там, где платформа даёт изолированное хранилище; добавить passkey для PWA.

**Предусловия:**
- Sprint 12A закрыл окно plaintext refresh (S12A-08) и отзыв сессии при logout.
- Ограничения Sprint 8 прочитаны: `docs/known-limitations-sprint-8.md`.

**Статус:** PLANNED  
**Порядок:** после 12A. Не смешивать с DoD Sprint 9.

---

## 1) Хранилище (CR-011)

- [ ] S14-01. Native refresh лежит в Keychain/Keystore.
- [ ] Для PWA записано, какое API используется, и какой остаточный риск принят, если изоляции нет.
- [ ] Preferences не содержит plaintext refresh.

---

## 2) PIN (CR-011)

- [ ] S14-02. Verifier — медленный KDF, не один SHA-256.
- [ ] Длина секрета или passkey заменяют 4 цифры, либо владелец явно оставил 4 цифры и это записано.
- [ ] PIN на сервер не отправляется.

---

## 3) WebAuthn

- [ ] S14-03. Platform passkey создаётся и разблокирует refresh в PWA.
- [ ] Native Face ID по-прежнему открывает сессию.
- [ ] Нет нового серверного сервиса и нет API проверки PIN.

---

## 4) Закрытие

- [ ] Тесты verifier и отказа при неверном PIN.
- [ ] Known limitations обновлены по факту платформы.
- [ ] Production не изменялся без отдельного разрешения.
