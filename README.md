# 🔔 Notification Hub Management System (NHMS)

> A modern, secure and reliable **Multi-Channel Notification Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Send email, SMS, push and in-app messages from one API, respect every user's preferences, track every delivery and never send the same message twice. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FCM-FFCA28?logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [⚡ Delivery & Reliability Design](#-delivery--reliability-design)
10. [🔐 Security & Privacy](#-security--privacy)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

NHMS is one place to send every message your products need to deliver. **Applications** (your apps and services) call a single API or use templates to notify **recipients** by **email, SMS, push, in-app and webhook**. The platform checks consent and preferences, renders templates in the right language, picks a provider, queues and schedules delivery, retries safely, tracks the outcome of every message and keeps suppression lists so bounces and opt-outs are respected. It supports one-to-one transactional messages (receipts, one-time codes, alerts) and large broadcasts and campaigns for one organisation or many tenants.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, providers, limits, roles and feature flags |
| 🏢 **Platform Admin** | Manages tenants, quotas, provider health and escalations |
| 🧩 **App Owner (Tenant Owner)** | Owns an application, its team, API keys, channels, sender identities and settings |
| 👩‍💻 **Developer** | Integrates the API, manages templates and webhooks, tests in sandbox, reads logs |
| 📣 **Campaign Manager** | Creates audiences, broadcasts, schedules and A/B tests |
| 📊 **Analyst** | Reads delivery, engagement and cost reports (read-only) |
| ⚖️ **Compliance Officer** | Reviews consent records, opt-outs, suppression lists and data-subject requests |
| 🎧 **Support Agent** | Looks up why a message was or was not delivered (limited, masked view) |
| 🙋 **Recipient** | The person who receives notifications and manages their own preferences |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password registration with email verification (email via Resend) 📧
- [ ] **JWT** access + refresh tokens for the console 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Forgot / reset password flow
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `ADMIN`, `APP_OWNER`, `DEVELOPER`, `CAMPAIGN_MANAGER`, `ANALYST`, `COMPLIANCE_OFFICER`, `SUPPORT_AGENT`
- [ ] **Multi-tenancy**: an application sees **only its own** recipients, templates, messages and logs
- [ ] Method-level security (`@PreAuthorize`) and ownership checks in every service method
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] **2FA required** for staff and for anyone who manages API keys, provider credentials or sender identities

### 🧩 2. Applications, Channels & API Keys
- [ ] Create applications (tenants) with separate **test** and **live** environments
- [ ] Enable channels per application: `EMAIL`, `SMS`, `PUSH`, `IN_APP`, `WEBHOOK`
- [ ] **API keys** with scopes, expiry, rotation and instant revocation; shown once, stored only as a hash 🗝️
- [ ] **Sender identities**: verified domains and from-addresses, SMS sender IDs, push credentials 📤
- [ ] Domain verification (SPF, DKIM, DMARC guidance) for email
- [ ] Sandbox mode that never contacts real providers and shows what would have been sent 🧪
- [ ] Quotas and rate limits per application, channel and provider

### 👥 3. Recipients, Preferences & Consent
- [ ] Recipient records with external ID, email, phone, locale, time zone and device tokens
- [ ] **Preferences per channel and category** (transactional, security, product updates, marketing) ⚙️
- [ ] **Consent records**: when, how and for what the recipient opted in (needed for marketing) 📝
- [ ] One-click **unsubscribe** links and preference-centre page
- [ ] **Quiet hours** in the recipient's time zone, with critical messages exempt
- [ ] Frequency caps ("no more than 3 marketing messages per week")
- [ ] Multiple devices per recipient and automatic cleanup of invalid push tokens
- [ ] Bulk import and sync of recipients and preferences through the API
- [ ] Data export and deletion on request (data-subject rights)

### 🗂️ 4. Templates & Content
- [ ] Templates per channel with subject, body, preheader and variables 🧱
- [ ] **Localisation**: one template, many languages, with fallback locale 🌍
- [ ] **Versioning**: `DRAFT → IN_REVIEW → PUBLISHED → ARCHIVED`, with rollback
- [ ] Safe, **logic-less rendering** with escaped variables (no code execution)
- [ ] Preview and **test send** to a chosen address
- [ ] Variable validation: required variables are checked before queueing
- [ ] Reusable layouts, headers/footers and content blocks
- [ ] Attachments and images (MinIO) with size and type limits 🖼️
- [ ] Unsubscribe footer and legal text added automatically for marketing

### 📨 5. Sending Notifications
- [ ] Send through one API call with **template + variables** or raw content
- [ ] Choose channels explicitly, or let the **channel strategy** decide (e.g. push first, email if not delivered)
- [ ] Priorities: `CRITICAL` (one-time codes, security), `HIGH`, `NORMAL`, `LOW` (marketing)
- [ ] **Idempotent sending**: a retry of the same request never sends twice
- [ ] **Scheduling**: send at a chosen time, or at the recipient's local time ⏰
- [ ] **Expiry (TTL)**: a message that is too late is dropped, never delivered (a login code must not arrive an hour later)
- [ ] Notification status: `QUEUED → PROCESSING → SENT → DELIVERED / FAILED / SUPPRESSED / EXPIRED / CANCELLED`
- [ ] Cancel or reschedule a queued notification
- [ ] Batch sending and **topic / segment broadcasts** in resumable chunks 📢
- [ ] Digests: combine many events into one summary message 📰

