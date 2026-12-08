# MarketPulse — High-Level Architecture

> **Status:** Proposed architecture  
> **Document type:** High-Level Design (HLD)  
> **Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)  
> **Scope:** Educational B2B sales and marketing intelligence platform

## 1. Purpose and scope

MarketPulse is a B2B sales and marketing intelligence platform for maintaining target-company accounts, managing contacts and leads, recording engagement, calculating buying intent, coordinating campaigns, and monitoring performance.

This document describes the logical architecture, major components, data boundaries, integrations, workflows, and cross-cutting requirements. It is an architectural proposal derived from the project requirements; it does not claim that these components are already implemented.

The project is inspired by account-based marketing and go-to-market platforms. It is an educational implementation, not a replication of a commercial anonymous-visitor identification or company-enrichment product.

## 2. Architectural goals

- Provide a maintainable full-stack application using the MERN stack.
- Separate presentation, HTTP/API handling, business logic, and persistence.
- Enforce authentication and role-based authorization on the server.
- Keep intent scoring and other business rules in backend services.
- Support account, contact, lead, activity, campaign, analytics, task, and notification workflows.
- Provide searchable, filterable, sortable, paginated company and lead views.
- Keep the design extensible for optional AI capabilities.

### 2.1 Quality attributes

| Attribute | Architectural response |
| --- | --- |
| Security | Password hashing, JWT validation, backend authorization, input validation, secret management |
| Maintainability | Feature-oriented routes/controllers/services/models with shared middleware and utilities |
| Performance | Server-side pagination, targeted indexes, aggregation pipelines, debounced search |
| Reliability | Centralized error handling, validation, duplicate-event protection, persistent notifications |
| Usability | Responsive React UI, reusable components, loading/error/success states |
| Extensibility | Isolated services for scoring, analytics, campaigns, notifications, and optional AI |

## 3. System context

### 3.1 External actors

- **Admin:** manages users, roles, settings, and application-wide visibility.
- **Sales Manager:** oversees representatives, assigns accounts/leads, and monitors sales performance.
- **Sales Representative:** works assigned accounts and leads, records interactions, and manages follow-ups.
- **Marketing Manager:** defines target audiences, manages campaigns, and reviews campaign results.
- **Demonstration website visitor:** interacts with the fictional ERP website; tracked events are sent to the MarketPulse API.

### 3.2 Context diagram

```mermaid
flowchart LR
    Admin[Admin]
    SM[Sales Manager]
    SR[Sales Representative]
    MM[Marketing Manager]
    Visitor[Demo Website Visitor]

    UI[MarketPulse React Web App]
    Demo[ERP Demonstration Website]
    API[MarketPulse Express REST API]
    DB[(MongoDB)]
    RT[Socket.IO Notifications]

    Admin --> UI
    SM --> UI
    SR --> UI
    MM --> UI
    Visitor --> Demo
    UI <-->|HTTPS / JSON| API
    Demo -->|Activity events| API
    API <-->|Mongoose| DB
    API -->|Notification events| RT
    RT -->|Live updates| UI
```

The React application is the primary interface for authenticated business users. The separate demonstration website emits activity events to the backend. The backend is the authority for permissions, persistence, intent scoring, and analytics.

## 4. High-level application architecture

MarketPulse follows a layered client-server architecture.

```mermaid
flowchart TB
    subgraph Client["Client layer"]
      React[React application]
      Router[React Router]
      Components[Pages and reusable UI components]
      State[Application state and API client]
      Demo[ERP demonstration website / tracking client]
      React --> Router
      React --> Components
      React --> State
    end

    subgraph Server["Application layer — Node.js / Express"]
      Routes[REST API routes]
      Auth[Authentication and authorization middleware]
      Controllers[Controllers]
      Services[Business services]
      Validation[Request validation]
      Errors[Central error handler]
      Routes --> Auth
      Auth --> Validation
      Validation --> Controllers
      Controllers --> Services
      Routes --> Errors
      Controllers --> Errors
      Services --> Errors
    end

    subgraph Data["Persistence layer"]
      Models[Mongoose models and schemas]
      Mongo[(MongoDB)]
      Models --> Mongo
    end

    subgraph Realtime["Realtime channel"]
      Socket[Socket.IO server]
    end

    State <-->|HTTPS / JSON| Routes
    Demo -->|Activity API| Routes
    Services --> Models
    Services --> Socket
    Socket -->|Authorized user events| React
```

### 4.1 Layer responsibilities

**Presentation layer — React**
- Renders role-aware pages and reusable components.
- Handles navigation, forms, client-side validation, loading states, and user feedback.
- Calls backend endpoints through Axios or Fetch.
- Uses React Router for navigation and protected-page experience.
- Displays dashboard metrics and charts using Recharts or Chart.js.
- Treats client-side role checks as a usability feature only; they are not a security boundary.

