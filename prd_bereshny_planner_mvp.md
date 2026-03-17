# PRD — Бережный planner / reality-aware planning assistant

## 1. Документ
- Версия: v1
- Статус: Draft for implementation
- Основной пользователь MVP: автор продукта + небольшой круг похожих пользователей
- Горизонт MVP: web app, private-first, extensible for future sharing

---

## 2. Product summary

### Рабочее название
Бережный planner

### Product vision
Сервис помогает человеку держать связь между большими целями и ежедневными действиями, не выпадая из реальной жизни. Он показывает весь объём задач, помогает выбрать посильный фокус на день и неделю, поддерживает честную рефлексию без чувства вины и постепенно делает планирование точнее на основе фактического опыта пользователя.

### Positioning
Не “достигатор любой ценой”, а бережный инструмент связи с реальностью и мечтой: помогает двигаться к большим целям маленькими, но регулярными шагами.

### Core differentiators
1. Связь долгосрочных целей с ежедневным планом.
2. Бережная, некарательная логика планирования.
3. Видимость всего объёма задач + выбор реалистичного фокуса.
4. Голосовое взаимодействие для быстрого ввода и рефлексии.
5. Weekly review, ориентированный на присвоение сделанного и коррекцию курса.

---

## 3. Problem statement
Пользователь:
- теряет связь между долгосрочными целями и ежедневными действиями;
- перегружает планы;
- плохо приоритизирует;
- не учитывает реальность дня и недели;
- не видит и не присваивает уже сделанное;
- хочет планировать честнее, мягче и устойчивее.

---

## 4. Goals and non-goals

### Goals for MVP
1. Дать пользователю единое пространство для направлений, целей, проектов, задач и подзадач.
2. Позволить формировать день и неделю из общего списка задач.
3. Показывать главные задачи дня и ближайшие дедлайны.
4. Поддерживать ручной и голосовой ввод новых задач и контекста дня.
5. Собирать дневную и недельную рефлексию, включая голосовую рефлексию с сохранением транскрипта.
6. Показывать weekly review и простую аналитику.
7. Показывать timeline задач по дедлайнам.
8. Поддерживать приоритизацию направлений и целей.
9. Поддерживать приватность по умолчанию и закладывать возможность selective sharing.

### Non-goals for MVP
1. Сложный AI-коучинг и полноценное автоматическое перепланирование.
2. Хранение аудио голосовых сообщений.
3. Продвинутая интерактивная mind map.
4. Автоматическое разбиение цели на шаги как зрелая AI-функция.
5. Детальная оценка задач по времени, энергии и сложности.
6. Mobile native apps.

---

## 5. Target users

### Primary user
Креативный или самостоятельный knowledge worker / founder / parent / artist, которому важны:
- несколько жизненных направлений одновременно;
- гибкое планирование;
- возможность учитывать живую реальность;
- мягкая продуктивность вместо жесткой дисциплинарной модели.

### Early adopter profile
- ведёт несколько проектов одновременно;
- часто живёт в режиме конкурирующих приоритетов;
- любит визуальную структуру и смысловые связи;
- перегружает планы;
- хочет видеть прогресс, а не только незавершённость.

---

## 6. Product principles
1. **Продукт не требует оправданий.** Он помогает замечать реальность, а не стыдить.
2. **Пользователь видит весь объём задач.** День формируется из целого, а не из пустоты.
3. **Фокус выбирается посильно.** Важнее устойчивое движение, чем идеальный план.
4. **Сделанное должно присваиваться.** Weekly review — не про вину, а про замечание движения.
5. **Реальность дня важна.** Контекст можно быстро внести вручную или голосом.
6. **Voice is first-class input.** Голос нужен для скорости, рефлексии и естественности взаимодействия.
7. **Private-first, share-capable.** По умолчанию всё приватно, но архитектура допускает выборочное шаринг-взаимодействие.

---

## 7. Scope: MVP features

### Included in MVP
- регистрация и личный кабинет;
- логин по email/password;
- Google login;
- reset password;
- направления, цели, проекты, задачи, подзадачи;
- список задач с группировкой по направлениям;
- переключение представления по направлениям / по проектам;
- daily planning;
- weekly planning;
- mark task done;
- история выполненных задач;
- приоритизация направлений и целей;
- дедлайны;
- reminders inside app + Telegram reminders;
- timeline задач по дедлайнам;
- упрощённая mind map;
- голосовой ввод:
  - добавление задач;
  - фиксация входящего;
  - сообщение об изменившихся обстоятельствах;
  - дневная и недельная голосовая рефлексия;
