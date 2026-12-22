# Smart Line Investment — Loan & Leasing Management System

A web-based loan and vehicle-leasing management system for a Sri Lankan micro-finance company, built as a **4-member university group project**. It replaces a paper-based lending process with a single, role-based workflow that tracks every application from submission through verification, credit assessment, approval, legal agreement, disbursal, repayment and collections.

Built with **Spring Boot 3** (REST API, JWT security) and **React 18** (Vite, Ant Design, Tailwind CSS), backed by **MySQL 8**.

![Smart Line landing page](Docs/screenshots/portfolio-highlights/landing-page-hero.png)

---

## Table of Contents

- [Objectives](#objectives)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Business Workflow](#business-workflow)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running with Docker](#running-with-docker)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Team & My Contribution](#team--my-contribution)
- [License](#license)

---

## Objectives

- Digitise loan and vehicle-lease applications, including guarantors and supporting documents.
- Give each department its own queue, so an application moves through verification, assessment, approval, legal and finance with a full audit trail.
- Standardise credit assessment (income, employment, debt-to-income, CRIB history, guarantor coverage) and route high-value cases to senior management.
- Generate installment schedules, record repayments and flag overdue accounts for follow-up.
- Give every role a dashboard with the figures it needs.

## Key Features

| Area | What is implemented |
|---|---|
| **Application intake** | Money-loan and vehicle-lease applications in a multi-step form, guarantors, document vault with uploads, application status tracking |
| **Verification** | Loan-officer review of applicant details, documents and guarantors; verify or reject with remarks |
| **Field inspection** | Vehicle inspection form (condition, valuation, forced-sale value) for lease applications; inspection reports |
| **Credit assessment** | Income and employment checks, debt-to-income and CRIB notes, risk level, recommendation (approve / reject / refer to senior) |
| **Senior authorization** | Approval queue for referred and high-value applications with authorize / decline decisions |
| **Agreements** | Legal officer prepares and seals the agreement; agreement PDF generated with iText |
| **Down payment & disbursal** | Finance officer records down payments and releases funds, which creates an active facility |
| **Repayments** | Installment schedule generation, payment recording, borrower payment-slip upload and finance verification |
| **Collections** | Overdue installment tracking with a configurable grace period, delinquent-accounts desk, follow-up call log and history |
| **Dashboards** | Role-specific dashboards with pipeline status distribution, portfolio mix and work queues |
| **Notifications** | Real-time in-app notifications over WebSocket (STOMP / SockJS) |
| **Administration** | Staff user management (create, edit role, reset password, suspend) and system configuration parameters |
| **Security** | Stateless JWT authentication and role-based access control on every API endpoint |
| **UI** | Light / dark theme, responsive layout, loan calculator |

## User Roles

| # | Role | Main responsibilities |
|---|---|---|
| 1 | **Applicant** | Registers, applies for loans or leases, uploads documents, tracks status, views repayments and uploads payment slips |
| 2 | **Loan Officer** | Verifies new applications, documents and guarantors |
| 3 | **Field Officer** | Inspects and values vehicles for lease applications |
| 4 | **Credit Manager** | Performs credit risk assessment and makes or refers the credit decision |
| 5 | **Senior Manager** | Authorizes or declines referred and high-value facilities; views the portfolio |
| 6 | **Legal Officer** | Prepares and seals loan / lease agreements |
| 7 | **Finance Officer** | Records down payments, disburses funds, manages active facilities and verifies payment slips |
| 8 | **Credit Control Officer** | Tracks overdue installments and logs collection follow-ups |
| 9 | **Admin** | Manages staff accounts and system settings; views all applications |

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, Ant Design 5, Tailwind CSS 3, React Router 6, TanStack Query 5, Axios, Day.js, Lucide icons, STOMP.js + SockJS |
| **Backend** | Java 17, Spring Boot 3.2 (Web, Data JPA, Security, Validation, WebSocket), Hibernate, JJWT, iText 7, SpringDoc OpenAPI (Swagger UI), Lombok |
| **Database** | MySQL 8.0 (H2 in-memory for tests) |
| **Testing** | JUnit 5, Spring Boot Test, Spring Security Test, Vitest, React Testing Library |
| **Tooling** | Maven Wrapper, npm, Docker & Docker Compose, Nginx, Git |

## System Architecture

```
┌──────────────────────────┐        REST (JSON) /api/**        ┌─────────────────────────────┐
│  React SPA (Vite)        │  ───────────────────────────────▶ │  Spring Boot API            │
│  Ant Design + Tailwind   │        JWT Bearer token           │  Controllers → Services     │
│  Role-based routes/menus │  ◀─────────────────────────────── │  → JPA Repositories         │
│                          │   WebSocket /ws (STOMP) notices   │  Spring Security (JWT+RBAC) │
└──────────────────────────┘                                   └──────────────┬──────────────┘
                                                                              │ JPA / Hibernate
                                                                     ┌────────▼────────┐
                                                                     │   MySQL 8.0     │
                                                                     └─────────────────┘
```

- **Layered backend:** `controller` → `service` → `repository`, with DTOs for requests and responses and a global exception handler.
- **Security:** a JWT filter authenticates each request; `@PreAuthorize` rules restrict each endpoint to the roles allowed to use it.
- **API groups:** `/api/auth`, `/api/applications`, `/api/verification`, `/api/vehicle-inspections`, `/api/credit-assessment`, `/api/authorizations`, `/api/agreements`, `/api/down-payments`, `/api/disbursals`, `/api/facilities`, `/api/dashboard`, `/api/notifications`, `/api/admin/users`, `/api/admin/system-config`.
- **API docs:** Swagger UI at `http://localhost:8080/swagger-ui/index.html` when the backend is running.

## Business Workflow

Each application moves through tracked statuses, and each step is handled by a specific role:

```
Applicant          Loan Officer          Field Officer*        Credit Manager
DRAFT ─▶ SUBMITTED ─▶ UNDER_VERIFICATION ─▶ VERIFIED ─▶ UNDER_CREDIT_ASSESSMENT ─▶ PENDING_FIELD_INSPECTION ─▶ FIELD_INSPECTION_COMPLETED
                                                                         │
                                         Senior Manager (referred / high value)
                                         PENDING_SENIOR_APPROVAL ─▶ APPROVED  (or REJECTED)
                                                                         │
Legal Officer                      Finance Officer                       │
AGREEMENT_PENDING ─▶ AGREEMENT_VERIFIED ─▶ PENDING_DOWN_PAYMENT ─▶ PENDING_DISBURSAL ─▶ DISBURSED ─▶ Active facility
                                                                                                    │
                                              Repayments: installments PENDING / PAID / PARTIALLY_PAID / OVERDUE
                                              Credit Control: overdue tracking and follow-ups
```
\* Field inspection applies to vehicle-lease applications. Applications can also end as `REJECTED` or `CANCELLED`.

## Screenshots

All screenshots were taken from the running application at 1440 × 900 using **synthetic demo data only** (seeded demo accounts and fictional applicants). The full set, organised by role, is in [`Docs/screenshots/`](Docs/screenshots/).

### Portfolio highlights

| | |
|---|---|
| **Landing page** ![Landing page](Docs/screenshots/portfolio-highlights/landing-page-hero.png) | **Loan calculator** ![Loan calculator](Docs/screenshots/portfolio-highlights/loan-calculator.png) |
| **Loan application form** ![Loan application form](Docs/screenshots/portfolio-highlights/loan-application-form.png) | **Loan officer pipeline** ![Loan pipeline](Docs/screenshots/portfolio-highlights/loan-pipeline.png) |
| **Vehicle inspection form** ![Vehicle inspection form](Docs/screenshots/portfolio-highlights/vehicle-inspection-form.png) | **Credit risk assessment** ![Credit risk assessment](Docs/screenshots/portfolio-highlights/credit-risk-assessment.png) |
| **Portfolio analytics** ![Portfolio analytics](Docs/screenshots/portfolio-highlights/portfolio-analytics.png) | **Sealed agreement details** ![Sealed agreement](Docs/screenshots/portfolio-highlights/sealed-agreement-contract-details.png) |
| **Installment schedule** ![Installment schedule](Docs/screenshots/portfolio-highlights/installment-schedule-modal.png) | |

<!-- GALLERY:START -->
### Full screenshot gallery

<details>
<summary><b>Authentication & public site</b> (4)</summary>

**Landing page full**

![Landing page full](Docs/screenshots/01-authentication/landing-page-full.png)

**Landing page hero**

![Landing page hero](Docs/screenshots/01-authentication/landing-page-hero.png)

**Login page**

![Login page](Docs/screenshots/01-authentication/login-page.png)

**Registration page**

![Registration page](Docs/screenshots/01-authentication/registration-page.png)

</details>

<details>
<summary><b>Applicant</b> (17)</summary>

**Applicant dashboard**

![Applicant dashboard](Docs/screenshots/02-applicant/applicant-dashboard.png)

**Application credit appraisal tab**

![Application credit appraisal tab](Docs/screenshots/02-applicant/application-credit-appraisal-tab.png)

**Application details active facility**

![Application details active facility](Docs/screenshots/02-applicant/application-details-active-facility.png)

**Application guarantors tab**

![Application guarantors tab](Docs/screenshots/02-applicant/application-guarantors-tab.png)

**Application status history tab**

![Application status history tab](Docs/screenshots/02-applicant/application-status-history-tab.png)

**Application status tracking**

![Application status tracking](Docs/screenshots/02-applicant/application-status-tracking.png)

**Document upload modal**

![Document upload modal](Docs/screenshots/02-applicant/document-upload-modal.png)

**Document vault**

![Document vault](Docs/screenshots/02-applicant/document-vault.png)

**Loan application financing terms**

![Loan application financing terms](Docs/screenshots/02-applicant/loan-application-financing-terms.png)

**Loan application form**

![Loan application form](Docs/screenshots/02-applicant/loan-application-form.png)

**Loan calculator**

![Loan calculator](Docs/screenshots/02-applicant/loan-calculator.png)

**My applications**

![My applications](Docs/screenshots/02-applicant/my-applications.png)

**Payment slip upload modal**

![Payment slip upload modal](Docs/screenshots/02-applicant/payment-slip-upload-modal.png)

**Repayments installment schedule**

![Repayments installment schedule](Docs/screenshots/02-applicant/repayments-installment-schedule.png)

**Repayments payment receipts**

![Repayments payment receipts](Docs/screenshots/02-applicant/repayments-payment-receipts.png)

**Vehicle lease application form**

![Vehicle lease application form](Docs/screenshots/02-applicant/vehicle-lease-application-form.png)

**Vehicle lease financing terms**

![Vehicle lease financing terms](Docs/screenshots/02-applicant/vehicle-lease-financing-terms.png)

</details>

<details>
<summary><b>Loan Officer</b> (9)</summary>

**Application audit history**

![Application audit history](Docs/screenshots/03-loan-officer/application-audit-history.png)

**Customer verification money loan**

![Customer verification money loan](Docs/screenshots/03-loan-officer/customer-verification-money-loan.png)

**Customer verification vehicle lease**

![Customer verification vehicle lease](Docs/screenshots/03-loan-officer/customer-verification-vehicle-lease.png)

**Document verification in progress**

![Document verification in progress](Docs/screenshots/03-loan-officer/document-verification-in-progress.png)

**Guarantor management**

![Guarantor management](Docs/screenshots/03-loan-officer/guarantor-management.png)

**Loan officer dashboard**

![Loan officer dashboard](Docs/screenshots/03-loan-officer/loan-officer-dashboard.png)

**Loan pipeline search filter**

![Loan pipeline search filter](Docs/screenshots/03-loan-officer/loan-pipeline-search-filter.png)

**Loan pipeline**

![Loan pipeline](Docs/screenshots/03-loan-officer/loan-pipeline.png)

**Reject application modal**

![Reject application modal](Docs/screenshots/03-loan-officer/reject-application-modal.png)

</details>

<details>
<summary><b>Field Officer</b> (4)</summary>

**Assigned field visits**

![Assigned field visits](Docs/screenshots/04-field-officer/assigned-field-visits.png)

**Field officer dashboard**

![Field officer dashboard](Docs/screenshots/04-field-officer/field-officer-dashboard.png)

**Site inspection reports**

![Site inspection reports](Docs/screenshots/04-field-officer/site-inspection-reports.png)

**Vehicle inspection form**

![Vehicle inspection form](Docs/screenshots/04-field-officer/vehicle-inspection-form.png)

</details>

<details>
<summary><b>Credit Manager</b> (7)</summary>

**Completed assessment referred to senior**

![Completed assessment referred to senior](Docs/screenshots/05-credit-manager/completed-assessment-referred-to-senior.png)

**Credit assessment documents**

![Credit assessment documents](Docs/screenshots/05-credit-manager/credit-assessment-documents.png)

**Credit assessment guarantors**

![Credit assessment guarantors](Docs/screenshots/05-credit-manager/credit-assessment-guarantors.png)

**Credit assessment history**

![Credit assessment history](Docs/screenshots/05-credit-manager/credit-assessment-history.png)

**Credit manager dashboard**

![Credit manager dashboard](Docs/screenshots/05-credit-manager/credit-manager-dashboard.png)

**Credit risk assessment**

![Credit risk assessment](Docs/screenshots/05-credit-manager/credit-risk-assessment.png)

**Underwriting queue**

![Underwriting queue](Docs/screenshots/05-credit-manager/underwriting-queue.png)

</details>

<details>
<summary><b>Senior Manager</b> (6)</summary>

**Authorization review**

![Authorization review](Docs/screenshots/06-senior-manager/authorization-review.png)

**Final approval modal**

![Final approval modal](Docs/screenshots/06-senior-manager/final-approval-modal.png)

**Final rejection modal**

![Final rejection modal](Docs/screenshots/06-senior-manager/final-rejection-modal.png)

**Pending approvals queue**

![Pending approvals queue](Docs/screenshots/06-senior-manager/pending-approvals-queue.png)

**Portfolio analytics**

![Portfolio analytics](Docs/screenshots/06-senior-manager/portfolio-analytics.png)

**Senior manager dashboard**

![Senior manager dashboard](Docs/screenshots/06-senior-manager/senior-manager-dashboard.png)

</details>

<details>
<summary><b>Legal Officer</b> (5)</summary>

**Agreement management queue**

![Agreement management queue](Docs/screenshots/07-legal-officer/agreement-management-queue.png)

**Agreement preparation**

![Agreement preparation](Docs/screenshots/07-legal-officer/agreement-preparation.png)

**Agreement tab application view**

![Agreement tab application view](Docs/screenshots/07-legal-officer/agreement-tab-application-view.png)

**Legal dashboard**

![Legal dashboard](Docs/screenshots/07-legal-officer/legal-dashboard.png)

**Sealed agreement contract details**

![Sealed agreement contract details](Docs/screenshots/07-legal-officer/sealed-agreement-contract-details.png)

</details>

<details>
<summary><b>Finance Officer</b> (8)</summary>

**Disbursement records active facilities**

![Disbursement records active facilities](Docs/screenshots/08-finance-officer/disbursement-records-active-facilities.png)

**Down payment management**

![Down payment management](Docs/screenshots/08-finance-officer/down-payment-management.png)

**Execute disbursal modal**

![Execute disbursal modal](Docs/screenshots/08-finance-officer/execute-disbursal-modal.png)

**Finance dashboard**

![Finance dashboard](Docs/screenshots/08-finance-officer/finance-dashboard.png)

**Installment schedule modal**

![Installment schedule modal](Docs/screenshots/08-finance-officer/installment-schedule-modal.png)

**Loan disbursement queue**

![Loan disbursement queue](Docs/screenshots/08-finance-officer/loan-disbursement-queue.png)

**Payment slip verifications**

![Payment slip verifications](Docs/screenshots/08-finance-officer/payment-slip-verifications.png)

**Record down payment modal**

![Record down payment modal](Docs/screenshots/08-finance-officer/record-down-payment-modal.png)

</details>

<details>
<summary><b>Credit Control Officer</b> (4)</summary>

**Credit control dashboard**

![Credit control dashboard](Docs/screenshots/09-credit-control/credit-control-dashboard.png)

**Follow up history records**

![Follow up history records](Docs/screenshots/09-credit-control/follow-up-history-records.png)

**Log follow up modal**

![Log follow up modal](Docs/screenshots/09-credit-control/log-follow-up-modal.png)

**Overdue delinquent accounts**

![Overdue delinquent accounts](Docs/screenshots/09-credit-control/overdue-delinquent-accounts.png)

</details>

<details>
<summary><b>Admin</b> (7)</summary>

**Add staff member modal**

![Add staff member modal](Docs/screenshots/10-admin/add-staff-member-modal.png)

**Admin dashboard**

![Admin dashboard](Docs/screenshots/10-admin/admin-dashboard.png)

**All applications**

![All applications](Docs/screenshots/10-admin/all-applications.png)

**Role management edit user**

![Role management edit user](Docs/screenshots/10-admin/role-management-edit-user.png)

**System settings**

![System settings](Docs/screenshots/10-admin/system-settings.png)

**User management**

![User management](Docs/screenshots/10-admin/user-management.png)

**User search filter**

![User search filter](Docs/screenshots/10-admin/user-search-filter.png)

</details>

<details>
<summary><b>Shared features</b> (5)</summary>

**Collapsed sidebar**

![Collapsed sidebar](Docs/screenshots/11-shared-features/collapsed-sidebar.png)

**Dark mode dashboard**

![Dark mode dashboard](Docs/screenshots/11-shared-features/dark-mode-dashboard.png)

**Mobile responsive view**

![Mobile responsive view](Docs/screenshots/11-shared-features/mobile-responsive-view.png)

**Notifications panel**

![Notifications panel](Docs/screenshots/11-shared-features/notifications-panel.png)

**Profile menu**

![Profile menu](Docs/screenshots/11-shared-features/profile-menu.png)

</details>
<!-- GALLERY:END -->

## Getting Started

### Prerequisites

- Java 17 (JDK)
- Node.js 18+ and npm
- MySQL 8.0 running locally (default `localhost:3306`)

### 1. Clone

```bash
git clone https://github.com/Ravindu345/Web-Based-Loan-and-Leasing-Management-System.git
cd Web-Based-Loan-and-Leasing-Management-System
```

### 2. Database configuration

The database `loan_management_db` is created automatically on first start (`createDatabaseIfNotExist=true`), and Hibernate creates or updates the schema.

Give the backend your MySQL credentials in **one** of these ways:

- **Environment variables:** `DB_USERNAME`, `DB_PASSWORD` (and optionally `DB_URL`), or
- **Local config file (gitignored):** copy `backend/src/main/resources/application-local.yml.example` to `application-local.yml` in the same folder and fill in your values. Environment variables still take precedence.

### 3. Backend

```bash
cd backend
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8080`. On first start it seeds demo accounts for all nine roles and sample applications at every workflow stage.

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app opens on `http://localhost:5173`. The Vite dev server proxies `/api` and `/ws` to the backend.

### Demo accounts

The login page has one-click demo buttons for every role. The usernames and passwords are defined in `backend/src/main/java/com/smartline/loan/config/DataInitializer.java`. They are **for local demonstration only**: change or remove them before any real deployment.

## Environment Variables

| Variable | Used by | Default | Purpose |
|---|---|---|---|
| `DB_URL` | backend | `jdbc:mysql://localhost:3306/loan_management_db?...` | JDBC connection URL |
| `DB_USERNAME` | backend | `root` | Database user |
| `DB_PASSWORD` | backend | *(empty)* | Database password |
| `JWT_SECRET` | backend | development-only value in `application.yml` | HMAC key for signing JWTs. **Always set your own long random value outside local development.** |
| `UPLOAD_DIR` | backend | `./uploads/documents` | Where uploaded documents and generated agreement PDFs are stored |
| `MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD`, `MYSQL_USER`, `MYSQL_PASSWORD` | Docker Compose | see `.env.example` | MySQL container setup |
| `DB_PORT`, `BACKEND_PORT`, `FRONTEND_PORT` | Docker Compose | `3307`, `8080`, `80` | Host port mapping |

Templates with placeholder values: [`.env.example`](.env.example) (Docker Compose), [`backend/.env.example`](backend/.env.example) and `backend/src/main/resources/application-local.yml.example`. Never commit real `.env` or `application-local.yml` files; both are gitignored.

## Running with Docker

```bash
cp .env.example .env          # then replace the placeholder values
docker compose up --build -d
```

| Service | URL |
|---|---|
| Frontend (Nginx) | http://localhost |
| Backend API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| MySQL | localhost:3307 |

Stop with `docker compose down` (add `-v` to also delete the database volume).

## Testing

```bash
# Backend: unit, controller, state-machine and loan-lifecycle integration tests (H2 in-memory DB)
cd backend
./mvnw test

# Frontend: component tests (Vitest + React Testing Library)
cd frontend
npm test

# Production build of the frontend
npm run build
```

## Project Structure

```
Web-Based-Loan-and-Leasing-Management-System/
├── backend/                         Spring Boot REST API
│   ├── src/main/java/com/smartline/loan/
│   │   ├── config/                  Security, WebSocket, OpenAPI, demo data seeding
│   │   ├── controller/              REST endpoints (21 controllers)
│   │   ├── dto/                     Request / response objects
│   │   ├── entity/                  JPA entities and status enums
│   │   ├── exception/               Custom exceptions, global handler
│   │   ├── repository/              Spring Data JPA repositories
│   │   ├── security/                JWT filter, token provider, user principal
│   │   └── service/                 Business logic (workflow, assessment, schedules, PDFs)
│   ├── src/main/resources/          application.yml, Docker profile, local-config template
│   ├── src/test/                    JUnit tests
│   └── Dockerfile
├── frontend/                        React + Vite single-page app
│   ├── src/
│   │   ├── api/                     Axios API clients per module
│   │   ├── components/              Shared UI (StatCard, StatusBadge, modals, landing page)
│   │   ├── contexts/                Auth, theme and notification state
│   │   ├── layouts/                 Dashboard layout, sidebar, header
│   │   ├── pages/                   Pages grouped by role
│   │   ├── routes/                  Route table and protected routes
│   │   └── styles/                  Tailwind and Ant Design theme
│   ├── nginx.conf
│   └── Dockerfile
├── Docs/                            Implementation plan, walkthroughs, screenshots
├── docker-compose.yml
├── .env.example
└── Makefile                         Shortcuts: make server / client / build / test
```

## Team & My Contribution

This system was developed as a **4-member university group project**; the application code is the result of shared team work.

**My contribution (Ravindu):**

- Credit Risk Assessment module
- Requirements analysis
- SRS and UML documentation
- Database design
- Software testing
- Team coordination

## License

Released under the [MIT License](LICENSE).