**API layer — Express**
- Exposes versionable REST endpoints under `/api`.
- Parses requests, applies authentication/authorization middleware, validates inputs, and maps requests to controllers.
- Returns consistent JSON responses and HTTP status codes.

**Business layer — services**
- Implements account, contact, lead, activity, intent scoring, campaign, analytics, task, and notification rules.
- Owns transactional sequencing and cross-module orchestration.
- Keeps business rules out of route definitions and UI components.

**Persistence layer — MongoDB and Mongoose**
- Stores users, companies, contacts, leads, activities, campaigns, campaign-account associations, tasks, and notifications.
- Enforces schema-level validation and timestamps.
- Uses references for relationships and indexes for common filters and lookups.

**Realtime layer — Socket.IO**
- Delivers authorized live notifications to connected users.
- MongoDB remains the durable record of notifications; socket delivery is not the source of truth.

## 5. Module architecture

### 5.1 Authentication and user management
- Supports registration, login, logout, profile updates, and password changes.
- Hashes passwords with bcrypt; never stores plaintext passwords.
- Issues and verifies JWTs.
- Applies authentication middleware to protected APIs and role/ownership checks to restricted operations.
- Supports Admin, Sales Manager, Sales Representative, and Marketing Manager roles.

### 5.2 Company and account management
- Provides company create, read, update, delete/archive, search, filter, sort, and pagination operations.
- Stores company identity, website, industry, location, employee count, annual revenue, size, status, and calculated intent score.
- Serves as the central account record linked to contacts, leads, activities, and campaigns.

### 5.3 Contact and lead management
- Supports multiple contacts per company.
- Associates leads with a company and, where available, a contact.
- Assigns leads to sales representatives.
- Supports the required lead stages: New, Contacted, Qualified, Proposal, Negotiation, Converted, and Lost.
- Records notes and follow-up scheduling.

### 5.4 Website activity and visitor tracking
- The fictional ERP demonstration website contains homepage, product, pricing, about, contact, and brochure-download experiences.
- The tracking client sends events to the activity API.
- Activity records include company ID or visitor ID, event type, page, timestamp, session identifier, and optional metadata.
- A contact-form enquiry records an activity and may optionally create a lead.
- For the educational scope, visitor identity may be simulated or associated through a demonstration form. Commercial-grade anonymous identification and IP-based company enrichment are out of scope.

### 5.5 Buying intent scoring
- A backend scoring service processes accepted activity events.
- Initial event weights are: homepage +5, product page +10, pricing page +20, brochure download +15, contact submission +30, repeated visit +10.
- The total is normalized to a maximum score of 100.
- Classifications are Low Intent (0–39), Medium Intent (40–69), and High Intent (70–100).
- The service updates the company score and exposes score breakdowns for company details.
- Event identifiers/idempotency checks prevent accidental duplicate processing.

### 5.6 Marketing campaign management
- Marketing Managers create, edit, archive/delete, and monitor campaigns.
- Audience criteria include industry, location, minimum intent score, and company size.
- Selected target companies are associated through CampaignAccounts.
- Campaign status is Draft, Active, or Completed.
- Campaign performance includes targeted companies/contacts, enquiries, converted leads, and conversion rate.
- Email delivery and advertising integrations are not mandatory; engagement may be simulated or recorded through the demonstration website.

### 5.7 Analytics dashboard
- Provides authorized, database-backed metrics: total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate, and revenue pipeline.
- Provides charts for leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies, and representative performance.
- Uses MongoDB aggregation pipelines for grouped and time-based analytics.
- Applies role and data-scope filters before returning results.

### 5.8 Task management and notifications
- Supports task creation, assignment, company/lead association, due dates, status changes, completion, and pending/overdue views.
- Task states are Pending, In Progress, Completed, and Overdue.
- Generates notifications for high-intent accounts, lead assignments, approaching task due dates, lead status changes, and campaign target milestones.
- Persists notification records in MongoDB and emits real-time updates through Socket.IO.

## 6. Data architecture

### 6.1 MongoDB collections

| Collection | Responsibility | Key relationships |
| --- | --- | --- |
| Users | User identity, credentials, role, profile | Assigned leads/tasks; created campaigns |
| Companies | Target business accounts and intent score | Parent of contacts; linked to leads, activities, campaigns, tasks |
| Contacts | People associated with companies | References Companies |
| Leads | Sales opportunities and pipeline state | References Companies, Contacts, and assigned Users |
| Activities | Website and engagement events | References Companies where identified; may carry visitor/session IDs |
| Campaigns | Campaign definition, audience criteria, dates, status | Created by a User |
| CampaignAccounts | Campaign-to-company association | References Campaigns and Companies |
| Tasks | Follow-up work and due dates | Assigned User; optional Company/Lead |
| Notifications | Durable user notifications | References recipient User and optional related records |