### 🔀 6. Providers, Routing & Delivery
- [ ] Pluggable **provider connectors**: email (Resend), SMS, push (Firebase Cloud Messaging), in-app (WebSocket), webhook 🔌
- [ ] Per-application provider credentials (encrypted)
- [ ] **Routing and failover** between providers when one is unhealthy (only where a double send is impossible or harmless)
- [ ] **Retries with exponential back-off** and a maximum attempt count
- [ ] Per-provider throttling to respect their rate limits
- [ ] Provider health monitoring and circuit breakers
- [ ] Verified, idempotent processing of provider **delivery webhooks** (delivered, bounced, complained, opened, clicked)
- [ ] Cost tracking per message and provider 💰

### 🚫 7. Suppression, Bounces & Compliance
- [ ] **Suppression lists** by channel: hard bounces, spam complaints, unsubscribes, manual blocks
- [ ] Automatic suppression after hard bounces and complaints
- [ ] A suppressed message is recorded as `SUPPRESSED` with the reason, never sent
- [ ] Regional rules: consent for marketing, quiet hours for SMS, mandatory unsubscribe in email (e.g. GDPR, CAN-SPAM, TCPA, PECR) ⚖️
- [ ] Legal-hold and retention rules for logs and consent records
- [ ] Audit of who changed preferences, suppression and consent

### 🔔 8. In-App & Real-Time Notifications
- [ ] **Real-time in-app notifications** over WebSocket ⚡
- [ ] Notification inbox with unread count, mark as read, archive and delete
- [ ] Rich content: title, body, image, action buttons and deep links
- [ ] Badge counts and read receipts
- [ ] Catch-up after reconnect (inbox is always available through REST)
- [ ] Push notifications through Firebase Cloud Messaging with topics and device targeting 📱

### 📣 9. Campaigns & Broadcasts
- [ ] Audiences from segments, tags, topics or imported lists 🎯
- [ ] Campaign lifecycle: `DRAFT → SCHEDULED → SENDING → COMPLETED / PAUSED / CANCELLED`
- [ ] Throttled sending (messages per minute) and pause/resume
- [ ] **A/B tests** on subject, content or send time
- [ ] Preview, test send and approval before launch (maker–checker for large audiences)
- [ ] Campaign results: sent, delivered, bounced, opened, clicked, unsubscribed

### 📈 10. Logs, Tracking & Analytics
- [ ] **Message timeline** for every notification: every attempt, provider response and status change 🔍
- [ ] Search by recipient, message ID, template, status and date
- [ ] Delivery, failure, bounce and engagement dashboards 📈
- [ ] Provider performance and cost reports
- [ ] Alerts for failure spikes and provider outages
- [ ] Webhooks to your own systems for delivery events
- [ ] Export to CSV / Excel / PDF

### 🛠️ 11. System Administration
- [ ] Manage tenants, roles, permissions, categories and system settings
- [ ] Configurable limits: rate limits, attempts, TTLs, template size, attachment size
- [ ] **Audit logs** of every sensitive action: who, what, when and why 📜
- [ ] Content management: help centre, banners, legal pages
- [ ] Data backup, disaster recovery and retention policies
- [ ] Feature flags and maintenance mode

### 🧱 12. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment, encryption of recipient contact data
- [ ] **Delivery correctness**: no message is lost, duplicated or delivered after its expiry; opt-outs are always respected
- [ ] **Reliability**: transactional queueing, idempotent operations, safe retries, graceful degradation when a provider is down
- [ ] **Throughput**: handles bursts and large broadcasts with back-pressure and per-provider throttling
- [ ] **Latency**: `CRITICAL` messages are processed ahead of bulk traffic
- [ ] **Scalability**: stateless API and workers, horizontally scalable via Docker
- [ ] **Privacy**: minimal data, masked in logs, retention limits and alignment with applicable law (e.g. GDPR, CAN-SPAM, TCPA, local telecom rules); confirm requirements for your jurisdiction before going live
- [ ] **Observability**: structured logging, Actuator health and metrics (queue depth, send rate, failure rate, provider latency, bounce rate)
- [ ] **Quality**: ≥ 80 % unit-test coverage on services

