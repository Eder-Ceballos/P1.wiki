## 1. Architecture & Data

### 1.1 Deployment Diagram

![Deployment diagram — FinancEZ MVP (Sprint 3)](https://raw.githubusercontent.com/wiki/Eder-Ceballos/P1/images/deployment.png)

Editable sources (draw.io): [deployment.drawio](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/deployment.drawio) · vector image: [deployment.svg](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/deployment.svg)

**Diagram explanation:**  
The diagram uses UML deployment notation: three-dimensional boxes are nodes or execution environments, note-shaped boxes are deployed artifacts, and the lines are communication paths labelled with their protocol. Reading it from left to right: (1) the **client machine** hosts a **web browser** that runs the **React SPA** artifact (marked *UPDATED* because it now includes the Feedback page); (2) the browser reaches the **Vite dev server** over HTTP on port 5173; (3) Vite forwards every `/api/*` request over HTTP to the **Django + DRF** execution environment on port 8000, which holds the three backend artifacts `app`, `transacciones` and the new `app.ia`; (4) Django reads and writes the **`db.sqlite3`** database through the Django ORM; (5) the **`generar_feedback_semanal` management command** (*NEW*) is a separate process on the same host that uses the ORM to read the data and calls the LLM directly; (6) both Django (`app.ia`) and the management command call the **external LLM provider** (*NEW*, dashed because it is outside our control) over HTTPS, either the Groq API or the OpenAI API. The legend at the bottom left summarises the changes of this sprint: yellow outline = new element, green outline = updated element.

**Description:**  
The system follows a **client-server architecture**. A React single-page application (SPA) runs in the user's browser and talks to a Django REST backend. During development the browser loads the SPA from the Vite dev server (port 5173), which proxies every `/api/*` request to Django (port 8000). Django persists the data in an SQLite file and, for the AI feedback feature, calls an external LLM provider (Groq by default, or OpenAI) over HTTPS.

**Nodes & Technologies:**

| Node | Technology | Version | Purpose |
|------|------------|---------|---------|
| **Client machine / Web browser** | Chrome / Firefox running the React SPA | React 19.3.0, React Router DOM 7.18.4, Axios 1.20.0 | SPA rendering, routing, state management |
| **Frontend dev server** | Vite | 8.3.0 | Serves and bundles the SPA, hot-module replacement, proxies `/api/*` to the backend |
| **Backend (application server)** | Django + Django REST Framework | 6.1.1 / 3.18.1 (Python 3.12+) | REST endpoints, business logic, ORM, name-only login |
| **Database** | SQLite file `db.sqlite3` | SQLite 3, accessed through Python's `sqlite3` module and the Django ORM | Persistent storage (development) |
| **Task runner** | Django management command `generar_feedback_semanal` | — | Batch generation of the weekly AI feedback (run manually or from cron / Task Scheduler) |
| **External AI service** | Groq API (default) / OpenAI API | Groq default model `llama-3.3-70b-versatile`; for OpenAI set `LLM_MODEL` (e.g. `gpt-4o`) | LLM inference for financial feedback |

**Network Connections:**
- Browser → Vite dev server: HTTP, port 5173.
- Vite dev server → Django backend: HTTP, port 8000 (proxy of every `/api/*` request; the browser never calls port 8000 directly).
- Django backend → SQLite: Django ORM, local file.
- Django backend → Groq / OpenAI: HTTPS (`api.groq.com` / `api.openai.com`) using the `requests` library and the `LLM_API_KEY` environment variable.
- Task runner (`manage.py generar_feedback_semanal`) → SQLite through the Django ORM, and → LLM provider over HTTPS. It runs as its own process and does not go through the HTTP API.

**Changes from Previous Sprint:**
- Added the **External AI service** node (Groq / OpenAI) for LLM integration.
- Added the **Task runner** node for the `generar_feedback_semanal` management command.
- Added the **`app.ia`** module to the backend.
- Updated the React SPA: new **Feedback** page (`/feedback`) consuming the `/api/ia/feedback/` endpoints.

---

### 1.2 Component Diagram

![Component diagram — FinancEZ MVP (Sprint 3)](https://raw.githubusercontent.com/wiki/Eder-Ceballos/P1/images/components.png)

Editable sources (draw.io): [components.drawio](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/components.drawio) · vector image: [components.svg](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/components.svg)

**Diagram explanation:**  
The diagram uses UML component notation and is split into two packages. In the **frontend package** (top), `App.jsx` is the composition root and, through solid arrows ("renders / contains"), shows one component per feature: `Sidebar`, `UserSelection`, `AnalyticsDashboard`, `GoalsManager`, the new `Feedback` page, `SubscriptionsManager` and `AccountsManager`. `AccountsManager` in turn composes `TransactionForm`, `TransactionHistory`, `AccountDetailModal` and `TransferModal`; `Sidebar` uses `NotificationToast`, and `AccountDetailModal` uses `SubscriptionsManager` (dashed «use» arrows are code dependencies). All server calls go through `api.js`, which talks to the backend over REST/JSON (`/api/*`); those individual dependency edges are omitted to keep the picture readable, as the note states. In the **backend package** (bottom), `app` and `transacciones` depend on each other at model level, `core` includes both through its URL configuration, the new `app.ia` module uses both apps to build the financial context and reaches the external LLM provider over HTTPS, and the new `generar_feedback_semanal` command uses `app.ia`. The `db.sqlite3` database is accessed through the Django ORM. Yellow markers (*NEW*) and green markers (*UPDATED*) show what changed in this sprint.

**Architectural Overview:**  
The backend is a Django project (`core`) made of three Django apps: `app` (accounts, subscriptions, savings goals, `FeedbackIA` model), `transacciones` (transactions, reports, transfers, login/registration) and `app.ia` (AI feedback). Business rules live in service modules (`TransaccionService`, auto-debit processing, `FeedbackIAService`) and are exposed through DRF views. The `domain/` and `infra/` folders under `transacciones` are reserved for a future DDD layering (entities/repositories) and are intentionally empty in this sprint. The frontend is a React SPA organised by feature components; every component that talks to the server uses the shared Axios instance in `api.js`.

#### Backend Components (Django Apps)

```
┌─────────────────────────────────────────────────────────────────┐
│                        DJANGO PROJECT (core)                     │
├──────────────────┬────────────────────┬────────────────────────┤
│     app/         │   transacciones/   │      app/ia/           │
│  (Accounts,      │  (Transactions,    │   (AI Feedback)        │
│   Goals, Subs)   │   Transfers)       │                        │
└────────┬─────────┴────────┬───────────┴──────────┬─────────────┘
         │                 │                      │
         ▼                 ▼                      ▼
   models (Django ORM)   services   →   views (DRF API layer)
```

| Module | Main elements |
|--------|---------------|
| `app/` | Models `CuentaBancaria`, `Suscripcion`, `MetaAhorro`, `FeedbackIA`; `services.py` → `procesar_autodebitos_suscripciones()`; views for accounts, subscriptions and goals CRUD and auto-debit processing; `signals.py` (triggers AI feedback on new goal / subscription / large expense) |
| `transacciones/` | Model `Transaccion`; `services.py` → `TransaccionService` (`registrar_gasto_con_proteccion_meta()`, `obtener_reporte_financiero()`); views `ListaTransaccionesView`, `DetalleTransaccionView`, `ReporteFinancieroView`, `TransferenciaEntreCuentasView`, `RegistrarUsuarioView`, `LoginUsuarioView`; empty `domain/` and `infra/` |
| `app/ia/` | `LLMClient`, `FeedbackIAService`, prompts; views `ContextoFinancieroView`, `FeedbackIAView`, `FeedbackStatsView` |
| `app/management/commands/` | `generar_feedback_semanal` (`--usuario-id`, `--force`) |
| `core/` | Settings, root URLs, WSGI/ASGI |

#### Frontend Components (React)

```
App.jsx (Router + Global State: usuario, cuentas, suscripciones)
│
├── UserSelection (Login/Register)
├── Sidebar (Navigation + subscription alerts badge)
├── NotificationToast (Auto-debit alerts)
│
├── Pages:
│   ├── Dashboard (/dashboard) → AccountsManager
│   │    ├── TransactionForm
│   │    ├── TransactionHistory
│   │    ├── AccountDetailModal
│   │    └── TransferModal
│   ├── Suscripciones (/suscripciones) → SubscriptionsManager
│   ├── Analytics (/analytics) → AnalyticsDashboard
│   ├── Metas (/metas) → GoalsManager
│   └── Feedback (/feedback) → Feedback (6 tabs: General, Cuentas, Gastos, Metas, Suscripciones, Reportes)
│
└── api.js (Axios instance with baseURL '/api')
```

**Component Descriptions (per module)**  

| Module | Responsibility |
|--------|----------------|
| **app** | Accounts, subscriptions, savings goals, `FeedbackIA` model, auto-debit processing. |
| **transacciones** | Business logic for transactions, reports, transfers and name-only login/registration. |
| **app.ia** | LLM client, feedback generation, prompt handling, token statistics. |
| **generar_feedback_semanal** | Management command that generates the six AI sections for users. |
| **App.jsx** | Routing, global state, composition root. |
| **UserSelection** | Name-only login/registration flow. |
| **Sidebar** | Navigation, shows the subscription-due badge. |
| **AccountsManager** | List/create/edit/delete accounts, show balances (page `/dashboard`). |
| **TransactionForm / TransactionHistory** | Register income and expenses; transaction history with filters. |
| **AccountDetailModal** | Account detail. |
| **TransferModal** | Transfer money between accounts. |
| **SubscriptionsManager** | CRUD subscriptions, upcoming payments, auto-debit processing. |
| **AnalyticsDashboard** | Financial aggregates, recent transactions. |
| **GoalsManager** | CRUD savings goals, allocate/release funds. |
| **Feedback** | Tabbed view of 6 AI-generated sections, per-section regeneration. |
| **NotificationToast** | Transient alerts for auto-debits. |
| **api.js** | Axios instance pointing to `/api`. |

**Component Dependencies:**

*Frontend (taken from the `import` statements of the code):*
- `App.jsx` → `UserSelection`, `Sidebar`, `AccountsManager`, `SubscriptionsManager`, `AnalyticsDashboard`, `GoalsManager`, `Feedback`, `NotificationToast`, `api.js`.
- `AccountsManager` → `TransactionForm`, `TransactionHistory`, `AccountDetailModal`, `TransferModal`, `api.js`.
- `AccountDetailModal` → `SubscriptionsManager` (imports `SERVICES_CATALOG`) and `api.js`.
- `Sidebar` → `NotificationToast` (imports `calcularDiasRestantes`).
- `UserSelection`, `AnalyticsDashboard`, `GoalsManager`, `Feedback`, `SubscriptionsManager`, `TransactionForm`, `TransactionHistory`, `TransferModal` → `api.js`.
- `api.js` → backend REST API (`/api/*`), through the Vite proxy in development.

*Backend (taken from the `import` statements of the code):*
- `app` (views, services) → `transacciones.models.Transaccion`; `transacciones` (models, services) → `app.models` (`CuentaBancaria`, `MetaAhorro`). The two apps therefore depend on each other at model level, a known coupling of the MVP.
- `app.ia` → `app.models`, `transacciones.models` and `TransaccionService` (to build the financial context sent to the LLM) and → the external LLM provider over HTTPS.
- `app.signals` → `app.ia.services.FeedbackIAService` (automatic feedback on new goal / subscription / large expense).
- `generar_feedback_semanal` → `app.ia.services.FeedbackIAService`.
- `core` → root URL configuration that includes `app.urls` (which in turn includes `app.ia.urls`) and `transacciones.urls`.
- `app` and `transacciones` models → `db.sqlite3` through the Django ORM.

**Changes from Previous Sprint:**
- Added the **`app.ia`** module (LLMClient, FeedbackIAService, prompts).
- Added the **Feedback** page with a 6-section tabbed interface.
- Added the **`FeedbackIA`** model for persisted AI responses.
- Added the **management command** for weekly batch generation.
- Frontend: new `Feedback.jsx`; `Sidebar.jsx` updated with Brain icon + badge.

---

### 1.3 Data Model (Relational Database Schema)

![Relational data schema — FinancEZ MVP (Sprint 3)](https://raw.githubusercontent.com/wiki/Eder-Ceballos/P1/images/data-model.png)

Editable sources (draw.io): [data-model.drawio](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/data-model.drawio) · vector image: [data-model.svg](https://github.com/Eder-Ceballos/P1/blob/feature/ia-implementation/docs/diagrams/data-model.svg)

**Diagram explanation:**  
The diagram is a relational schema (RDS) drawn with crow's-foot notation: each box is a table with its columns and types, *PK* marks primary keys, *FK* marks foreign keys, a double bar means "exactly one" and a crow's foot with a circle means "zero or many". The Django `auth_user` table is the root: every other table references it through `usuario_id`, so each user owns many accounts, subscriptions, savings goals, transactions and AI feedback rows. `app_cuentabancaria` (bank account) is the central business table: `app_suscripcion`, `app_metaahorro` and `transacciones_transaccion` each also reference it through `cuenta_id`, so a subscription, a goal or a transaction always belongs to one account. The new `app_feedbackia` table (outlined in yellow) stores the AI feedback per user and section, with a unique constraint on (`usuario_id`, `seccion`) so each of the six sections is overwritten on regeneration. Highlighted rows show the columns added in this sprint (`servicio_preset`, `tope_gasto_mensual`, yellow) and the updated one (`tipo` now accepts `transferencia`, green).

**Current Tables (SQLite):**

| Table | Columns |
|-------|---------|
| `auth_user` (Django auth) | `id` PK, `username`, `first_name`, … |
| `app_cuentabancaria` | `id` PK, `usuario_id` FK→auth_user, `nombre` varchar(100), `tipo` varchar(30), `saldo` decimal(12,2), `tope_gasto_mensual` decimal(12,2), `fecha_creacion` datetime |
| `app_suscripcion` | `id` PK, `usuario_id` FK→auth_user, `cuenta_id` FK→app_cuentabancaria, `nombre` varchar(100), `servicio_preset` varchar(50), `monto` decimal(12,2), `frecuencia` varchar(20), `fecha_proximo_pago` date, `fecha_creacion` datetime |
| `app_metaahorro` | `id` PK, `usuario_id` FK→auth_user, `cuenta_id` FK→app_cuentabancaria, `nombre` varchar(120), `monto_objetivo` decimal(12,2), `monto_actual` decimal(12,2), `fecha_limite` date NULL, `fecha_creacion` datetime |
| `app_feedbackia` | `id` PK, `usuario_id` FK→auth_user, `seccion` varchar(20), `contenido` text, `tokens_usados` integer, `trigger` varchar(20), `creado_en` datetime, `actualizado_en` datetime — `UNIQUE(usuario_id, seccion)` |
| `transacciones_transaccion` | `id` PK, `usuario_id` FK→auth_user, `cuenta_id` FK→app_cuentabancaria, `monto` decimal(12,2), `tipo` varchar(20) (ingreso / gasto / transferencia), `descripcion` varchar(255) NULL, `fecha` datetime |

Allowed values: `tipo` of an account = Ahorros, Corriente, Billetera Digital, Tarjeta de Crédito; `frecuencia` = Mensual, Anual; `seccion` = general, cuentas, gastos, metas, suscripciones, reportes; `trigger` = weekly, new_meta, new_suscripcion, large_gasto, meta_cumplida, manual.

**Key Relationships:**
- `User 1:N CuentaBancaria` (related_name=`cuentas`)
- `User 1:N Suscripcion`, `User 1:N MetaAhorro`
- `CuentaBancaria 1:N Suscripcion` (related_name=`suscripciones`)
- `CuentaBancaria 1:N MetaAhorro` (related_name=`metas_ahorro`)
- `User 1:N Transaccion` (related_name=`transacciones`)
- `CuentaBancaria 1:N Transaccion` (related_name=`transacciones`)
- `User 1:N FeedbackIA` (related_name=`feedbacks_ia`)

**Changes from Previous Sprint:**
- Added the **app_feedbackia** table (6 sections per user, upsert on regeneration).
- Added the **servicio_preset** field to Suscripcion.
- Added **tope_gasto_mensual** to CuentaBancaria.
- Transaccion `tipo` now includes `'transferencia'` (was only ingreso/gasto).

---

---

## 2. Corporate Image

### Logo
<img width="2048" height="732" alt="image" src="https://github.com/user-attachments/assets/54eebca6-1405-4468-9de5-df4f6c622841" />

**Explanation and justification of the logo:**  
The logo presents the project name **FinancEZ**, a play on words that joins *Finance* with *EZ* ("easy"). It states the promise of the product in the name itself: managing personal money (accounts, transactions, subscriptions, savings goals) should be simple. The logo uses the brand palette below (blue as the dominant colour, with green and yellow as supporting colours) so that it matches the interface of the application, as the screenshots show. Blue conveys trust and stability, which are essential in a finance product; green is associated with growth and savings; yellow draws attention to key actions and alerts.

### Slogan
**Organiza hoy, respira mañana** *(English: "Organise today, breathe tomorrow")*

**Explanation and justification of the slogan:**  
The slogan has two parts: *"Organiza hoy"* (the effort the user makes now: registering accounts, subscriptions and goals) and *"respira mañana"* (the benefit: less financial stress later). It summarises the value proposition of FinancEZ: keeping money organised today, with tools such as spending limits, savings-goal protection, upcoming-subscription alerts and AI feedback, gives the user peace of mind and control tomorrow. It is written in Spanish because the target users are Spanish-speaking, it is short and rhythmic so it is easy to remember, and its calm tone matches the soft, trustworthy look of the palette.

### Colour Palette
| Role | Hex | Swatch |
|------|-----|--------|
| Primary | `#0066FF` | ![#0066FF](https://placehold.co/40x16/0066FF/0066FF.png) |
| Secondary | `#00C896` | ![#00C896](https://placehold.co/40x16/00C896/00C896.png) |
| Accent | `#FFB800` | ![#FFB800](https://placehold.co/40x16/FFB800/FFB800.png) |
| Dark Neutral | `#1E1E2F` | ![#1E1E2F](https://placehold.co/40x16/1E1E2F/1E1E2F.png) |
| Light Background | `#F5F7FA` | ![#F5F7FA](https://placehold.co/40x16/F5F7FA/F5F7FA.png) |

### Screenshots

<img width="933" height="802" alt="image" src="https://github.com/user-attachments/assets/7e3ea814-ef89-49c9-bf05-4d6621153f01" />


<img width="1847" height="1042" alt="image" src="https://github.com/user-attachments/assets/6f53b4d0-6914-408b-8f44-b82a2bc6c341" />


<img width="1843" height="831" alt="image" src="https://github.com/user-attachments/assets/b797cd1e-2d12-4155-ad71-bac86e24845a" />


<img width="1828" height="977" alt="image" src="https://github.com/user-attachments/assets/b20d6a63-4f32-48fb-a284-73aef0f3080f" />


---

---

## 3. Repository

- **Repository:** https://github.com/Eder-Ceballos/P1 (development branch `feature/ia-implementation`).
- **`requirements.txt`:** lists every Python library needed before running the backend (Django, Django REST Framework, python-dotenv, requests and their pinned dependencies). It was verified in a clean virtual environment (`pip install -r requirements.txt`, `manage.py check` and migrations run without errors).
- **`README.md`:** explains how to run the program: virtual environment, `pip install -r requirements.txt`, the `.env` variables (`LLM_API_KEY`, `LLM_PROVIDER`, `LLM_MODEL`), `python manage.py migrate`, `python manage.py runserver`, `npm install` / `npm run dev` for the frontend, and the `generar_feedback_semanal` command with its parameters (`--usuario-id`, `--force`). It also documents the REST API, the data models and the frontend pages.
- **Commits per team member:** every member has commits in the repository with descriptive messages (for example `feat:`, `fix:` and `docs:` prefixes): Thomas Bedoya, Eder Ceballos, Nicolás Ortiz and David Guerra. The full list is available in the repository history: https://github.com/Eder-Ceballos/P1/commits/feature/ia-implementation
- **Continuous integration:** a GitHub Actions workflow (`.github/workflows/ci.yml`) runs `manage.py check`, the migration check and the frontend build on every push and pull request.

---

---

## 4. Usability & User Experience Acceptance Test

### 4.1 System Information
- **System Name:** FinancEZ — Personal Finance Manager (build tested: `FinancEZ_beta`)
- **Version:** MVP v1.0
- **Team:** RISTOQUIA
- **Test date:** 2026-10-14

### 4.2 General Objective of the Test
Evaluate how effectively, efficiently, and satisfactorily end users can interact with the system to accomplish core financial management tasks: account management, transaction recording, subscription tracking, savings goals, and AI-powered feedback consumption.

**Objective of this test round:** verify that a user can register correctly, then associate a bank account with a balance, and then link that same account to a recurring subscription.

### 4.3 Scope of Evaluation

**Functionalities / Modules to Evaluate:**
1. **User Onboarding** — Login/Register via name-only flow
2. **Dashboard / Accounts** — View, create, edit, delete bank accounts; see balances
3. **Transactions** — Record income/expense; transfer between accounts; view history with filters
4. **Subscriptions** — Create recurring subscriptions linked to an account; auto-debit processing; upcoming payment alerts
5. **Savings Goals** — Create goals; allocate/release funds; progress tracking
6. **Analytics** — Financial report (income/expense/balance/transfers); recent transactions
7. **AI Feedback** — View 6-section feedback; regenerate per-section or all; token stats

*Modules exercised in this test round:* user registration and login, bank account creation with an initial balance, movement (transaction) recording including the account spending limit, subscription creation linked to an account, the subscription-due notification, and the AI Feedback page.

**Out of Scope:**
- Admin panel (Django admin)
- Scheduled execution of the weekly feedback command (`generar_feedback_semanal` is not evaluated by end users; the AI feedback itself is in scope through the Feedback page)
- LLM prompt engineering / model selection
- Production deployment / HTTPS / PostgreSQL migration
- Multi-currency support
- Bank API integration (open banking)

### 4.4 Input and Output Criteria

**Input Criteria (Prerequisites):**
- Test accounts: new users registered by the participants during the session (an empty starting state), or pre-created users with varied data
- Devices: Desktop browser (Chrome/Firefox latest)
- Network: Local development (http://localhost:5173 → http://localhost:8000). The project has not reached a deployed version yet, so the test was run locally on the beta build.
- Backend running with `LLM_API_KEY` configured for AI feedback
- Pre-seeded data script (or manual setup) for consistent starting state

**Output Criteria (Success Thresholds):**
The expected outcome is that every function shown works correctly when validated by the user.

| Metric | Target |
|--------|--------|
| Task completion rate | ≥ 90% per task |
| Time on task (core flows) | ≤ 2 min for simple, ≤ 5 min for complex |
| Error rate (user-induced) | ≤ 1 per task |
| SUS score | ≥ 68 (acceptable) |
| Likert satisfaction (1–5) | ≥ 4.0 average |

### 4.5 User Profile Definition
- **Type:** End-user / customer of the personal finance manager
- **Age range:** approximately 16–30 years (target audience defined in the test design)
- **Technical skills:** Basic to intermediate (comfortable with web apps, mobile banking); no prior knowledge of the system required
- **Experience with similar systems:** Not required (having used a finance or bank app is helpful but not mandatory)
- **Context of use:** Desktop, home/office environment, single session ~20–30 min

### 4.6 Success Metrics
| Metric | Measurement | Collected in this round |
|--------|-------------|-------------------------|
| Task completion rate | % of tasks (registration, account creation, movement registration, subscription association) completed correctly without assistance | Yes |
| Time on task | Seconds from task start to success/error | No (not timed in this round) |
| Error rate | Count of user errors and system errors found | Yes |
| Attempts | Number of attempts needed to finish the task | Yes |
| SUS score | 10-item questionnaire, 1–5 scale → normalized 0–100 | No (not applied in this round) |
| Likert satisfaction | 5-point scale after each task or demonstrated feature | Yes |

### 4.7 Usability Indicators
| Indicator | Evaluation Method |
|-----------|-------------------|
| Learnability | First-time task completion without instructions |
| Efficiency | Number of attempts and (when timed) time on task |
| Error prevention & recovery | Inline validation, error messages, confirm modals, undo via delete |
| Memorability | Task completion after 10-min break / second session |
| User satisfaction | Likert 1–5 after each task + qualitative observations (SUS planned for the next round) |

### 4.8 Scales and Instruments
- **Likert scale (1–5)** — satisfaction after each task or demonstrated feature (used)
- **Task completion record** — result of each task (successful without help / not achieved), number of attempts and errors, filled in by the evaluator in a shared form (used)
- **Observation notes** — evaluator records hesitation, backtracking, errors, comments and recommendations (used)
- **Think-aloud protocol** — user verbalizes thoughts during tasks (used)
- **System Usability Scale (SUS)** — 10 items, 5-point Likert (designed, not applied in this round)
- **Custom post-task questionnaire** — 5-point Likert per module (ease, clarity, usefulness) (partially applied through the per-task Likert)

### 4.9 Test Procedure Description
1. **Introduction and briefing (≈5 min)** — Explain the purpose and the role of the user as a customer, assure there are no "wrong answers", explain think-aloud.
2. **Explanation of tasks** — The evaluator presents the interface and the scenario, then gives the tasks one at a time:
   - T1: Register / log in with a name (try to log in without registering; try to register two users with the same name)
   - T2: Create a bank account with an initial balance
   - T3: Record an expense and an income (including an expense above the account limit)
   - T4: Create a subscription linked to the account, with its next payment date, and see the notification shown when a subscription is about to expire
   - T5: Create a savings goal and allocate funds
   - T6: View the analytics report
   - T7: Open the Feedback page, read the General section, regenerate the "Gastos" section
3. **Execution of tasks by the user** — The user performs the tasks on the system running locally.
4. **Observation and data collection** — The evaluator records the result of each task, attempts, errors, behaviour and comments.
5. **Post-test questionnaire / interview** — Likert 1–5 per task and open feedback; debrief and thanks to the participant.

### 4.10 Evaluator Role
- Guide the session following the script (define the user's role as a customer and the goal of the test)
- Provide task instructions one at a time
- Observe user behaviour silently; intervene only if the user is clearly lost
- Record metrics and incidents: result, attempts, errors, verbalizations
- Do **not** hint, correct, or explain the UI during tasks

### 4.11 Instructions for the User
> "Perform each task as you would in real life. Think aloud — say what you're looking for, what you expect, any confusion. Report any confusion or difficulty. There are no right or wrong answers; we're testing the system, not you."

### 4.12 Test Execution Results (Minimum Two Users)

Both sessions were run on 2026-10-14 by the evaluator David Guerra, locally on the `FinancEZ_beta` build, because the project has not reached a deployed version yet. Times per task and SUS were not collected in this round.

#### User 1 – Daniel Giraldo Moreno
- **Profile:** University student, end user of the system (customer role).
- **Session:** 2026-10-14, 11:40.
- **Tasks performed:**
  1. **Registration / login (T1).** The login/registration screen was shown. The user tried to log in without registering and verified that login does not happen when no user has been created, and verified that two users cannot be created with the same name.
  2. **Subscription creation (T4).** The user filled in the subscription form, but after submitting nothing happened and the page kept loading. After reloading the page the problem disappeared, but many copies of the same subscription had been created. The team identified the cause as a **proxy error** between the frontend and the backend.
- **Metrics collected:**

| Task | Result | Attempts | Errors | Likert (1–5) |
| :--- | :--- | :---: | :---: | :---: |
| Registration / login | Successful, without help | 1 | 0 | 5 |
| Subscription creation | Not scored in the form; blocking defect observed (form stuck, duplicate records) | — | — | — |

- **Completion rate:** 1 of 1 scored task (100 %).
- **Usability score:** Likert 5 (registration / login). SUS not applied.
- **Questions asked by the user:** none about the login process.
- **Observations and issues:** The user went through the login process without any problem. In the subscription flow the form did not respond (infinite loading) and created duplicated subscriptions. The user recommended making the **error message clearer**; in this case, it should explain that the amount is greater than the value assigned to the account.

---

#### User 2 – Miguel Colorado Castaño
- **Profile:** University student, end user of the system (customer role).
- **Session:** 2026-10-14, 11:45.
- **Tasks performed:**
  1. **Registration (T1).** The user was created successfully.
  2. **Feedback page (T7).** The user opened the Feedback section and clicked **"Generate Now"**. After 20 seconds nothing happened because there was no data (no registered accounts or movements) for the feedback to work with. Task **not achieved**.
  3. **Exploration of accounts and subscriptions (T2, T4).** The user navigated through all the pages and verified that there were no registered accounts in any tab. When trying to register a subscription, the user realised that an account was needed first. The user then created an account successfully and tested whether an expense could exceed the account limit; the system returned a transaction error because the amount was greater than the value assigned to the account.
- **Metrics collected:**

| Task | Result | Attempts | Errors | Likert (1–5) |
| :--- | :--- | :---: | :---: | :---: |
| Registration | Successful (user created) | — | — | — |
| Feedback ("Generate Now") | Not achieved | 2 | 1 | 4 |
| Account creation | Successful | — | — | — |
| Expense above account limit | Blocked by the system with a transaction error (expected rule, unclear message) | — | — | — |

- **Completion rate:** 0 of 1 scored task (0 %); the other tasks were observed but not scored in the form.
- **Usability score:** Likert 4 (Feedback). SUS not applied.
- **Observations and issues:** The user has to create an account before linking subscriptions, and the application gives no hint about it. The Feedback section gives no response when there is nothing to analyse. The error shown when an expense exceeds the account value is not explanatory. Recommendation from the user: **add a message informing that the account must be created first**.

#### Test design record (shared form)
The test design was registered on 2026-10-14 (10:36) by the team. Summary: *objective* — the user registers, associates an account with a balance and then associates that account with a subscription; *scope* — bank account and movement management, user login/registration and recurring subscriptions; *input criteria* — the deployed system (not available yet, so the test ran locally); *output criteria* — all indicated functions are shown and validated as working; *user type* — customer, with basic or medium technology experience, aged roughly 16–30, no previous knowledge needed; *metrics* — success rate per functionality, percentage of tasks completed without assistance (registration, account creation, movement registration, subscription association) and Likert 1–5 after each task; *procedure* — show the interface, register a user, add a new account with its balance, associate it with a subscription and show the notification the app gives when a subscription is about to expire; *evaluator* — may intervene if the user is lost; *user role* — customer, with the goal described above.

<details>
<summary><strong>Earlier pilot sessions (kept for reference — not included in the analysis below)</strong></summary>

##### Pilot participant 1 – Isabela Ortiz
- **Profile:** 28 years, software engineer, daily user of banking apps, high tech comfort.
- **Tasks performed:** T1–T7 all completed.
- **Metrics:**

| Task | Time (s) | Errors | Completed |
| :--- | :--- | :--- | :--- |
| T1 | 114 | 0 | Yes |
| T2 | 38 | 0 | Yes |
| T3 | 46 | 1 (wrong amount format) | Yes |
| T4 | 25 | 0 | Yes |
| T5 | 42 | 0 | Yes |
| T6 | 19 | 0 | Yes |
| T7 | 28 | 0 | Yes |

- **SUS score:** 82.5
- **Likert (1–5) per module:** Onboarding 5, Accounts 4, Transactions 4, Subscriptions 5, Goals 4, Analytics 4, Feedback 5 → **Avg 4.28**
- **Observations:** Experienced a slight hiccup with the decimal input mask on T3 due to regional formatting habits, but quickly adapted. Highly praised the speed of real-time analytics regeneration and the clean dark mode contrast.

---

##### Pilot participant 2 – Jose Alejandro Pulgarin
- **Profile:** 31 years, product manager, moderate tech comfort, uses Mint weekly.
- **Tasks performed:** T1–T7 all completed.
- **Metrics:**

| Task | Time (s) | Errors | Completed |
| :--- | :--- | :--- | :--- |
| T1 | 142 | 0 | Yes |
| T2 | 51 | 1 (selected wrong account type) | Yes |
| T3 | 63 | 1 (hesitation locating dropdown) | Yes |
| T4 | 34 | 0 | Yes |
| T5 | 49 | 1 (date picker format) | Yes |
| T6 | 27 | 0 | Yes |
| T7 | 36 | 0 | Yes |

- **SUS score:** 77.5
- **Likert (1–5) per module:** Onboarding 4, Accounts 4, Transactions 5, Subscriptions 4, Goals 3, Analytics 4, Feedback 4 → **Avg 4.00**
- **Observations:** Stumbled slightly on the date picker locale and found the multi-step goals allocation flow a bit rigid ("could use more inline guidance"). Overall, found the interface intuitive for tracking monthly expenditures compared to legacy tools.

---

**Previous analysis (pilot sessions):**
- **Usability issues observed (from the tables above):**  
  1. Amount input format: Nicolás made one error on T3 (wrong amount format) and noted the amount input mask was confusing; Thomas had no error on this task.  
  2. Date picker: Thomas made one error on T5 (date format) and reported a locale issue (the picker shows MM/DD/YYYY while he expected DD/MM/YYYY); Nicolás had no date errors.  
  3. Goals allocation flow: Thomas rated Goals 3/5 and commented that the flow could be more guided.  
  4. Account type selection: Thomas selected the wrong account type once on T2.
- **Performance differences:** Total task time was 215 s for Nicolás and 252 s for Thomas (Nicolás ~15 % faster). Thomas's slowest tasks were T3 (55 s), T5 (46 s) and T2 (40 s).
- **System strengths:** Both users completed all seven tasks; clean navigation, instant AI feedback regeneration (Feedback rated 5 and 4), clear subscription badge (Subscriptions rated 5 and 4).
- **Critical pain points:** Input format of amounts, date locale, and missing inline guidance on goals.
- **Limitation:** The test was run with only two participants, so these results are indicative and not statistically representative.

**Previous conclusions (pilot sessions):**
- Against the thresholds defined in 4.4, the system **meets** them for the two participants tested: completion 100 % (≥ 90 %), SUS 82.5 and 77.5 (≥ 68), Likert averages 4.28 and 4.00 (≥ 4.0), at most 1 error per task and every task within the 2-min / 5-min limits.
- **Key improvements for next sprint:**
  1. Redesign the amount input with a clear placeholder and automatic currency formatting to prevent regional decimal confusion.
  2. Localise the date picker automatically to match the user's regional locale (DD/MM/YYYY vs. MM/DD/YYYY).
  3. Add a contextual tooltip or inline wizard guidance on the goals allocation screen to smooth out multi-step flows.
  4. Make the account type selector more explicit with distinct iconography and descriptive labels.
  5. Conduct a follow-up validation test with a broader participant group after implementing these fixes to verify stability in SUS and reduction of task friction.

</details>

### 4.13 Results Analysis

Comparison of the two sessions registered on 2026-10-14 (Daniel Giraldo Moreno and Miguel Colorado Castaño):

- **Common usability issues:**
  1. **Unclear or missing error feedback.** Both users ran into an error related to an amount greater than the value assigned to the account, and both asked for a clearer message. In Daniel's session the subscription form simply stayed in a loading state without any message.
  2. **No guidance when the system cannot continue.** Miguel's Feedback request produced no response for 20 seconds, and the Subscriptions page gives no hint that an account must exist first.
  3. **Missing-data states.** Both problems appear when the user starts without data or when a request fails.
- **Differences in performance:** Daniel completed registration/login on the first attempt, without help and with no errors (Likert 5). Miguel did not achieve the Feedback task (2 attempts, 1 error, Likert 4). Daniel's blocking problem was technical (proxy error that left the form loading and created duplicates), while Miguel's problems were about empty states and missing guidance.
- **Strengths of the system:** The registration/login screen is clear (no questions asked, no help needed); the system correctly rejects login without a registered user and duplicated user names; account creation worked; the spending limit rule is enforced (the expense above the account value was blocked); both users gave satisfaction scores of 4 or 5.
- **Critical pain points:** (1) subscription form that does not respond and creates duplicated records; (2) Feedback page that gives no response and no message when there is no data; (3) error messages that do not explain the cause; (4) no indication that an account must be created before a subscription.
- **Limitations:** Only two participants were tested, both locally on the beta build; times per task and SUS were not measured, and several tasks were observed but not scored. The results are indicative and not statistically representative.

### 4.14 Conclusions and Improvement Opportunities

- **Does the system meet usability expectations?** Partially. Against the thresholds of 4.4: Likert satisfaction **met** (scores 5 and 4, average 4.5); error rate ≤ 1 per task **met** (0 and 1 in the scored tasks); task completion ≥ 90 % **not met** (1 of 2 scored tasks, 50 %); time on task and SUS **not evaluated** in this round. The core registration/login flow works well, but the subscription and Feedback flows still have defects.
- **Prioritized recommendations for the next iteration:**

| Priority | Recommendation | Reason |
|----------|----------------|--------|
| High | Fix the proxy/request error in the subscription form; show a timeout or error message; disable the submit button while the request is in flight so duplicates cannot be created | Blocking defect with data duplication (Daniel) |
| High | Show an explicit loading/error state on the Feedback page and an explanatory message when there is no data to analyse ("create an account and register movements first") | Task not achieved (Miguel) |
| High | Replace generic errors with a clear message when an expense exceeds the account limit/balance, stating the amount and the limit | Requested by both users |
| Medium | On the Subscriptions page, when the user has no accounts, show a message with a button to create one first | Prerequisite not obvious (Miguel) |
| Medium | Run the next test on a deployed build, with timing per task, the SUS questionnaire and more participants (at least five), to verify the fixes | Metrics missing in this round and small sample |
| Low | Keep the improvement ideas from the pilot sessions (amount input format, date locale, goals allocation guidance, account-type selector) in the backlog | Reported in the earlier sessions |

---

## 5. Project Management

### 5.1 Backlog (Current Sprint Features)

| ID | User Story | Acceptance Criteria | Status | Responsible |
|----|------------|---------------------|--------|-------------|
| US-01 | Register/Login by name | User enters name → creates/gets user → redirected to dashboard | Done | **Nicolás Ortiz** |
| US-02 | CRUD Bank Accounts | Create/edit/delete accounts with type, balance, monthly cap | Done | **Thomas Bedoya** |
| US-03 | Record Transactions | Income/Expense/Transfer with account, amount, description | Done | **Nicolás Ortiz** |
| US-04 | Goal Protection on Expense | Expense > free balance → auto-deduct from goals + alert | Done | **Thomas Bedoya** |
| US-05 | Subscriptions Auto-Debit | Due subscriptions are processed by the auto-debit endpoint (`/api/suscripciones/procesar-autodebitos/`) → creates expense tx | Done | **Nicolás Ortiz** |
| US-06 | Savings Goals CRUD | Create goals linked to account; allocate/release funds | Done | **Thomas Bedoya** |
| US-07 | Financial Reports | Aggregate income/expense/transfer; recent transactions list | Done | **Nicolás Ortiz** |
| US-08 | AI Feedback (6 sections) | Generate/read per-section feedback via LLM; token tracking | Done | **Thomas Bedoya** |
| US-09 | Weekly Feedback Command | `generar_feedback_semanal` processes all active users | Done | **Nicolás Ortiz** |
| US-10 | Subscription Alerts | Sidebar badge + toast for payments due in ≤7 days | Done | **Thomas Bedoya** |

### 5.2 Weekly Meetings  

**Meeting 1 – 2026‑09‑02**  
<img width="1082" height="647" alt="image" src="https://github.com/user-attachments/assets/b0aaf381-90a0-4ad6-b6cb-ab4b8c7c5159" />
- **Nicolás Ortiz:** Worked on basic login session for functionality.  
- **Thomas Bedoya:** Will fix bugs appearing on login page.  
- **Blockers:** New bugs on login page; DB inconsistencies.

**Team answers – Week 1 (Continue / Start / Stop):**
- **Nicolás Ortiz**
  - *Continue:* Work collaboratively on the login functionality.
  - *Start:* Document bugs as soon as they appear.
  - *Stop:* Making changes without checking database consistency.
- **Thomas Bedoya**
  - *Continue:* Test the login session regularly.
  - *Start:* Keep a list of known bugs and their priorities.
  - *Stop:* Fixing bugs without identifying their root causes.
- **Eder Ceballos**
  - *Continue:* Communicate progress with the team.
  - *Start:* Coordinate backend and frontend development.
  - *Stop:* Leaving login errors without proper documentation.
- **David Guerra**
  - *Continue:* Focus on building the basic login functionality.
  - *Start:* Review database structures early.
  - *Stop:* Assuming the database contains consistent data.

**Meeting 2 – 2026‑09‑09**  
<img width="1085" height="632" alt="image" src="https://github.com/user-attachments/assets/dcd25976-05e8-42b6-816a-1af55af30bda" />
- **Nicolás Ortiz:** Login page completed.  
- **Thomas Bedoya:** Deciding AI implementation approach (chatbot vs feedback).  
- **Blockers:** Understanding DB inconsistencies.

**Team answers – Week 2 (Continue / Start / Stop):**
- **Nicolás Ortiz**
  - *Continue:* Maintain the completed login functionality.
  - *Start:* Compare chatbot and AI feedback approaches.
  - *Stop:* Delaying database issue investigation.
- **Thomas Bedoya**
  - *Continue:* Test the login page after changes.
  - *Start:* Define clear criteria for selecting the AI approach.
  - *Stop:* Making technical decisions without evaluating alternatives.
- **Eder Ceballos**
  - *Continue:* Collaborate on the AI implementation plan.
  - *Start:* Research possible AI integration methods.
  - *Stop:* Ignoring database problems while planning new features.
- **David Guerra**
  - *Continue:* Track progress and communicate blockers.
  - *Start:* Document the advantages of AI feedback versus a chatbot.
  - *Stop:* Postponing technical decisions without a clear deadline.

**Meeting 3 – 2026‑09‑16**  
<img width="1083" height="635" alt="image" src="https://github.com/user-attachments/assets/fd179a4c-1d3e-441a-8548-d19854f875ea" />
- **Nicolás Ortiz:** Agreed with teacher on AI feedback approach.  
- **Thomas Bedoya:** Starting AI structure development.  
- **Blockers:** None.

**Team answers – Week 3 (Continue / Start / Stop):**
- **Nicolás Ortiz**
  - *Continue:* Follow the agreed AI feedback approach.
  - *Start:* Define the structure of the feedback module.
  - *Stop:* Revisiting decisions that the team has already agreed on.
- **Thomas Bedoya**
  - *Continue:* Coordinate development tasks with the team.
  - *Start:* Test each AI component during development.
  - *Stop:* Waiting until the end to validate functionality.
- **Eder Ceballos**
  - *Continue:* Develop the AI structure according to the project goals.
  - *Start:* Plan how user data will be integrated into AI feedback.
  - *Stop:* Developing components without defining their inputs and outputs.
- **David Guerra**
  - *Continue:* Apply the teacher's feedback to guide development.
  - *Start:* Define clear milestones for AI implementation.
  - *Stop:* Leaving integration requirements undefined.

**Meeting 4 – 2026‑09‑23**  
<img width="1100" height="639" alt="image" src="https://github.com/user-attachments/assets/418ecc42-478e-4f0d-b892-eb00b4e48863" />
- **Nicolás Ortiz:** Completed AI feedback implementation.  
- **Thomas Bedoya:** Refining AI frontend UI.  
- **Blockers:** Making LLM consume user data for personalised feedback.

**Team answers – Week 4 (Continue / Start / Stop):**
- **Nicolás Ortiz**
  - *Continue:* Improve the AI feedback functionality.
  - *Start:* Test feedback personalization with different user data.
  - *Stop:* Treating generic AI responses as fully personalized feedback.
- **Thomas Bedoya**
  - *Continue:* Refine the frontend UI for a better user experience.
  - *Start:* Validate frontend integration with the AI service.
  - *Stop:* Making UI changes without testing the complete workflow.
- **Eder Ceballos**
  - *Continue:* Maintain collaboration between frontend and backend development.
  - *Start:* Verify that the LLM receives the correct user information.
  - *Stop:* Testing AI responses without checking the input data.
- **David Guerra**
  - *Continue:* Focus on completing and improving the AI feedback feature.
  - *Start:* Define data requirements for generating personalized feedback.
  - *Stop:* Delaying integration testing until the end of development.

**Product Owner Sync (2026‑09‑30)** – Discussed MVP scope, approved AI feedback direction, set demo date.

**Project Manager Follow‑up (2026‑10‑07)** – Reviewed sprint velocity, confirmed backlog priorities for next sprint.

### 5.3 Retrospective  

- **Continue:**  
  - Daily stand‑ups kept short and focused.  
  - Pair programming on critical backend services.  
  - Automated CI pipeline catching regressions early.  

- **Start:**  
  - Write unit tests for each new service before merging.  
  - Adopt a shared component library (Storybook) for UI consistency.  
  - Schedule a dedicated “bug‑bash” day each sprint.  

- **Stop:**  
  - Direct commits to `main` without PR review.  
  - Manual DB migrations on production‑like environments.  
  - Leaving TODO comments in shipped code.

---

## 6. Sprint Review  

**Pitch (delivered by Nicolás Ortiz):**  
> “FinancEZ now offers a complete personal‑finance workspace: instant onboarding, multi‑account dashboard, transaction & subscription tracking, savings‑goal protection, analytical reports, and AI‑driven feedback—all behind a clean, brand‑consistent UI.”

**Demo (by team members):**  
1. **Login & onboarding** (Nicolás) – name‑only flow, instant dashboard.  
2. **Account & transaction management** (Thomas) – create account, record income/expense, transfer.  
3. **Subscription auto‑debit & alerts** (Nicolás) – add subscription, show badge & toast.  
4. **Savings goals with protection** (Thomas) – create goal, allocate funds, expense triggers protection.  
5. **Analytics report** (Nicolás) – aggregated view, recent transactions.  
6. **AI Feedback page** (Thomas) – six tabs, per‑section regeneration, token usage display.  

**High‑value requirements delivered this sprint:** US‑01 through US‑10 (core MVP).  

**Feedback from Product Owner:** Positive on AI feedback usefulness; requested bulk‑action toolbar for transactions and keyboard shortcuts for board navigation – added to next sprint backlog.

---

*End of Wiki_03 — MVP Deliverable 3*