- сохранение только транскриптов;
- daily reflection;
- weekly review;
- простая аналитика продуктивности;
- selective sharing foundation.

### Excluded from MVP / Phase 2+
- хранение аудио;
- полноценный voice reply ассистента;
- зрелое автоматическое AI-планирование;
- сложное авто-декомпозирование задач;
- advanced recurring task engine;
- mobile native;
- collaboration / family mode.

---

## 8. Information architecture / Main screens
1. **Home / Сегодня**
2. **Общее пространство задач**
3. **Mind map**
4. **Timeline / дедлайны**
5. **Weekly review**
6. **Профиль / настройки**

---

## 9. User flows

### 9.1. Onboarding & auth
1. User signs up with email/password or Google.
2. User confirms email if required.
3. User creates profile basics: name, language, timezone.
4. User creates first life areas (направления).
5. User optionally sets priority / color / attention weight per area.
6. User lands in Home.

### 9.2. Build long-term structure
1. User creates areas.
2. Inside area, user creates goals.
3. Inside goal, user creates projects.
4. Inside project, user creates tasks and subtasks.
5. User may assign priority and deadline.
6. User may browse structure in list or simplified mind map.

### 9.3. Plan the day
1. User opens Home.
2. User sees:
   - main tasks for today;
   - nearest deadlines;
   - quick add / voice input for context of day.
3. User optionally adds day context: energy, constraints, family nuance, changed schedule.
4. User selects tasks from general list into today plan.
5. User can optionally click “Предложить план” for assisted suggestion.
6. User proceeds through day and marks tasks done manually.
7. User can add incoming tasks by voice or text.

### 9.4. During the day: voice input
1. User taps microphone.
2. User dictates task / incoming item / context change.
3. System transcribes.
4. System shows parsed result before save.
5. User confirms or edits.
6. Item is saved to appropriate entity (task, note, day-context note, reflection draft).

### 9.5. End-of-day reflection
1. User opens evening reflection or receives reminder.
2. User can respond via free-form voice/text or optional prompts.
3. Prompts may include:
   - что получилось;
   - что не получилось;
   - почему;
   - что перенести;
   - что отменить;
   - что было важным, хотя не стояло в плане.
4. System saves reflection transcript.
5. Unfinished tasks remain visible and are offered for carry-over.

### 9.6. Weekly review
1. User opens weekly review at week end or by reminder.
2. System displays:
   - completed tasks by area;
   - progress by area;
   - tasks done outside plan;
   - timeline of deadlines;
   - summary analytics.
3. User records free-form voice reflection.
4. User optionally opens hidden section with moved tasks.
5. User forms next week manually from general list and/or from proposed carry-over.

### 9.7. Timeline view
1. User opens timeline.
2. System shows tasks with deadlines ordered in time.
3. User filters by area / project / priority.
4. User opens task details or edits deadline.

### 9.8. Selective sharing (foundation only)
1. Entity defaults to private.
2. User may later toggle share visibility on supported entities.
3. MVP only stores share metadata; full collaboration UI can come later.

---

## 10. Functional requirements

### FR-1. Authentication
- Support email/password signup and login.
- Support Google OAuth login.
- Support reset password.
- Magic link is **not required in MVP** to reduce auth complexity because email/password + Google already covers primary paths.

### FR-2. Profile
- Store user profile and preferences.
- Profile contains name, email, timezone, language, directions/life areas preferences, reminder preferences.

### FR-3. Directions / Areas
- User can create, edit, archive areas.
- Area fields include title, color, priority, attention weight, active flag.

### FR-4. Goals
- User can create, edit, archive goals under areas.
- Goal can have priority and optional deadline.

### FR-5. Projects
- User can create, edit, archive projects under goals.
- Project can have priority and optional deadline.

### FR-6. Tasks & subtasks
- User can create, edit, delete/archive, mark complete, reopen tasks.
- Task can belong to project.
- Task can have subtasks.
- User can assign deadline and priority.
- User can assign task status.
- MVP supports a primary parent path; multi-association is deferred. To preserve future extensibility, relation tables can be added later.