### 6.2 Relationship overview

```mermaid
erDiagram
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ CAMPAIGNS : creates
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : generates
    CONTACTS ||--o{ LEADS : associated_with
    COMPANIES ||--o{ ACTIVITIES : records
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
    COMPANIES ||--o{ TASKS : related_to
    LEADS ||--o{ TASKS : followed_up_by
```

The diagram expresses logical relationships. Exact field names, optionality, deletion behavior, and cardinalities must be finalized during detailed database design.

### 6.3 Data design principles
- Use Mongoose schemas with required fields, types, validation, and timestamps.
- Use ObjectId references for related entities where appropriate.
- Avoid unnecessary duplication; use embedding only for bounded data that is naturally owned by a parent.
- Index frequently filtered or joined fields, such as company name, industry, location, status, intent score, lead owner/status, activity company/timestamp, task assignee/due date, and notification recipient/read state.
- Consider compound indexes based on actual query patterns and validate them with query profiling.
- Define retention, archival, and cascade/soft-delete behavior explicitly before production use.

## 7. Backend component and API structure

Suggested backend organization:

```text
backend/
  config/          # database and environment configuration
  models/          # Mongoose schemas
  routes/          # Express route declarations
  controllers/     # HTTP request/response coordination
  services/        # business logic and orchestration
  middleware/      # authentication, authorization, validation, errors
  utils/           # shared helpers
  app.js           # Express app and middleware registration
  server.js        # server startup and Socket.IO initialization
```

### 7.1 Initial API surface

| Area | Example endpoints | Purpose |
| --- | --- | --- |
| Authentication | `POST /api/auth/register`, `POST /api/auth/login` | Account access |
| Users | `GET /api/users` | User administration (role-restricted) |
| Companies | `GET/POST /api/companies`, `GET/PUT/DELETE /api/companies/:id` | Account CRUD and listing |
| Contacts | `GET/POST /api/contacts` | Contact management |
| Leads | `GET/POST /api/leads`, `PUT /api/leads/:id` | Lead lifecycle |
| Activities | `GET/POST /api/activities` | Record and inspect engagement |
| Campaigns | `GET/POST /api/campaigns` | Campaign management |
| Tasks | `GET/POST /api/tasks` | Follow-up management |
| Notifications | `GET /api/notifications` | Notification history |
| Analytics | `GET /api/analytics/dashboard` | Dashboard metrics |

Additional endpoints may be introduced for details, updates, filtering, pagination, campaign-account associations, profile operations, and notification state changes. All endpoints must validate inputs and enforce authorization.

### 7.2 API conventions
- Use JSON request and response bodies.
- Use appropriate HTTP methods and status codes.
- Keep route handlers thin; delegate business operations to services.
- Validate ObjectIds and request payloads before database operations.
- Return consistent error structures without exposing stack traces or secrets.
- Apply pagination and bounded result sizes to collection endpoints.

## 8. Key end-to-end workflows

### 8.1 Account engagement to prioritized lead

1. A visitor interacts with the ERP demonstration website.
2. The tracking client submits an activity event to the activity API.
3. The API validates the event and resolves the simulated company/visitor association.
4. The activity service persists the event and rejects duplicate event processing.
5. The intent scoring service recalculates and normalizes the company score.
6. The company record is updated with its latest score and classification.
7. If a configured high-intent condition is met, a notification is persisted and emitted to authorized users.
8. Sales users review the company timeline and create or update a lead.
9. A Sales Manager can assign the lead to a representative; the representative records progress and follow-up tasks.

### 8.2 Campaign targeting and measurement

1. A Marketing Manager defines audience criteria.
2. The campaign service queries companies matching the criteria.
3. Selected companies are associated with the campaign through CampaignAccounts.
4. Campaign activity/enquiries and lead outcomes are recorded.
5. Analytics aggregates targeted accounts, contacts, enquiries, converted leads, and conversion rate.

### 8.3 Task reminder and notification

1. A user creates a task and assigns an owner and due date.
2. The task is persisted with its status and optional company/lead reference.
3. A scheduled application process or task-checking job identifies approaching due dates and overdue tasks.
4. A notification is stored and, when the recipient is connected, emitted through Socket.IO.
5. The recipient can review the notification and update the task.

The scheduling mechanism and reminder window are implementation decisions to finalize; they are not prescribed by the current project brief.

## 9. Authentication and security architecture