### ➕ 13. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements (WhatsApp and chat channels, voice calls, visual journey builder, recipient-level analytics, per-channel cost optimisation…)_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | Console AuthN / AuthZ and API-key authentication |
| 🔵 Social login & push | **Firebase** | Google sign-in (optional) and push notifications (FCM) |
| 🐘 Database | **PostgreSQL** | Primary datastore and delivery queue |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Rate limits, throttling counters, unread counts, short-lived data |
| 🔌 Real-time | **Spring WebSocket (STOMP)** | In-app notifications and live console updates |
| 🗂️ Storage | **MinIO** (S3-compatible) | Attachments, template images, exports, reports |
| 📧 Email | **Resend API** | Email provider connector |
| 📱 SMS | **SMS provider connector** (for example Twilio) | SMS delivery |
| 🧱 Templates | **JMustache** (logic-less) + **Thymeleaf** (system emails) | Safe template rendering |
| 🤖 AI | **Spring AI** | Template drafting, subject-line ideas, report summaries |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Admin console, template editor, campaign manager and preference centre |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
   🧩 Your apps & services                  🙋 Recipients                🅰️ Angular 22 SPA
        │ HTTPS + API key                      │ preference centre          (Console / Templates /
        │                                      │ in-app inbox (WebSocket)    Campaigns / Analytics)
        ▼                                      ▼                                   │ HTTPS + JWT
                    ┌─────────────────────────────────────────────────────────────▼──┐
                    │                    Spring Boot 4.2 API                         │
                    │  Controller → Service → Repository (+ DTO / Mapper)            │
                    │  Intake · Preferences · Templates · Routing · Campaigns        │
                    └──────────────┬─────────────────────────────┬───────────────────┘
                                   │ enqueue (same transaction)  │
                          ┌────────▼──────────┐          ┌───────▼────────┐
                          │ PostgreSQL queue  │◄─ claim ─┤ Delivery       │
                          │ notifications +   │  (SKIP   │ workers        │
                          │ deliveries        │  LOCKED) │ (per channel)  │
                          └────────┬──────────┘          └───────┬────────┘
                                   │                             │ provider connectors
              ┌────────────┬───────┴──────┬───────────┐   ┌──────▼──────────────────────┐
        ┌─────▼─────┐ ┌────▼────┐ ┌───────▼───┐ ┌─────▼───┐  │ Resend · SMS · FCM · Webhook │
        │PostgreSQL │ │  Redis  │ │   MinIO   │ │WebSocket│  │   (+ delivery webhooks back) │
        │ + Flyway  │ │ (limits)│ │  (files)  │ │ (in-app)│  └─────────────────────────────┘
        └───────────┘ └─────────┘ └───────────┘ └─────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes. Each provider sits behind a `connector` interface so the core never depends on one vendor.

**Workers** claim due deliveries from the database queue, call the provider and record the outcome. **Scheduled jobs** release scheduled notifications, expire late messages, retry failed deliveries, expand broadcasts in chunks, build digests, clean invalid push tokens, apply retention and verify counters.

---

## 📂 Project Structure

```
notificationHub/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohNotificationHub/notificationHub/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, WebSocket, OpenAPI, Firebase, Resend, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, channels, priorities, notification/delivery status)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, template renderer, address hashing, time-zone and quiet-hours…)
│   │   │   └── 📄 NotificationHubApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # System email and preference-centre templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Developer machine / shared dev
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 .gitattributes
├── 📄 .gitignore
├── 📄 HELP.md
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `notification-hub-ui/`) and talks to this API over REST and WebSocket.
> 📌 As the project grows, consider adding `connector/`, `worker/`, `scheduler/`, `campaign/` and `suppression/` packages. Adjust names to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd notificationHub

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "dev" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| WebSocket endpoint | ws://localhost:8080/ws |
| MinIO Console | http://localhost:9001 |

### 🧪 Sandbox Mode

In `dev`, set `NH_SANDBOX_MODE=true` so **no real email, SMS or push is ever sent**. Messages go through the full pipeline (preferences, templates, queue, retries) and the connectors only record what would have been delivered. Turn it off only with your provider **test** credentials and verified test recipients.

### 🅰️ Run the Frontend

```bash
cd notification-hub-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → NotificationHubApplication**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **sandbox mode, test credentials and synthetic recipients** in dev. Never send to real customers from a developer machine or import production contact lists.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop or the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=notification_hub
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=notificationhub-files

# 🔐 JWT (console users)
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for contact data and provider credentials
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 🗝️ Pepper used when hashing API keys and recipient addresses
API_KEY_HASH_PEPPER=use_a_long_random_secret
ADDRESS_HASH_PEPPER=use_another_long_random_secret

# 🔔 Platform rules (defaults, can be overridden in system settings)
NH_SANDBOX_MODE=true
NH_WORKER_BATCH_SIZE=100
NH_MAX_ATTEMPTS=5
NH_RETRY_BASE_SECONDS=30
NH_DEFAULT_TTL_MINUTES=1440
NH_CRITICAL_TTL_SECONDS=300
NH_RATE_LIMIT_PER_RECIPIENT_PER_HOUR=20
NH_BROADCAST_CHUNK_SIZE=500
NH_IDEMPOTENCY_TTL_HOURS=24
NH_TEMPLATE_MAX_KB=256
NH_ATTACHMENT_MAX_MB=10
NH_DEFAULT_QUIET_HOURS=22:00-08:00
NH_HARD_BOUNCE_SUPPRESS_AFTER=1
NH_COMPLAINT_SUPPRESS_AFTER=1

# 📧 Resend (email)
RESEND_API_KEY=re_xxx
RESEND_WEBHOOK_SECRET=whsec_xxx
MAIL_FROM=no-reply@yourdomain.com

# 📱 SMS provider (example: Twilio-style credentials)
SMS_PROVIDER_ACCOUNT_ID=xxx
SMS_PROVIDER_AUTH_TOKEN=xxx
SMS_PROVIDER_FROM=+10000000000
SMS_PROVIDER_WEBHOOK_SECRET=xxx

# 🔵 Firebase (Google sign-in + push, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx

# 🌐 CORS
ALLOWED_ORIGINS=http://localhost:4200
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_applications_recipients_notifications_and_deliveries.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how the schema protects delivery: **every application is isolated**, a send request carries an **idempotency key**, there is **at most one delivery per notification and channel**, preferences are **unique per recipient, channel and category**, suppressed addresses are stored as **hashes**, and provider events are **processed once**.

```sql
-- V1__create_applications_recipients_notifications_and_deliveries.sql
CREATE TABLE applications (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(150) NOT NULL,
    status      VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    sandbox     BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    application_id  BIGINT       REFERENCES applications(id),          -- NULL for platform staff
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    display_name    VARCHAR(100) NOT NULL,
    role            VARCHAR(30)  NOT NULL DEFAULT 'DEVELOPER',
    status          VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE api_keys (
    id              BIGSERIAL PRIMARY KEY,
    application_id  BIGINT       NOT NULL REFERENCES applications(id),
    key_prefix      VARCHAR(16)  NOT NULL,                              -- safe to display
    key_hash        VARCHAR(255) NOT NULL UNIQUE,                       -- hash only, the secret is shown once
    scopes          VARCHAR(255) NOT NULL,
    expires_at      TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE recipients (
    id               BIGSERIAL PRIMARY KEY,
    application_id   BIGINT       NOT NULL REFERENCES applications(id),
    external_id      VARCHAR(100) NOT NULL,                             -- the id used by the calling app
    email_ciphertext TEXT,                                              -- encrypted at rest
    email_hash       CHAR(64),                                          -- keyed hash for lookups and suppression
    phone_ciphertext TEXT,
    phone_hash       CHAR(64),
    locale           VARCHAR(10)  NOT NULL DEFAULT 'en',
    time_zone        VARCHAR(50)  NOT NULL DEFAULT 'UTC',
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at       TIMESTAMPTZ,
    UNIQUE (application_id, external_id)
);

CREATE TABLE channel_preferences (
    recipient_id  BIGINT       NOT NULL REFERENCES recipients(id),
    channel       VARCHAR(20)  NOT NULL CHECK (channel IN ('EMAIL','SMS','PUSH','IN_APP','WEBHOOK')),
    category      VARCHAR(40)  NOT NULL,                                -- TRANSACTIONAL, SECURITY, PRODUCT, MARKETING
    opted_in      BOOLEAN      NOT NULL,
    source        VARCHAR(40)  NOT NULL,                                -- how consent was given or withdrawn
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (recipient_id, channel, category)                       -- one preference per recipient, channel and category
);

CREATE TABLE suppressions (
    id              BIGSERIAL PRIMARY KEY,
    application_id  BIGINT       NOT NULL REFERENCES applications(id),
    channel         VARCHAR(20)  NOT NULL,
    address_hash    CHAR(64)     NOT NULL,                              -- never the raw address
    reason          VARCHAR(30)  NOT NULL,                              -- HARD_BOUNCE, COMPLAINT, UNSUBSCRIBED, MANUAL
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (application_id, channel, address_hash)
);

CREATE TABLE templates (
    id              BIGSERIAL PRIMARY KEY,
    application_id  BIGINT       NOT NULL REFERENCES applications(id),
    template_key    VARCHAR(80)  NOT NULL,
    channel         VARCHAR(20)  NOT NULL,
    locale          VARCHAR(10)  NOT NULL DEFAULT 'en',
    version         INTEGER      NOT NULL,
    status          VARCHAR(20)  NOT NULL DEFAULT 'DRAFT',              -- DRAFT, IN_REVIEW, PUBLISHED, ARCHIVED
    subject         VARCHAR(255),
    body            TEXT         NOT NULL,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (application_id, template_key, channel, locale, version)
);

CREATE TABLE notifications (
    id               BIGSERIAL PRIMARY KEY,
    reference        UUID         NOT NULL UNIQUE,
    application_id   BIGINT       NOT NULL REFERENCES applications(id),
    recipient_id     BIGINT       NOT NULL REFERENCES recipients(id),
    category         VARCHAR(40)  NOT NULL,
    priority         VARCHAR(10)  NOT NULL DEFAULT 'NORMAL' CHECK (priority IN ('CRITICAL','HIGH','NORMAL','LOW')),
    template_key     VARCHAR(80),
    variables        JSONB,
    status           VARCHAR(20)  NOT NULL DEFAULT 'QUEUED',
    scheduled_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at       TIMESTAMPTZ  NOT NULL,                             -- never delivered after this moment
    idempotency_key  VARCHAR(100) NOT NULL,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    -- a retried request returns the original notification instead of sending again
    UNIQUE (application_id, idempotency_key)
);

CREATE TABLE deliveries (
    id                   BIGSERIAL PRIMARY KEY,
    notification_id      BIGINT       NOT NULL REFERENCES notifications(id),
    channel              VARCHAR(20)  NOT NULL,
    provider             VARCHAR(30),
    provider_message_id  VARCHAR(120),
    status               VARCHAR(20)  NOT NULL DEFAULT 'QUEUED',
                         -- QUEUED, SENDING, SENT, DELIVERED, FAILED, BOUNCED, SUPPRESSED, EXPIRED, CANCELLED
    attempts             INTEGER      NOT NULL DEFAULT 0,
    next_attempt_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    last_error           VARCHAR(500),
    sent_at              TIMESTAMPTZ,
    delivered_at         TIMESTAMPTZ,
    version              BIGINT       NOT NULL DEFAULT 0,
    -- one delivery per channel for each notification
    UNIQUE (notification_id, channel)
);

-- every provider event is processed once, even if the provider delivers it several times
CREATE TABLE provider_events (
    id            BIGSERIAL PRIMARY KEY,
    provider      VARCHAR(30)  NOT NULL,
    event_id      VARCHAR(120) NOT NULL,
    event_type    VARCHAR(60)  NOT NULL,                               -- delivered, bounced, complained, opened, clicked
    payload       JSONB        NOT NULL,
    processed_at  TIMESTAMPTZ,
    received_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (provider, event_id)
);

CREATE INDEX idx_notifications_app_created ON notifications (application_id, created_at DESC);
CREATE INDEX idx_notifications_recipient   ON notifications (recipient_id, created_at DESC);
-- workers claim due work quickly: ORDER BY priority, next_attempt_at ... FOR UPDATE SKIP LOCKED
CREATE INDEX idx_deliveries_due            ON deliveries (next_attempt_at) WHERE status = 'QUEUED';
CREATE INDEX idx_deliveries_provider_msg   ON deliveries (provider, provider_message_id);
CREATE INDEX idx_recipients_email_hash     ON recipients (application_id, email_hash);
```