### FR-7. General task space
- Show tasks grouped by area by default.
- Allow switching grouping to project.
- Allow filtering and sorting.

### FR-8. Daily planning
- User can select tasks from general pool into today plan.
- User can optionally add quick contextual notes for the day.
- Home screen shows main tasks and nearest deadlines.
- Product may later suggest plan; in MVP suggestion can be simple and optional.

### FR-9. Weekly planning / review
- User can review completed tasks by area.
- User can review analytics and record voice/text reflection.
- User can assemble next week manually and optionally using carry-over suggestions.

### FR-10. Timeline
- Show tasks with deadlines on time-based timeline.

### FR-11. Mind map
- Show simplified hierarchy of area → goal → project → task.
- Support view/navigation.
- Inline create/edit is nice-to-have, but MVP requirement is view + open detail + basic create from current node.

### FR-12. Voice input & transcription
- User can dictate:
  - new task;
  - incoming item;
  - changed circumstances;
  - daily reflection;
  - weekly reflection.
- App stores transcript only.
- User confirms parsed result before save.

### FR-13. Reflections
- Support free-form reflection.
- Support optional prompt-based reflection.
- Prompts are not mandatory.

### FR-14. Reminders
- Reminders available in-app and via Telegram.
- Reminder types for MVP:
  - daily planning reminder;
  - evening reflection reminder;
  - weekly review reminder;
  - task deadline reminder.

### FR-15. Productivity analytics
- Show simple analytics:
  - number of completed tasks;
  - progress by area;
  - tasks completed outside plan;
  - goals/projects with recent activity summary.

### FR-16. Privacy & sharing metadata
- All data private by default.
- Entities can store visibility state for future sharing.
- No public browsing or multi-user collaboration in MVP.

---

## 11. Non-functional requirements
1. Responsive web app for desktop-first, usable on mobile web.
2. Clear, minimal UI inspired by Notion-level simplicity.
3. Secure auth and user-scoped data isolation.
4. No audio retention for voice notes.
5. Fast task operations: p95 under 500 ms for standard CRUD on normal datasets.
6. E2E tested with Playwright.
7. Accessible enough for keyboard navigation on core flows.
8. Data persistence must survive refresh/relogin.

---

## 12. Data model (conceptual)

### Core hierarchy
User → Area → Goal → Project → Task → Subtask

### Additional supporting entities
- DailyPlan
- DailyPlanItem
- WeeklyReview
- Reflection
- Reminder
- TimelineView is derived, not stored as separate entity
- VoiceTranscript
- ShareSettings
- TelegramNotificationChannel

---

## 13. Data contracts and schemas

### 13.1. Entity: User
```json
{
  "id": "uuid",
  "email": "string",
  "password_hash": "string | null",
  "auth_provider": "enum[email,google]",
  "name": "string",
  "timezone": "string",
  "language": "string",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.2. Entity: UserSettings
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "default_view": "enum[home,tasks,mindmap,timeline]",
  "daily_reminder_enabled": true,
  "evening_reflection_enabled": true,
  "weekly_review_enabled": true,
  "telegram_reminders_enabled": false,
  "telegram_chat_id": "string | null",
  "sharing_enabled": false,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.3. Entity: Area
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "title": "string",
  "color": "string",
  "priority": "enum[low,medium,high]",
  "attention_weight": 30,
  "is_active": true,
  "visibility": "enum[private,shared]",
  "created_at": "datetime",
  "updated_at": "datetime",
  "archived_at": "datetime | null"
}
```

### 13.4. Entity: Goal
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "area_id": "uuid",
  "title": "string",
  "description": "string | null",
  "priority": "enum[low,medium,high]",
  "importance": "enum[must,should,could]",
  "deadline_at": "datetime | null",
  "status": "enum[active,paused,done,archived]",
  "visibility": "enum[private,shared]",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.5. Entity: Project
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "goal_id": "uuid",
  "title": "string",
  "description": "string | null",
  "priority": "enum[low,medium,high]",
  "importance": "enum[must,should,could]",
  "deadline_at": "datetime | null",
  "status": "enum[active,paused,done,archived]",
  "visibility": "enum[private,shared]",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.6. Entity: Task
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "project_id": "uuid | null",
  "parent_task_id": "uuid | null",
  "title": "string",
  "description": "string | null",
  "priority": "enum[low,medium,high]",
  "importance": "enum[must,should,could]",
  "deadline_at": "datetime | null",
  "status": "enum[backlog,planned,in_progress,done,canceled,moved,blocked]",
  "completed_at": "datetime | null",
  "source": "enum[manual,voice,carry_over,system]",
  "visibility": "enum[private,shared]",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.7. Entity: DailyPlan
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "date": "date",
  "context_note": "string | null",
  "main_focus_count": 3,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 13.8. Entity: DailyPlanItem
