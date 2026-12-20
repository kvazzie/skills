---
name: semantic-diff
description: Write a semantic pseudo-diff — before/after state grouped by project area — when the user asks what changed, after implementing or fixing something for a reader who treats the implementation as a black box, or in a handoff/review summary for someone absent from the before-state. Not for literal git diff output, code review, or changelogs/release notes.
---

# Semantic diff

A **semantic pseudo-diff** describes one change-set as state before and after, grouped by project area. The reader does not read source code — the implementation is a black box — and may not remember what state the project was in before the change. The diff restores that baseline: what the state **was**, what it **is now**, and **in which area** each change happened.

One diff per change-set, in the user's language, scannable in one screen.

## 1. Establish the baseline

Reconstruct the "before" state from authoritative sources only: the originating issue or spec, prior commits and PR descriptions, or the user's own stated expectations.

**Done when:** every `-` line traces to one of those sources. Where the before-state cannot be established, say so explicitly in the diff — or ask the user — instead of filling the gap with invented `-` lines.

## 2. Group by project area

Section headers (`@@ Область @@`) name domain areas of the project — placement, data and authoring, input, outputs, verification, status — with vocabulary following the project itself. Areas a reader would recognise, never modules, classes, or files.

**Done when:** every header names a project area, and no header names a file, module, or class.

## 3. Write outcome lines

Line prefixes are the diff algebra: `-` before / removed, `+` after / added, ` ` (space) for unchanged-but-relevant context the reader needs to locate the change.

Lines describe state and behavior — outcomes, not implementation. Source paths, function names, line numbers, and code mechanics stay out, unless the identifier *is* the user-visible outcome: a repo name, a public command, a URL, an issue number.

**Done when:** a reader who never opens the code can say what the project does differently now.

## 4. Keep every promise visible

Nothing promised may silently vanish. Items that are not done, dropped, or deferred appear as explicit lines — `— НЕ выполнен`, `-> отложенный issue #N`, `убран осознанно: <reason>` — never by omission.

**Done when:** every item from the originating issue or spec is accounted for as done, dropped with a reason, or deferred to a named follow-up.

## 5. Match the evidence and close with status

Claims match evidence actually gathered in the session: checks run, commands executed. Distinguish automated verification from manual checklists inside the lines themselves.

Close with a **status** section: where things stand right now — pushed, open, not merged, needs a decision — so the diff doubles as a state snapshot.

**Done when:** every verification claim names a check that was actually run (or a manual checklist marked as not done), and the status section says where the work stands at this moment.

## Example

Reproduce this shape, not its content:

```diff
@@ #22 «vCards как источник контактов» — что изменилось @@

@@ Размещение @@
- эксперимент в монорепо Lab
+ публичный astro-data-labs/vcard-contacts (~/Dev/vcard-contacts)
+ Lab-репозиторий: только строка+карточка в индексе (PR #27)

@@ Канон и авторинг @@
- JSON-shape коллекции (issue) / jCard-канон (приложение)
+ собственная типизированная Contact-модель (strict Zod)
+ авторинг: JSON-файл на контакт, slug = имя файла
+ jCard — выход, не канон

@@ Вход @@
  .vcf -> коллекция, round-trip без потерь по покрытым полям
- импорт CRM-экспорта (CSV/JSON + маппинг)
+ расширяемый реестр адаптеров (vCard-адаптер поставлен)
+ CardDAV-источник -> отложенный issue #4
+ CRM убран осознанно: формы у каждого CRM свои

@@ Выходы @@
  страница: h-card + tel/mailto/messenger + форма + JSON-LD
+ .vcf per-contact и combined contacts.vcf
+ jCard endpoint, JSON-LD endpoint
+ QR ×3: URL на .vcf / полная vCard / MeCard (ручной)
- xCard, RDF, FOAF в первой версии
+ xCard #1, RDF #2, FOAF #3 — issues в новом репо, не код

@@ Проверка @@
- pnpm check: .vcf round-trip + CRM-фикстура + валидность .vcf
+ pnpm check: round-trip 3.0/4.0 (пустой diff), импорт-адаптеры,
+             QR payloads и плотность по литералам, built artifacts
+ ручной device-checklist (скан iOS/Android, импорт в клиенты) — НЕ выполнен

@@ Статус @@
- #22 открыт, эксперимент не существует
+ репозиторий vcard-contacts на main (2 коммита), pnpm check зелёный
+ PR #27 в Lab открыт, чеки зелёные, не смержен
  #22 не закрыт — отклонения выше ждут ревью maintainer'а
```