---

## ⚡ Delivery & Reliability Design

Notifications look simple, but sending them well means never spamming, never losing the important ones and never doing it twice. These rules make that true:

- 🔁 **Idempotent sending.** Every send request carries an `Idempotency-Key`. The unique `(application_id, idempotency_key)` constraint guarantees one notification, and a retry returns the stored result. The same key with **different content** returns `409`.
- 📥 **Queue in the same transaction.** Accepting a request writes the notification and its deliveries in **one database transaction**, then returns `202`. Nothing is sent inside the HTTP request, so a slow provider never slows your caller, and a crash never loses an accepted message.
- 🧲 **Workers claim safely.** Workers select due deliveries with `FOR UPDATE SKIP LOCKED`, ordered by **priority** then due time, so many workers can run in parallel without taking the same row. `CRITICAL` messages always jump ahead of bulk traffic.
- 🚦 **Checks before sending, every time.** In order: expiry, recipient deleted, **suppression list**, **consent and preference** for the category and channel, **quiet hours**, frequency cap, rate limits. A message that fails a check becomes `SUPPRESSED`, `EXPIRED` or is re-scheduled, and the reason is recorded.
- ⏳ **Expiry is a promise.** A one-time code has a short TTL. If delivery is delayed past `expires_at`, the message becomes `EXPIRED` and is never sent. Late security messages are worse than missing ones.
- ❓ **Unknown outcome is not failure.** If a provider call times out, the delivery is *not* blindly retried on channels where a duplicate hurts (SMS, push). Use the provider's own idempotency key when it has one, or check the message status first. Only a clear failure (a definite rejection or a connection that never opened) is retried.
- 🔄 **Retries with back-off.** Retry only temporary failures (timeouts, 429, 5xx) using exponential back-off with jitter up to `NH_MAX_ATTEMPTS`. Permanent failures (invalid address, unregistered token) are not retried.
- 🔀 **Failover only when safe.** Switch to a backup provider only when the first provider **definitely did not accept** the message. After an unknown outcome, failing over can deliver twice.
- 🪝 **Provider webhooks are the truth about delivery.** `SENT` means the provider accepted the message; `DELIVERED`, `BOUNCED` or `COMPLAINED` come from a **verified, idempotently processed** provider webhook (unique `(provider, event_id)`). Handle duplicates and out-of-order events by comparing the current status, never by trusting arrival order.
- 🚫 **Automatic suppression.** A hard bounce or spam complaint adds the address hash to the suppression list immediately. A suppressed address is never contacted again until a human lifts it.
- ⚖️ **Consent rules by category.** `SECURITY` and `TRANSACTIONAL` messages are allowed without marketing consent but still respect hard bounces. `MARKETING` needs a recorded opt-in and always carries an unsubscribe link. An unsubscribe takes effect immediately.
- 🌙 **Quiet hours in the recipient's time zone.** Non-critical messages wait for the end of quiet hours instead of being dropped. `CRITICAL` messages are exempt.
- 📢 **Broadcasts in resumable chunks.** A campaign is expanded into deliveries in chunks of `NH_BROADCAST_CHUNK_SIZE` using a keyset cursor, and the progress is saved. A crash resumes from the last chunk and the unique `(notification_id, channel)` rule stops duplicates. Pause and cancel are checked between chunks.
- 🧯 **Throttle everything.** Apply per-recipient, per-application and per-provider limits (Redis counters) so one campaign cannot starve transactional traffic or break a provider's rate limit.
- 🧱 **Safe templates.** Render with a **logic-less engine**, escape all variables by default, limit template size and reject missing required variables **before** queueing. Template content is untrusted input.
- 🔔 **Real-time is an accelerator.** WebSocket pushes new in-app notifications instantly, but the **database inbox is the source of truth**, and a reconnecting client catches up through REST.
- 🏢 **Tenant isolation everywhere.** Every query, cache key, file path and WebSocket channel includes the application. A missing tenant filter is treated as a security bug.
- 🕒 **Server time decides.** Scheduling, expiry, quiet hours and retries use server time stored in UTC; only quiet hours convert to the recipient's time zone.
- 🧹 **Honest history.** Every attempt and status change is recorded as an append-only timeline, so support can always answer "why did this message not arrive?".