```json
{
  "id": "uuid",
  "daily_plan_id": "uuid",
  "task_id": "uuid",
  "is_main": true,
  "sort_order": 1,
  "created_at": "datetime"
}
```

### 13.9. Entity: Reflection
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "kind": "enum[daily,weekly]",
  "related_date": "date | null",
  "related_week_start": "date | null",
  "transcript": "string",
  "input_method": "enum[text,voice]",
  "created_at": "datetime"
}
```

### 13.10. Entity: VoiceTranscript
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "context": "enum[new_task,incoming_item,day_context,daily_reflection,weekly_reflection]",
  "raw_transcript": "string",
  "parsed_payload": {},
  "is_confirmed": false,
  "created_at": "datetime"
}
```

### 13.11. Entity: Reminder
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "kind": "enum[daily_plan,evening_reflection,weekly_review,task_deadline]",
  "channel": "enum[in_app,telegram]",
  "scheduled_for": "datetime",
  "target_entity_type": "enum[task,plan,review,null]",
  "target_entity_id": "uuid | null",
  "status": "enum[pending,sent,failed,canceled]",
  "created_at": "datetime"
}
```

### 13.12. Entity: ShareSettings
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "entity_type": "enum[area,goal,project,task]",
  "entity_id": "uuid",
  "visibility": "enum[private,shared]",
  "share_token": "string | null",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

---

## 14. API / service contracts (internal)

### Auth
- `POST /auth/signup`
- `POST /auth/login`
- `POST /auth/google`
- `POST /auth/reset-password/request`
- `POST /auth/reset-password/confirm`
- `POST /auth/logout`

### Areas / goals / projects / tasks
- `GET /areas`
- `POST /areas`
- `PATCH /areas/:id`
- `GET /goals?area_id=`
- `POST /goals`
- `PATCH /goals/:id`
- `GET /projects?goal_id=`
- `POST /projects`
- `PATCH /projects/:id`
- `GET /tasks?group_by=area|project&status=`
- `POST /tasks`
- `PATCH /tasks/:id`
- `POST /tasks/:id/complete`
- `POST /tasks/:id/reopen`

### Planning
- `GET /daily-plans/:date`
- `POST /daily-plans`
- `PATCH /daily-plans/:id`
- `POST /daily-plans/:id/items`
- `DELETE /daily-plans/:id/items/:itemId`

### Reflections
- `POST /reflections`
- `GET /reflections?kind=daily|weekly`

### Voice
- `POST /voice/transcribe`
- `POST /voice/confirm`

### Reviews / analytics
- `GET /weekly-review?week_start=`
- `GET /analytics/summary?range=week|month`
- `GET /timeline?from=&to=&area_id=&project_id=`

### Reminders
- `GET /reminders`
- `POST /reminders`
- `PATCH /reminders/:id`

### Sharing metadata
- `PATCH /sharing/:entityType/:id`

---

## 15. UX requirements by screen

### 15.1. Home / Сегодня
Must show:
- today’s main tasks;
- nearest deadlines;
- quick add task;
- quick voice input;
- day context input;
- access to build today plan from general list.

### 15.2. General task space
Must support:
- grouping by area;
- optional grouping by project;
- filters by status, deadline, priority;
- add/edit/complete task;
- select tasks into day/week.

### 15.3. Mind map
Must support:
- viewing hierarchy;
- opening node details;
- adding child node from selected node;
- simple navigation/zoom.

### 15.4. Timeline
Must support:
- chronological display of tasks with deadlines;
- click to open task;
- filtering.

### 15.5. Weekly review
Must support:
- completed tasks by area;
- summary analytics;
- what was done outside plan;
- voice reflection capture;
- optional hidden moved-tasks section;
- seed next-week planning.

### 15.6. Profile / settings
Must support:
- auth/account basics;
- timezone/language;
- reminder preferences;
- Telegram reminder connection state;
- privacy/sharing defaults.

---

## 16. Acceptance criteria by feature

### AC-1. Signup/Login
**Given** a new user, **when** they sign up with email/password, **then** account is created and user can log in.

**Given** an existing user, **when** they choose Google login, **then** they are authenticated and land in Home.

**Given** a user forgot password, **when** they request reset, **then** they receive reset flow and can set a new password.

### AC-2. Create area
**Given** an authenticated user, **when** they create an area with title, color, priority, and weight, **then** the area is saved and appears in list and mind map.

### AC-3. Create hierarchy
**Given** an authenticated user, **when** they create goal under area, project under goal, and task under project, **then** hierarchy is persisted and visible in both list and mind map views.

### AC-4. Task CRUD
**Given** a task exists, **when** the user edits title, description, priority, importance, or deadline, **then** changes persist after refresh.

**Given** a task exists, **when** user marks it done, **then** its status becomes done, completed_at is stored, and task appears in completed history and weekly analytics.

### AC-5. Daily plan creation
**Given** tasks exist in backlog, **when** user selects tasks into today plan, **then** selected tasks appear on Home as today tasks.

**Given** a daily plan exists, **when** user adds context note, **then** context persists for that date.

### AC-6. Unfinished tasks / carry-over
**Given** a task planned for today remains incomplete, **when** day ends and user opens next planning session, **then** the task is available for carry-over and remains visible without data loss.

### AC-7. Voice new task
**Given** a user records a voice input for a new task, **when** transcription succeeds, **then** app shows transcript preview and user can confirm/edit before saving.

**Given** user confirms, **when** save completes, **then** task is created with source=voice.

### AC-8. Daily reflection
**Given** a user opens daily reflection, **when** they submit free-form voice or text reflection, **then** transcript is stored as a daily reflection.

**Given** optional prompts are shown, **when** user ignores them and still submits free-form reflection, **then** reflection is accepted.

### AC-9. Weekly review
**Given** a week with completed tasks, **when** user opens weekly review, **then** they see completed tasks grouped by area, summary analytics, and tasks done outside plan.

**Given** moved tasks exist, **when** user does not expand hidden section, **then** they are not prominently shown.

### AC-10. Timeline
**Given** tasks have deadlines, **when** user opens timeline, **then** tasks appear in chronological order and can be filtered.

### AC-11. Mind map
**Given** hierarchy exists, **when** user opens mind map, **then** hierarchy is visible in simplified node-based structure and user can open node details.

### AC-12. Reminders
**Given** reminders are enabled, **when** reminder time arrives, **then** user receives in-app or Telegram reminder according to settings.

### AC-13. Analytics
**Given** task activity exists in a week, **when** user opens review/analytics, **then** they can see completed count and progress by area.

### AC-14. Privacy and share metadata
**Given** a new entity is created, **when** no share action is taken, **then** visibility is private by default.

**Given** user changes visibility on supported entity, **when** action succeeds, **then** share metadata is saved.

---

## 17. Edge cases and acceptance extensions
- Empty state with no areas/goals/tasks must guide user to create first structure.
- Voice transcription failure must show retry/fallback to text.
- Tasks without deadlines must not appear on timeline.
- Deleting/archiving parent entity must not orphan children silently; user must confirm behavior.
- If Telegram is not connected, Telegram reminder option must be disabled with explanation.
- If Google auth fails, fallback login methods remain available.
- Reflections must support long text bodies without truncation.

---

## 18. Test plan

### Test strategy
Use:
- **Unit tests** for domain logic, parsers, helpers, selectors.
- **Integration tests** for DB + API + auth + reminder orchestration.
- **E2E tests with Playwright** for all critical user journeys.

### Mandatory rule for implementation agent
Codex must not move to the next issue until:
1. acceptance criteria for current issue are satisfied;
2. relevant automated tests pass;
3. manual verification notes are checked;
4. no blocking regression remains.

### 18.1. Unit tests
Test:
- hierarchy creation helpers;
- task status transitions;
- carry-over selection logic;
- weekly analytics aggregation;
- timeline sorting;
- transcript parsing and confirmation flow;
- privacy default assignment.

### 18.2. Integration tests
Test:
- signup/login/reset flows;
- Google auth callback handling;
- CRUD for area/goal/project/task;
- daily plan persistence;
- reflection persistence;
- reminder scheduling and delivery record creation;
- visibility metadata persistence.

### 18.3. E2E tests (Playwright)
Critical scenarios:
1. Sign up by email and land on Home.
2. Login by Google mock/stub path.
3. Create area → goal → project → task.
4. Add task to today plan and mark complete.
5. Add voice task using mocked transcription response and confirm save.
6. Submit daily reflection via voice transcript path.
7. Open weekly review and verify grouped completed tasks.
8. Open timeline and verify deadline ordering.
9. Open mind map and navigate to node detail.
10. Configure reminder settings and verify reminder record creation.
11. Verify private-by-default visibility.
12. Change visibility metadata on supported entity.

### 18.4. Manual verification checklist
- UI remains minimal and readable on laptop and phone width.
- Main tasks and deadlines are visible on Home without clutter.
- Weekly review foregrounds progress rather than moved tasks.
- Prompt-based reflection remains optional.
- Telegram reminder settings are understandable.
- No audio is stored anywhere in reflection or transcript workflow.

---

## 19. Suggested implementation architecture

### Recommended stack
- Frontend: Next.js + React + TypeScript
- Styling: Tailwind CSS
- Backend/database/auth: Supabase (Postgres + Auth + Row Level Security + Storage not needed for audio in MVP)
- Voice transcription: external speech-to-text provider behind server route
- Reminder orchestration: server jobs / cron + Telegram bot integration
- E2E testing: Playwright
- Unit/integration: Vitest + Testing Library + API test runner

### Why this stack
- Fast for Codex to iterate.
- Strong auth and data model support.
- Easy private-by-default user scoping with RLS.
- Easy web deployment and admin simplicity.

---

## 20. Security and privacy requirements
1. Every query must be user-scoped.
2. RLS or equivalent user access isolation is mandatory.
3. No audio file storage in MVP.
4. Password reset must be token-based and expiring.
5. Share links, if later enabled, must use opaque tokens.
6. Logs must not expose reflection content in plaintext where avoidable.

---

## 21. Metrics of success for MVP
1. User can create life structure and use it without confusion.
2. User can form a day from general task pool in under 3 minutes.
3. User can complete daily reflection in under 2 minutes with voice.
4. Weekly review helps user visibly notice completed work.
5. At least one week of use feels more honest and more grounded than ordinary to-do apps.

### Suggested product metrics
- D7 retention among pilot users
- % days with a created daily plan
- % days with reflection submitted
- weekly review completion rate
- avg tasks completed per active week
- share of tasks completed outside plan

---

## 22. MVP backlog / GitHub issues

### Epic 1 — Foundation & auth
**Issue 1.1** Project bootstrap
- Set up Next.js, TypeScript, Tailwind, linting, formatting, test harness.
- Verification: app boots, test runner passes smoke tests.

**Issue 1.2** Database schema and migrations
- Create tables for all MVP entities.
- Add enums, timestamps, foreign keys, indexes.
- Verification: migrations apply cleanly on empty DB and rollback works.

**Issue 1.3** Auth flows
- Email/password signup/login/logout/reset.
- Google login.
- Verification: Playwright auth flow tests pass.

**Issue 1.4** User settings/profile
- Profile page, timezone, language, reminder settings.
- Verification: settings persist after refresh.

### Epic 2 — Core hierarchy
**Issue 2.1** Areas CRUD
- Implement list/create/edit/archive.
- Verification: create/edit/archive tests pass.

**Issue 2.2** Goals CRUD
- Implement create/edit/archive under area.
- Verification: hierarchy integrity preserved.

**Issue 2.3** Projects CRUD
- Implement create/edit/archive under goal.
- Verification: project visible in list/mind map.

**Issue 2.4** Tasks & subtasks CRUD
- Implement create/edit/status/deadline/importance/priority.
- Verification: task state changes persist; done history updates.

### Epic 3 — Task space and daily planning
**Issue 3.1** General task space UI
- Group by area, switch to project, filters.
- Verification: list grouping and filters tested.

**Issue 3.2** Daily plan model and API
- DailyPlan + DailyPlanItems.
- Verification: selected tasks appear on Home.

**Issue 3.3** Home / Today UI
- Main tasks, nearest deadlines, quick add, day context.
- Verification: Home renders correct state from fixtures.

**Issue 3.4** Carry-over handling
- Incomplete tasks available for next planning session.
- Verification: carry-over scenario covered by tests.

### Epic 4 — Reflections and voice
**Issue 4.1** Voice transcript ingestion API
- Mockable transcription endpoint and confirmation flow.
- Verification: confirmed transcripts create correct entities.

**Issue 4.2** Voice task creation
- Convert transcript into task draft and save.
- Verification: E2E with mocked STT passes.

**Issue 4.3** Daily reflection UI and persistence
- Free-form and optional prompt-based reflection.
- Verification: reflection saved by date.

**Issue 4.4** Weekly reflection UI and persistence
- Voice/text weekly reflection.
- Verification: review saves transcript and displays summary section.

### Epic 5 — Weekly review and analytics
**Issue 5.1** Weekly aggregation engine
- Completed tasks by area, outside-plan logic, moved tasks hidden section.
- Verification: aggregation unit tests cover edge cases.

**Issue 5.2** Weekly review UI
- Completed by area, progress, hidden moved section, voice reflection.
- Verification: Playwright weekly flow passes.

**Issue 5.3** Productivity analytics widgets
- Completed count, progress by area.
- Verification: analytics numbers match seeded data.

### Epic 6 — Timeline and mind map
**Issue 6.1** Timeline API and UI
- Chronological view for tasks with deadlines.
- Verification: sorted correctly, filters work.

**Issue 6.2** Simplified mind map view
- Node view with drill-down/open detail/basic add child.
- Verification: hierarchy visible and navigable.

### Epic 7 — Reminders and Telegram
**Issue 7.1** Reminder scheduling model
- In-app reminders for daily/weekly/deadline.
- Verification: reminder records created correctly.

**Issue 7.2** Telegram channel integration
- Connect Telegram reminder delivery path.
- Verification: mocked Telegram send path passes integration tests.

### Epic 8 — Privacy and sharing foundation
**Issue 8.1** Private-by-default enforcement
- All entities default private; user-scoped queries.
- Verification: cross-user access tests fail as expected.

**Issue 8.2** Share metadata
- Add visibility and share settings persistence.
- Verification: visibility toggle updates metadata only.

### Epic 9 — Quality hardening
**Issue 9.1** Accessibility pass on core flows
- Keyboard/tab order, labels, basic semantics.
- Verification: accessibility checks pass on major screens.

**Issue 9.2** Performance and regression suite
- Stabilize Playwright, basic performance smoke.
- Verification: full CI green.

---

## 23. Issue template for Codex
```md
## Goal
[What this issue implements]

