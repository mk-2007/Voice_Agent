<div align="center">

# 🩺 Serenity Medical Clinic — AI Voice Receptionist

**A voice agent that answers patient calls, checks doctor availability, and books, cancels, and reschedules appointments in Pakistan Standard Time.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-Realtime%20Voice-1F1F1F)
![Deepgram](https://img.shields.io/badge/Deepgram-STT%20%2B%20TTS-13EF93)
![React](https://img.shields.io/badge/React-Voice%20Client-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)
![Timezone](https://img.shields.io/badge/Timezone-Asia%2FKarachi%20(PKT)-blue)

</div>

---

## 📑 Contents

1. [Overview](#-overview)
2. [Architecture](#-architecture)
3. [How a call works](#-how-a-call-works)
4. [Appointment lifecycle](#-appointment-lifecycle)
5. [Tech stack](#-tech-stack)
6. [Deployment status](#-deployment-status)
7. [Pakistan time and clinic setup](#-pakistan-time-and-clinic-setup)
8. [Repository layout](#-repository-layout)
9. [Quick start](#-quick-start)
10. [Configuration](#-configuration)
11. [Testing and evaluation](#-testing-and-evaluation)
12. [Project status](#-project-status)
13. [Known limitations and release blockers](#-known-limitations-and-release-blockers)

---

## 🎯 Overview

This project is the administrative front desk for **Serenity Medical Clinic**. A patient speaks to the agent in a browser call. The agent listens, understands the request, and handles the routine front-desk work so staff do not have to.

| Capability | What the agent does |
|---|---|
| ❓ Clinic questions | Answers general administrative questions about the clinic |
| 📅 Availability | Looks up open slots for a doctor |
| ✅ Booking | Books an appointment and confirms the details back to the patient |
| ❌ Cancellation | Cancels an existing appointment |
| 🔁 Rescheduling | Moves an appointment to a new slot |
| 🛡️ Guardrails | Stays administrative and does not give medical advice |

**Speech stack:** [Deepgram](https://deepgram.com) handles both speech-to-text (STT) and text-to-speech (TTS).

**Time zone:** every date and time is resolved in **Asia/Karachi (PKT, UTC+5)**.

**Hosting:** the backend and agent run in the cloud. The React client is not deployed yet and runs locally.

> One deterministic appointment service and one set of safety guardrails sit behind both the LiveKit voice worker and the FastAPI API, so booking behavior is identical whichever door a request comes through.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    P(["🧑 Patient<br/>browser call"]) <-->|"audio"| FE["⚛️ React voice client"]
    FE -->|"token request"| API["⚡ FastAPI service"]
    API -->|"LiveKit token +<br/>agent dispatch"| LK{{"🎙️ LiveKit room"}}
    FE <-->|"realtime audio"| LK
    LK <--> AG

    subgraph AG["🤖 Agent worker"]
        direction TB
        STT["Deepgram STT"] --> CM["ConversationManager"]
        CM <--> LLM["LLM provider"]
        CM --> TTS["Deepgram TTS"]
        CM --> GR["🛡️ Safety guardrails"]
    end

    CM --> SVC["📅 Appointment service"]
    API --> SVC
    SVC --> DB[("🐘 PostgreSQL")]
    SVC -.->|"sandbox mode"| GC["📆 Google Calendar adapter"]
```

**Reading the diagram**

- The **React client** gets a LiveKit token from the **FastAPI service**, which also dispatches the agent into the room.
- Audio flows through **LiveKit**. The **agent worker** transcribes it with Deepgram, decides what to do, and speaks the reply with Deepgram.
- Every booking action goes through the **appointment service**, the only component that writes to **PostgreSQL**.
- The **Google Calendar adapter** runs in sandbox mode until real credentials are verified.

---

## 📞 How a call works

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant UI as React client
    participant API as FastAPI
    participant LK as LiveKit
    participant Agent as Agent worker
    participant DG as Deepgram
    participant Svc as Appointment service
    participant DB as PostgreSQL

    Patient->>UI: Start call
    UI->>API: Request token
    API->>LK: Create token, dispatch agent
    API-->>UI: Token
    UI->>LK: Join room
    LK->>Agent: Agent joins room
    Agent->>DG: Greeting text (TTS)
    DG-->>Patient: Spoken greeting
    Patient->>DG: "I need a slot with a doctor tomorrow" (STT)
    DG-->>Agent: Transcript
    Agent->>Svc: Check availability (Asia/Karachi)
    Svc->>DB: Query free slots
    DB-->>Svc: Slots
    Svc-->>Agent: Available times
    Agent->>DG: Offer times (TTS)
    DG-->>Patient: Spoken options
    Patient->>Agent: Confirms a slot
    Agent->>Svc: Book appointment
    Svc->>DB: Insert appointment
    Agent->>DG: Confirmation (TTS)
    DG-->>Patient: Spoken confirmation
```

---

## 🔄 Appointment lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested: Patient asks for a slot
    Requested --> SlotsOffered: Availability checked
    SlotsOffered --> Booked: Patient confirms a slot
    SlotsOffered --> [*]: Patient hangs up
    Booked --> Rescheduled: Patient picks a new slot
    Rescheduled --> Booked: New slot confirmed
    Booked --> Cancelled: Patient cancels
    Rescheduled --> Cancelled: Patient cancels
    Cancelled --> [*]
```

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| 🗣️ Speech-to-text | Deepgram |
| 🔊 Text-to-speech | Deepgram |
| 🎙️ Realtime voice | LiveKit (agent worker and room transport) |
| ⚡ Backend API | FastAPI, Uvicorn, SQLAlchemy |
| 🗄️ Database | PostgreSQL |
| ⚛️ Frontend | React voice client and evaluation dashboard |
| 📆 Calendar | Google Calendar adapter (sandbox by default) |
| 🧪 Testing | pytest, simulated evaluation scenarios |
| 📦 Deployment | Docker, Docker Compose |

---

## ☁️ Deployment status

| Component | Where it runs | Status |
|---|---|---|
| ⚡ FastAPI service | ☁️ Cloud | Deployed |
| 🤖 Agent worker | ☁️ Cloud | Deployed |
| 🐘 PostgreSQL | ☁️ Cloud | Deployed |
| ⚛️ React voice client and dashboard | 💻 Local machine | **Not deployed yet** |

```mermaid
flowchart LR
    subgraph LOCAL["💻 Local machine"]
        FE["⚛️ React voice client<br/>npm run dev"]
    end

    subgraph CLOUD["☁️ Cloud"]
        API["⚡ FastAPI service"]
        AG["🤖 Agent worker"]
        DB[("🐘 PostgreSQL")]
        API --> DB
        AG --> API
    end

    LK{{"🎙️ LiveKit"}}
    DG["🗣️ Deepgram<br/>STT + TTS"]

    FE -->|"token request"| API
    FE <-->|"audio"| LK
    LK <--> AG
    AG <--> DG
```

The browser client you open during development talks to the cloud API, so a call works end to end without deploying the frontend. Hosting the React app is the remaining step before anyone other than you can try the agent from a link.

---

## 🕒 Pakistan time and clinic setup

| Setting | Value |
|---|---|
| Clinic | Serenity Medical Clinic |
| Time zone | `Asia/Karachi` (PKT, UTC+5) |
| Daylight saving | None. Pakistan does not observe it, so offsets never shift mid-year |

All availability lookups, bookings, reschedules, and calendar events are resolved in `Asia/Karachi`. Set the time zone in `.env` (see [Configuration](#-configuration)) and keep the database, the agent worker, and the calendar adapter on the same value so a patient who hears "4 PM" always gets a 4 PM appointment.

---

## 📂 Repository layout

```text
Voice_Agent/
├── backend/              FastAPI service, appointment service, LiveKit agent worker
├── config/               Application and clinic configuration
├── evaluation/           Simulated scenarios and evaluation runner
├── frontend/             React voice client and evaluation dashboard
├── tests/                pytest suite
├── Dockerfile
├── docker-compose.yml    API, agent, frontend, PostgreSQL
├── requirements.txt
├── pytest.ini
├── .env.example          Copy to .env and fill in
├── README.md
├── PROJECT_MEMORY.md     Source and code audit
├── phases.md             Phase matrix
└── DEVELOPMENT_ROADMAP.md  Risks and remaining acceptance criteria
```

---

## 🚀 Quick start

### Option A: local development

```powershell
# 1. Python environment (Python 3.12)
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# 2. Configuration
copy .env.example .env        # then fill in the values (see Configuration)

# 3. API
python -m uvicorn backend.main:app --reload --port 8000
```

In a second terminal, start the voice worker from the repository root:

```powershell
python -m backend.agent.voice_agent dev
```

In a third terminal, start the frontend:

```powershell
cd frontend
npm ci
npm run dev
```

The dev server proxies API requests to port 8000. Health check: `GET /health`. Interactive API docs: `/docs`.

### Option B: local frontend against the cloud backend

Use this when the API and agent worker are already running in the cloud.

```powershell
cd frontend
npm ci
npm run dev
```

Point the frontend at your cloud API URL instead of the local proxy to port 8000, then open the dev server in your browser and start a call.

### Option C: Docker Compose (development and staging only)

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
curl http://127.0.0.1:8000/health
```

Open `http://127.0.0.1:8080` for the frontend. View logs with:

```bash
docker compose logs -f api agent frontend postgres
```

> ⚠️ Stop the stack with `docker compose down`. **Never run `docker compose down -v`** unless you intend to destroy the PostgreSQL data.

---

## ⚙️ Configuration

Copy `.env.example` to `.env`. The table lists the settings the stack needs. Keep the exact variable names from your `.env.example`; the names below are the standard ones for each provider.

| Group | Setting | Notes |
|---|---|---|
| 🕒 Time | Time zone | `Asia/Karachi` |
| 🗣️ Speech | `DEEPGRAM_API_KEY` | One key covers both STT and TTS |
| 🎙️ LiveKit | `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | From your LiveKit project |
| 🧠 LLM | Provider API key | Whichever LLM provider you selected |
| 🗄️ Database | `POSTGRES_PASSWORD` | Long, random, URL-safe alphanumeric characters |
| 🔐 App | `SECRET_KEY` | Unique per environment |
| 📆 Calendar | `GOOGLE_CALENDAR_SANDBOX` | Keep `true` until real calendar credentials are verified |

**Rules of thumb**

- Never commit `.env`. It is already covered by `.gitignore`.
- `POSTGRES_PASSWORD` must be URL-safe because it is interpolated into the SQLAlchemy URL.
- Use the same time zone value across the API, the agent worker, and the calendar adapter.

---

## 🧪 Testing and evaluation

```mermaid
flowchart LR
    S["📝 Scenario files<br/>simulated patient turns"] --> R["▶️ Evaluation runner"]
    R --> CM["ConversationManager"]
    CM --> SVC["Appointment service"]
    SVC --> DB[("Test database")]
    R --> C1{"Conversation<br/>outcome correct?"}
    R --> C2{"Database state<br/>correct?"}
    C1 --> RES["📊 Results"]
    C2 --> RES
    RES --> DASH["🖥️ Evaluation dashboard"]
```

Each scenario plays a scripted patient conversation and then checks two things: what the agent said and did, and what actually ended up in the database.

```bash
# Backend tests
python -m pytest -q

# Frontend build check
cd frontend
npm ci
npm run build
```

> The evaluation runner exercises the deterministic `ConversationManager`. It does not run real speech recognition, model responses, or synthesized audio, so it does not measure Deepgram accuracy or latency.

---

## 📈 Project status

| Phase | Area | Status |
|---|---|---|
| 1–5 | Core agent, appointment service, guardrails, evaluation | 🟡 Substantial implementation; the phase audit lists gaps and verification work |
| 6 | FastAPI service, LiveKit token and agent dispatch API | 🟡 Present; authentication and authorization not implemented |
| 7 | React voice client and evaluation dashboard | 🟡 Present; live calls need a configured LiveKit project and a running worker |
| 8 | Container files, deployment guide, cloud deployment | 🟡 Backend and agent deployed to the cloud; frontend not deployed; release gates open |

This is not a claim of full completion. See [`PROJECT_MEMORY.md`](PROJECT_MEMORY.md), [`phases.md`](phases.md), and [`DEVELOPMENT_ROADMAP.md`](DEVELOPMENT_ROADMAP.md) for the audit, phase matrix, risks, and remaining acceptance criteria.

---

## 🚧 Known limitations and release blockers

> ⛔ **Do not expose this stack to patients or the public yet.**

- Patient and appointment endpoints, evaluation routes, and token issuance have **no application authentication, authorization, rate limiting, or audit policy**.
- The API currently returns patient phone numbers and appointment records to unauthenticated callers.
- Startup uses SQLAlchemy `create_all()` and seeds baseline doctors. Alembic migrations and tested backup and restore procedures are not present yet. Back up the `postgres_data` volume before upgrades.
- The LiveKit worker, Deepgram integration, Google Calendar adapter, provider credentials, Docker image build, Compose health checks, and browser audio flow have not been validated against real external services in the development environment.
- Before any real deployment: add auth and rate limiting, TLS, secrets management, backups, monitoring, and complete a privacy and security review of patient data handling.

---

<div align="center">

Built for **Serenity Medical Clinic** · Karachi, Pakistan 🇵🇰

</div>