Notification lifecycle:

```
 QUEUED ─► PROCESSING ─┬─► SENT ─► DELIVERED
    │                  │      └──► BOUNCED / COMPLAINED  (address suppressed)
    │                  ├─► FAILED (permanent, or attempts exhausted)
    │                  └─► back to QUEUED (temporary failure, retry with back-off)
    ├─► SUPPRESSED  (opted out, suppressed address, frequency cap)
    ├─► EXPIRED     (past expires_at, never delivered late)
    └─► CANCELLED   (cancelled by the sender before sending)
```

Send pipeline:

```
 API request ─► validate + idempotency ─► render template ─► save notification + deliveries (one transaction) ─► 202 Accepted
                                                                                      │
                          worker claims due delivery (SKIP LOCKED) ◄──────────────────┘
                                   │
          checks: expiry → suppression → consent → quiet hours → limits
                                   │
                         provider connector ─► SENT ─► provider webhook ─► DELIVERED / BOUNCED
```

---

## 🔐 Security & Privacy

Notifications reach people directly, and they carry personal data and security codes. 🛡️ The platform must protect both.

- 🔑 **JWT** for console users: short-lived access token + refresh token; step-up (OTP) for API-key, provider-credential and sender-identity changes
- 🗝️ **API keys**: random, long, shown once, stored only as a hashed value, with prefix, scopes, expiry and instant revocation; test keys can never reach live providers
- 🛡️ **RBAC + tenant checks**: roles enforced with `@PreAuthorize`, plus "does this message or recipient belong to your application?" checks in every service method
- 🔒 **Contact data**: emails and phone numbers are **encrypted at rest** (field-level) with a keyed hash for lookups; **TLS everywhere** in transit
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins; WebSocket connections authenticated, origin-checked and scoped to the recipient's own inbox
- ✅ Bean Validation on every request DTO; sizes, counts and formats enforced on the server
- 🧯 **Rate limiting** on login, API keys, send endpoints, preference changes and password-reset endpoints (Redis counters)
- 🚨 **Abuse protection**: per-application quotas, sender verification and spam-pattern checks so the platform cannot be used to spam or phish
- 🧱 **Template safety**: logic-less rendering, escaped variables, no server-side code execution, sandboxed previews, and sanitised HTML for email
- 🔗 **Link safety**: tracking and unsubscribe links are signed and expiring; open-redirect protection on click tracking
- 🪝 **Inbound provider webhooks**: verify the signature against the **raw request body** and a time tolerance, then process idempotently
- 🪝 **Outbound webhooks**: signed with timestamp, TLS required and **SSRF protection** (block private and internal addresses, no unsafe redirects)
- 🔑 **One-time codes and secrets** in message content are never stored in plain text in logs, and are removed from stored payloads after delivery or expiry
- 🕵️ **Masking**: recipients appear as `j***@example.com` and `+1•••••4567` in logs, dashboards and support views
- ⚖️ **Consent and unsubscribe** records are immutable history: who, when, how and which text they agreed to
- 📜 **Audit trail** for API keys, provider credentials, template publishing, preference overrides, suppression changes and admin actions (who, what, when, why)
- 🚫 Never log API keys, tokens, passwords, full contact details or message bodies that may contain personal data
- 🔗 Attachments and exports are served via **short-lived pre-signed URLs** after an access check
- 🗑️ Respect retention periods and data-subject requests: delete or anonymise recipients and message content while keeping the suppression hash that protects them from future contact
- 🧪 Use synthetic recipients and sandbox mode outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ✍️ **Template drafting assistant**: suggest wording, tone changes and shorter versions from the sender's notes; a person always reviews and publishes
- 🏷️ **Subject-line and preview-text ideas** for campaigns and A/B tests
- 🌍 **Translation drafts** for template locales, reviewed before publishing
- 🛡️ **Content-safety check**: flag likely spam, phishing or policy-violating campaigns for a human reviewer *(a human decides)*
- 📝 **Report summaries**: plain-language summaries of delivery, bounce and engagement trends
- 🔍 **Failure explanations**: summarise why a group of messages failed, using error codes and masked data
- ⚠️ **AI never sends messages, launches campaigns, changes preferences, lifts suppressions or publishes templates on its own**
- ⚠️ **Do not send recipient contact details, message contents with personal data, API keys or one-time codes to an external model.** Send only the minimum masked or aggregated text needed, to a provider your organisation has approved with a data-processing agreement
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never sit on the sending path or block delivery

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT (console endpoints) or API key (application API) to test protected endpoints. 🔓

Example send request (message-creating endpoints **require** the `Idempotency-Key` header):

```http
POST /api/v1/notifications
Authorization: Bearer nh_test_xxx
Idempotency-Key: 3b2f7c1e-5d9a-4e61-8c04-7a1d2e9f6b33
```

```json
{
  "recipientId": "user-48213",
  "category": "TRANSACTIONAL",
  "priority": "HIGH",
  "channels": ["PUSH", "EMAIL"],
  "channelStrategy": "FIRST_DELIVERED",
  "template": "order-shipped",
  "variables": { "firstName": "Ada", "orderNumber": "10482", "trackingUrl": "https://example.com/track/10482" },
  "scheduledAt": null,
  "expiresAt": "2026-12-13T17:00:00Z"
}
```