## Scope
- ...
- ...

## Acceptance Criteria
- [ ] ...
- [ ] ...

## Implementation Notes
- ...

## Tests Required
- Unit:
- Integration:
- E2E:

## Manual Verification
1. ...
2. ...

## Done Definition
Issue is not done until:
- acceptance criteria pass
- all relevant tests pass
- no blocking bug remains
- screenshots/notes attached if UI changed
```

---

## 24. Execution prompt for Codex
```text
You are implementing this project issue by issue.

Rules:
1. Work strictly sequentially.
2. Do not move to the next issue until the current one fully satisfies its acceptance criteria.
3. For every issue, implement the feature, run relevant tests, and fix failures before stopping.
4. Use Playwright for end-to-end verification of all user-facing flows.
5. Add or update unit/integration tests whenever logic changes.
6. If a UI flow changes, verify it manually and with Playwright.
7. Never mark an issue complete if tests fail, if acceptance criteria are incomplete, or if there is known broken behavior.
8. Prefer simple, robust implementations over premature complexity.
9. Respect the PRD: private-by-default, no audio storage, minimal UI, gentle planning UX.
10. When uncertain, choose the solution that keeps the MVP smaller, clearer, and more testable.

For each issue output:
- what you changed
- what tests you ran
- whether acceptance criteria passed
- any follow-up risks or cleanup items
```

---

## 25. Open questions for v2 (not blocking MVP)
1. Multi-area or multi-project task association.
2. Automated task decomposition.
3. AI-assisted day planning based on reflections.
4. Voice reply from assistant.
5. Recurring tasks/habits.
6. Richer analytics about realistic planning patterns.
7. Shared/family/team modes.
8. More interactive mind map.

---

## 26. Suggested next step
Use this PRD to generate:
1. architecture ADRs;
2. DB schema SQL;
3. issue-by-issue implementation tickets;
4. first Codex run starting from project bootstrap + schema + auth.