- Hash passwords with bcrypt and never return password hashes in API responses.
- Issue signed JWTs after successful authentication and validate them on protected API requests.
- Keep signing secrets and database credentials in environment variables; provide only a sanitized `.env.example`.
- Enforce role-based authorization in backend middleware/services for every protected operation.
- Enforce record ownership and team scope, not merely broad role membership.
- Validate and sanitize user-controlled input; validate MongoDB ObjectIds.
- Configure CORS for known frontend origins and use HTTPS in deployed environments.
- Apply sensible request-size limits and rate limits to authentication and public event-ingestion endpoints.
- Avoid logging passwords, tokens, secrets, or unnecessary personal data.
- Restrict Socket.IO subscriptions and emissions to authenticated, authorized users.
- Treat client-side route guards as convenience only; backend checks are mandatory.

## 10. Deployment view

A simple deployment topology suitable for the project is:

```mermaid
flowchart TB
    Browser[User browser]
    Static[React build / static hosting]
    App[Node.js + Express API]
    Socket[Socket.IO endpoint]
    Atlas[(MongoDB Atlas or managed MongoDB)]
    Demo[ERP demo website]

    Browser --> Static
    Static -->|HTTPS REST| App
    Browser <-->|WebSocket / polling| Socket
    Socket --- App
    Demo -->|HTTPS event API| App
    App <-->|TLS database connection| Atlas
```

Deployment responsibilities:
- Build and host the React frontend as static assets.
- Run the Express API and Socket.IO endpoint in a Node.js-compatible hosting environment.
- Use MongoDB Atlas or a secured MongoDB deployment.
- Configure environment-specific origins, database connection strings, JWT secrets, and ports outside source control.
- Use separate development and production configuration.
- Configure logs and health checks; back up production data and document restore procedures.

The exact hosting provider, CI/CD platform, domain, and production sizing are not specified by the project requirements and remain deployment decisions.

## 11. Observability, error handling, and testing

- Centralize Express error handling and use consistent HTTP status codes.
- Record structured operational logs while excluding credentials and tokens.
- Monitor API availability, latency, failed requests, database connectivity, and background reminder failures.
- Test authentication and role boundaries, CRUD workflows, event ingestion, duplicate-event handling, scoring boundaries, campaign filters, analytics calculations, task reminders, and notification delivery.
- Use Postman for API verification and test frontend behavior for loading, empty, success, and failure states.
- Verify analytics against known fixture data and test score normalization at the 0 and 100 boundaries.

## 12. Optional AI extension points

The following are optional extensions, not prerequisites for the core architecture:
- AI-powered account activity summaries.
- AI sales assistant recommendations.
- Natural-language company search translated into validated filters.
- Advanced intent scoring using frequency, recency, company size, interactions, and conversion history.
- AI campaign description/content generation.

AI capabilities should be isolated behind backend services. They must not bypass authorization or expose one user's data to another. Provider choice, model, data-sharing policy, cost controls, and fallback behavior require separate decisions before implementation.

## 13. Architectural decisions and rationale

| Decision | Rationale |
| --- | --- |
| MERN stack | Required primary technology stack and shared JavaScript ecosystem |
| REST API between clients and backend | Clear separation and straightforward testing with Postman |
| Layered backend with services | Keeps business logic independent of HTTP routing |
| MongoDB with Mongoose | Required document database with schema validation and references |
| Backend-owned intent scoring | Prevents client tampering and keeps score rules consistent |
| Socket.IO plus persisted notifications | Supports live delivery without losing notification history |
| Aggregation-based analytics | Computes metrics from actual database records |
| Simulated visitor/company association | Fits educational scope without commercial-grade identity enrichment |

## 14. Assumptions, constraints, and open decisions

### Assumptions and constraints
- The primary application is a MERN full-stack web application.
- The eight required business modules are the core delivery scope.
- The demonstration website is a separate event source.
- Visitor/company identity can be simulated or explicitly supplied.
- Campaign delivery integrations are not required for the educational implementation.
- AI features are optional extensions.

### Decisions to finalize during low-level design
1. JWT lifetime, refresh-token strategy, and client token storage.
2. Exact role-to-action permission matrix and record-level visibility rules.
3. Final Mongoose fields, unique constraints, indexes, and deletion/archival semantics.
4. Whether intent score is recomputed from all events or incrementally maintained, and how score decay/reset is handled (the brief specifies weights and a 100-point cap but not decay).
5. Exact duplicate-event key and idempotency retention policy.
6. Reminder scheduling mechanism and notification timing.
7. Campaign conversion attribution rules and revenue-pipeline calculation.
8. Deployment provider, CI/CD, monitoring, backups, and retention policies.
9. AI provider and privacy controls if optional AI features are selected.

## 15. Traceability to project requirements

This HLD maps to the project's eight required modules: authentication/user management; company/account management; contact/lead management; website activity/visitor tracking; buying intent scoring; marketing campaign management; analytics dashboard; and task management/notifications. It also covers the stated MERN stack, nine MongoDB collections, REST API structure, role model, security, non-functional requirements, optional AI extensions, and staged deployment/testing expectations.

---
**End of document**