```json
{
  "notificationId": "8d3e1b7a-2c4f-4a90-b6e1-9f0a5c7d2e18",
  "status": "QUEUED",
  "deliveries": [
    { "channel": "PUSH",  "status": "QUEUED" },
    { "channel": "EMAIL", "status": "QUEUED" }
  ],
  "expiresAt": "2026-12-13T17:00:00Z"
}
```

Example: update a recipient's preference (consent is recorded with its source):

```http
PUT /api/v1/recipients/user-48213/preferences
Authorization: Bearer nh_test_xxx
```

```json
{ "channel": "EMAIL", "category": "MARKETING", "optedIn": false, "source": "preference-centre" }
```

Example delivery event sent to your own system (webhook):

```http
POST /your/webhook
Nh-Signature: t=1797094800,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
Content-Type: application/json
```

```json
{
  "eventId": "e4b1c2d3-9a8f-4c7e-b6a5-1d2e3f4a5b6c",
  "type": "notification.delivered",
  "createdAt": "2026-12-12T17:00:05Z",
  "data": { "notificationId": "8d3e1b7a-2c4f-4a90-b6e1-9f0a5c7d2e18", "channel": "EMAIL" }
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=NotificationServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldMarkSuppressed_whenRecipientOptedOutOfMarketingEmail()`
- 📐 Follow **Arrange → Act → Assert**
- 🔁 **Test idempotency**: the same `Idempotency-Key` sent twice (even concurrently) creates one notification and one send; same key with different content returns `409`
- 🧲 **Test the queue**: two workers never claim the same delivery, priority order is respected, and a crashed worker's delivery is picked up again
- 🚦 **Test every pre-send check**: expired, suppressed, no consent, quiet hours (including time-zone and daylight-saving edges), frequency cap and rate limit, and that `CRITICAL` bypasses only what it should
- ⏳ **Test expiry at the boundary**: one second before and one second after `expires_at`, and that an expired code is never sent
- ❓ **Test unknown outcomes**: a provider timeout on SMS or push is not retried blindly and never causes a duplicate or an unsafe failover
- 🔄 **Test retries**: back-off timing with jitter, maximum attempts, temporary vs permanent errors
- 🪝 **Test provider webhooks**: valid and invalid signatures, stale timestamps, duplicate events, out-of-order events (for example `DELIVERED` arriving before `SENT`)
- 🚫 **Test suppression**: hard bounce and complaint suppress immediately, hashes match regardless of case and whitespace, and lifting a suppression is audited
- 🧱 **Test templates**: missing variables, escaping of malicious input, fallback locale, versioning and rollback, oversized templates
- 📢 **Test broadcasts**: chunking, resume after a crash, pause and cancel between chunks, no duplicates when a chunk is processed twice
- 📰 **Test digests**: grouping, ordering and that nothing is lost or sent twice
- 🏢 **Test tenant isolation**: application A can never read, send to or cancel application B's recipients and messages; test keys never reach live providers
- 🔌 Test WebSocket authentication and that recipients receive only their own in-app notifications
- 🔐 Test access rules: roles, API-key scopes, revoked and expired keys, maker–checker approval for large campaigns
- 🚫 No real network calls (Resend, SMS provider, Firebase and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services, and full coverage of preference, suppression, retry and expiry code
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: notification_hub
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t notification-hub-api .
```

> 💡 In production, run the **API** and the **delivery workers** as separate scalable containers from the same image, so a large broadcast never slows down your API.

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend **test** key, SMS **test** credentials, Firebase service account, AI key…)
- [ ] 🔏 Read the security and data-privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile (sandbox mode on) and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 🧩 Create a test application, generate a **test** API key and add a synthetic recipient
- [ ] 🗂️ Create and publish an email template, then send a notification and follow its timeline
- [ ] 🚫 Opt the recipient out and send again: confirm it becomes `SUPPRESSED`
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and [Delivery & Reliability Design](#-delivery--reliability-design)
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/NHMS-21-quiet-hours` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(send): add idempotent notification creation
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(expiry): cover message expiring one second before send
refactor(worker): extract pre-send checks
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals** (sending, preference and suppression code needs a reviewer who knows the flow), resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on every service method that changes notifications, deliveries, preferences, suppressions or templates
- 📥 **Never call a provider inside the HTTP request or inside a database transaction**; queue first, send from a worker
- 🚦 Run the pre-send checks (expiry, suppression, consent, quiet hours, limits) in **one place**, and never bypass them
- 🔁 Every send endpoint, worker and scheduled job must be **idempotent**
- ❓ Treat a provider timeout as **unknown**, never as failure
- 🕒 Decide scheduling, expiry and retries with **server time**, stored in UTC
- 🏢 Always filter by **application**: every repository query for tenant data takes the application ID
- 🕵️ Mask recipients and never log message bodies, codes or full contact details
- 🔔 Send webhooks and call external services only **after** the transaction commits
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/notifications`, `/api/v1/recipients/{id}/preferences`, `/api/v1/templates`, `/api/v1/campaigns`
- Send requests require an `Idempotency-Key` header
- Correct HTTP verbs and status codes (`201` on create, `202` when queued for asynchronous delivery, `204` on delete, `401` bad or missing credentials, `403` forbidden, `404`, `409` for conflicts such as an idempotency key reused with different content, `422` for business-rule failures such as a missing template variable, `429` for rate limits)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc` for console tables, and **cursor style** `?cursor=<opaque>&size=50` for message logs and inboxes
- Consistent error body:

```json
{
  "timestamp": "2026-12-12T17:00:00Z",
  "status": 422,
  "error": "Unprocessable Entity",
  "message": "Template variable 'orderNumber' is required",
  "path": "/api/v1/notifications"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (published templates, application settings, channel configuration, provider health)
- Always set a **TTL**; use Redis for idempotency responses (TTL from `NH_IDEMPOTENCY_TTL_HOURS`), rate limits, frequency caps, throttling counters and unread counts
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`), for example when a template is published or a preference changes
- **PostgreSQL is the source of truth** for notifications, deliveries, preferences and suppressions; **never rely on a cache to decide consent or suppression**
- **Always include the application in cache keys** and never share cached data between tenants
- **Never cache secrets, one-time codes or raw contact details**

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload (images and PDF only for attachments)
- Store files under structured keys: `applications/{applicationId}/templates/{uuid}.png`, `applications/{applicationId}/attachments/{uuid}.pdf`, `exports/{applicationId}/{uuid}.csv`
- Use opaque keys: no names or contact details in file paths
- Save only the object key in the database
- Serve private files through **pre-signed URLs** with short expiry, after an access check
- Remove expired exports with a scheduled cleanup job

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated (send, preference, suppression, retry and expiry changes need edge-case tests)
- [ ] No secrets, debug prints or commented-out code
- [ ] No contact details, codes, tokens or message bodies in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, tenant isolation, API-key scopes) and audit logging reviewed for new endpoints
- [ ] Sending flows checked for **idempotency, unknown outcomes, concurrency and consent**
- [ ] Scheduled jobs and workers are safe to run twice
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no contact details or personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `401 Unauthorized` on the application API | Missing, wrong, expired or revoked API key, or a test key used against live mode |
| `409 Conflict` when sending | The `Idempotency-Key` was reused with different content; use a new UUID for each new message |
| Same notification returned instead of a new one | Expected: the client reused an `Idempotency-Key`; generate a new UUID per new message |
| `422 Unprocessable Entity` when sending | A required template variable is missing, the template is not published for that channel or locale, or the expiry is already in the past |
| Notification is `SUPPRESSED` | The recipient opted out of that channel and category, the address is on the suppression list (bounce, complaint, unsubscribe), or a frequency cap applied; check the message timeline for the reason |
| Notification is `EXPIRED` | It was not delivered before `expires_at` (queue backlog, quiet hours or provider outage); raise worker capacity or choose a longer TTL for non-critical messages |
| Message stays `QUEUED` | No worker is running, the delivery is scheduled for later or inside quiet hours, or the rate limit was hit; check worker logs and `next_attempt_at` |
| Message stays `SENT`, never `DELIVERED` | The provider delivery webhook did not arrive or failed signature verification; check `RESEND_WEBHOOK_SECRET` and use the raw request body |
| Provider webhook returns 400 | Wrong webhook secret, or the body was parsed before signature verification |
| Duplicate SMS or push received | A retry after an unknown outcome, a failover after a timeout, or a client reusing no idempotency key; use provider idempotency where available and check the attempt history |
| Emails go to spam | Domain not verified (SPF, DKIM, DMARC), poor sender reputation or missing unsubscribe link; verify the sender identity and review content |
| Push not received | Token is invalid or expired, app notifications disabled, or wrong Firebase project; invalid tokens are removed after a permanent failure |
| In-app notification not appearing live | WebSocket handshake failed (expired JWT or origin not in `ALLOWED_ORIGINS`); the REST inbox still shows it |
| Campaign sent to fewer people than expected | Suppressed, opted-out or invalid recipients were skipped; check the campaign report for the reasons |
| Template renders blank or wrong | A variable name does not match exactly (case-sensitive), or the wrong locale or version is published |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT or API key |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 🧩 Applications, API keys, sandbox and sender identities
- [ ] 👥 Recipients, preferences and consent records
- [ ] 🗂️ Templates with localisation, versioning and preview
- [ ] 📨 Send API with idempotency, queue and delivery workers
- [ ] 📧 Email channel (Resend) with delivery webhooks
- [ ] 📱 Push channel (Firebase Cloud Messaging) and token cleanup
- [ ] 🔔 In-app inbox and real-time WebSocket notifications
- [ ] 💬 SMS channel with provider connector
- [ ] 🚫 Suppression lists, bounces, complaints and unsubscribe
- [ ] 🔁 Retries, expiry, quiet hours and frequency caps
- [ ] 📢 Campaigns, broadcasts, segments and A/B tests
- [ ] 📰 Digests and batching
- [ ] 🔀 Multiple providers, routing and failover
- [ ] 📈 Message timeline, analytics and cost reports
- [ ] 🤖 AI template drafting and report summaries
- [ ] 💚 WhatsApp and chat channels
- [ ] 📱 Mobile app (Flutter)
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · The right message, to the right person, at the right time! 🔔</p>