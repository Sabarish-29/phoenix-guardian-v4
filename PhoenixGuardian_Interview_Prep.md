# Phoenix Guardian — TCS Digital Interview Prep

> **Use this as a proof-of-concept story, not as a production-healthcare claim.** The repository itself says the platform is not production-ready, uses synthetic/demo data in places, and has not had clinical validation. Be proud of the engineering, but be precise about what is implemented versus proposed.

## 1. Problem Statement

Clinical staff often have to document a visit, select billing codes, review medications, and decide what to do next while caring for a patient. Phoenix Guardian explores how an AI-assisted workflow can reduce that administrative burden.

- **Documentation burden:** A clinician can provide encounter information or a transcript and receive a draft **SOAP note** (Subjective, Objective, Assessment, Plan) for review.
- **Coding errors and delay:** The coding component suggests **ICD-10** diagnosis and **CPT** procedure codes from clinical documentation; it does not submit a claim.
- **Drug-safety risk:** The safety component compares medication pairs against a small built-in interaction map and can request an LLM safety summary.
- **Delayed decisions:** The clinical-decision component provides risk-score calculations and draft guideline-oriented recommendations, marked as needing physician review.

This is a genuine healthcare pain point: documentation creates cognitive load and burnout; incorrect coding can cause denials or compliance issues; missed interactions can harm patients. The intended beneficiaries are **clinicians** (less clerical work), **hospitals** (more consistent workflows and auditability), **billing teams** (draft coding support), and ultimately **patients** (safer, better-reviewed care). It is an assistant, never an autonomous clinician.

## 2. Project Overview

### 30-second elevator pitch

“Phoenix Guardian is a full-stack healthcare proof of concept that turns encounter data into reviewable clinical assistance. A React and TypeScript interface calls FastAPI APIs for SOAP-note drafting, medication-safety checks, coding suggestions, and related decision-support features. Python agents use a Groq-hosted LLM with Ollama as a local fallback, while PostgreSQL models users, encounters, SOAP notes, and audit records. The key design idea is to split jobs among specialists and keep a clinician in the approval loop rather than asking one AI call to do everything.”

### Architecture actually present in the repository

```text
React 18 + TypeScript SPA (phoenix-ui)
  pages: login, dashboard, create/review encounter, SOAP generator, V5 views
  Axios interceptor adds Bearer JWT; React Query + Zustand manage client/server state
                         | REST (/api/v1/*), a few WebSocket routes
                         v
FastAPI (phoenix_guardian/api/main.py)
  auth, encounters, agent endpoints, orchestration, transcription,
  security/PQC, feedback, learning, V5 feature routes
             |                 |                       |
             v                 v                       v
  agent implementations   SQLAlchemy ORM          Unified AI service
  (Python)                 PostgreSQL              Groq -> Ollama fallback
  + mock/demo paths        users/encounters/       (some legacy code says Claude)
                            SOAP/audit/...                 
             |
             +-- optional/partly wired infrastructure: Redis, Temporal,
                 Celery, FHIR connectors, monitoring, Docker/Kubernetes
```

### End-to-end workflow

There are **three overlapping workflow implementations**, so describe the first one as the main demo path and do not imply they are one perfectly unified pipeline.

1. In the classic encounter path, a logged-in user posts an MRN, transcript, encounter type, and provider ID to `POST /api/v1/encounters/`.
2. `EncounterOrchestrator` first uses the newer **SafetyAgent** to screen the transcript for unsafe/prompt-injection patterns, then the newer **NavigatorAgent** to load a patient record from a local mock JSON data source, then the newer **ScribeAgent** to draft SOAP sections.
3. The response is an in-memory/demo-style encounter result with note sections, reasoning, model name, timing, and a pending-review status. The clinician can review/edit/sign related database-backed note endpoints.
4. Separate authenticated REST endpoints invoke the second-generation **Scribe**, **Safety**, **Coding**, **Navigator**, **Sentinel**, and other agents independently. These provide the résumé-relevant documentation, code suggestion, medication check, and decision-support features.
5. A separate 10-agent `AgentOrchestrator` and a Temporal SAGA workflow are also present. They are ambitious implementations, but their current method contracts and storage activities need integration fixes before being claimed as a verified end-to-end production flow.

## 3. Multi-Agent Architecture Deep-Dive

### The design in plain language

Think of the agents as a hospital team: a **scribe** drafts the note, a **pharmacist/safety specialist** checks medications, a **coder** suggests billing vocabulary, and a **navigator** identifies next steps. A coordinator hands the same encounter context to each specialist and aggregates their answers; it is not a group of agents freely chatting with each other.

### Main implementations and how they communicate

| Implementation | Input → output | Communication and status |
|---|---|---|
| `agents/safety_agent.py` — **SafetyAgent** | Transcript/context → `AgentResult` containing threat detections, `is_safe`, severity, and reasoning. It scans patterns such as prompt injection. | Used first by `api/utils/orchestrator.py` through `execute(context)`. This is **input-security validation**, not the medication-interaction checker. |
| `agents/navigator_agent.py` — **NavigatorAgent** | MRN/optional requested fields → patient demographics, conditions, medications, allergies, vitals, labs and timestamp. | Used second by `EncounterOrchestrator` through `execute`. It reads `phoenix_guardian/data/mock_patients.json` and keeps an **in-memory Python cache**. FHIR is described as a later phase, not the active path. |
| `agents/scribe_agent.py` — **ScribeAgent** | Transcript plus assembled patient history → SOAP text, four structured sections, model name, token count, reasoning. | Used third by `EncounterOrchestrator` through `execute`. It validates and parses the response; its base class standardizes timing and errors in `AgentResult`. |
| `agents/scribe.py` — **ScribeAgent** | Chief complaint, vitals, symptoms, exam findings → SOAP note and regex-extracted ICD codes. | Invoked directly by `/api/v1/agents/scribe/generate-soap`. It uses the other base class, `agents/base.py`, and is distinct from `scribe_agent.py`. |
| `agents/safety.py` — **SafetyAgent** | Medication list → known pair interactions, optional AI narrative, overall severity. | Invoked directly by `/api/v1/agents/safety/check-interactions`; the local interaction set is only five example pairs, so it is a demonstration, not a drug database. |
| `agents/coding.py` — **CodingAgent** | Clinical note/procedures → ICD-10/CPT suggestions with source/confidence labels. | Direct endpoint `/api/v1/agents/coding/suggest-codes`; combines regex parsing of LLM text with a small common-diagnosis map. |
| `agents/navigator.py` — **NavigatorAgent** | Encounter status/type/pending items → 3–5 ranked next steps. | Direct endpoint; this is workflow advice, distinct from `navigator_agent.py`, which retrieves mock EHR history. |
| `agents/sentinel.py` — **SentinelAgent** | User input/context → threat flag, type, confidence, method. | Direct endpoint and Temporal activity. It checks regex patterns first, optionally a saved ML model, then an LLM; detected events are best-effort logged. |
| `agents/clinical_decision.py` — **ClinicalDecisionAgent** | Action + clinical factors → treatment draft, differential, or a supported risk score. | Direct endpoints. Deterministic calculations exist for CHA2DS2-VASc, HEART, Wells, and CURB-65; treatment/differential output is LLM JSON with a fallback disclaimer. |
| `agents/fraud.py` — **FraudAgent** | Procedure/billed codes, duration, documented elements → billing-risk assessment. | Called by the 10-agent and Temporal designs after coding. |
| `agents/order_management.py` — **OrderManagementAgent** | Action and clinical context → suggested labs, imaging, or prescription draft. | Direct agent endpoints. It is decision support, not an EHR order submitter. |
| `agents/pharmacy.py` — **PharmacyAgent** | Medication/formulary/prescription request → formulary, prior-auth, e-prescribing, or DUR result. | Direct endpoints; includes demo-oriented message construction and LLM-powered DUR. |
| `agents/deception_detection.py` — **DeceptionDetectionAgent** | Transcript + history → consistency/malingering/drug-seeking analysis. | Optional supplementary agent in the 10-agent coordinator. This is a sensitive feature; never present it as a clinical truth detector. |

### Other distinct agent-like components found in code

These are real source files, but they are **not all registered in the main 10-agent coordinator**. Present them as extensions/prototypes only if asked.

| Component (file) | Purpose in the codebase |
|---|---|
| `ReadmissionAgent` (`readmission.py`) | Local XGBoost-style 30-day readmission-risk wrapper; repository documentation says its model uses synthetic data. |
| `OrdersAgent` (`orders_agent.py`) | A second, more detailed orders implementation with validation/cost concepts; separate from `OrderManagementAgent`. |
| `SentinelQAgent` (`sentinel_q_agent.py`) | Security/threat-intelligence decision component, distinct from the clinical `SentinelAgent`. |
| `SentinelQDeceptionPipeline` / `SentinelQDeceptionBridge` | Security honeytoken/deception integration helpers, not ordinary clinical agents. |
| `ZebraHunterAgent` | Rare-disease pattern matching and recommendation generation; uses OrphaData configuration and LLM fallback logic. |
| `TreatmentShadowAgent` | Detects declining treatment/lab trends and uses OpenFDA/LLM-oriented alerts. |
| `SilentVoiceAgent` | ICU/non-verbal patient vital-signal monitoring and alert narration. |
| `TelehealthAgent` | Telehealth encounter, consent, transcript, and follow-up support; backed by consent/exam/follow-up helper classes. |
| `RiskStratifier` | Patient risk grouping and intervention suggestions. |
| `CareGapAnalyzer` | Identifies preventive-care or plan gaps from guideline-like rules. |
| `PriorAuthAgent` | Insurance authorization requirement/form/approval-likelihood support. |
| `QualityAgent` | Quality-measure flags and results. |
| `PopulationHealthAgent` | Population-level risk/care-gap/quality summary. |
| `PopulationHealthReporter` | Report renderer used by population-health features, not a conversational AI agent. |
| `CrossAgentCorrelator` | Combines findings from agents to surface correlations. |
| `QualityMetricsEngine` | Quality-program/measure calculation engine, a support component rather than an autonomous agent. |

**Important accuracy point:** the README advertises **35 agents**, but the repository has duplicate generations and several helper/engine classes. There is no single runtime registry that instantiates all 35. The central `AgentOrchestrator` registers **10** only.

### Central coordinator and sequencing

`orchestration/agent_orchestrator.py` registers these ten: `scribe`, `safety`, `navigator`, `coding`, `sentinel`, `orders`, `deception`, `fraud`, `clinical_decision`, and `pharmacy`.

```text
Configured AgentOrchestrator
  Phase 1: sentinel + safety                 (parallel, critical)
  Phase 2: scribe + coding + clinical_decision (parallel, non-critical)
  Phase 3: fraud + orders + pharmacy + deception (parallel, non-critical)
  Phase 4: navigator                         (after earlier phases)
```

It uses `asyncio.gather(..., return_exceptions=True)`, a per-agent timeout (default 30 seconds), health metrics, and a simple circuit breaker that opens after five errors. A critical Phase-1 failure aborts the run; later failures return a partial result.

**Verify this before claiming it works end-to-end:** the coordinator builds keyword arguments and calls `agent.process(**agent_input)`, while the ten imported second-generation agents define `process(self, input_data: Dict[str, Any])`. Several field names also differ (`text` versus `user_input`, `cpt_codes` versus `icd10_codes`). That interface mismatch means the `/api/v1/orchestration/process` path is not a demonstrated working pipeline without a fix.

### LLM calls, prompts, and structured output

- The newer Scribe path and the second-generation agents use **two different base classes**. `base_agent.py` provides `execute()` + `AgentResult`; `base.py` provides `process()` + `UnifiedAIService`.
- `UnifiedAIService` calls the Groq OpenAI-compatible chat API first, then tries local Ollama if Groq fails. `GROQ_API_KEY`, model names, timeouts, and a forced provider are environment-configured.
- Prompts are task-specific: the Scribe specifies SOAP sections; Coding asks for `CODE - Description`; ClinicalDecision asks for JSON with treatment, alternatives, contraindications, monitoring, and a physician-review disclaimer.
- JSON is only **best-effort**. `BaseAgent._call_claude` requests JSON mode when the text mentions JSON, and some agents run `json.loads` or regex parsing. There is no common Pydantic schema validation/retry layer for every LLM response, and no tool/function-calling framework is used.
- Comments and old docstrings frequently say “Claude,” but the active unified service is **Groq first, Ollama fallback**. Say this explicitly if asked rather than claiming Claude is the current provider.

## 4. Detailed Component Explanation

### FastAPI

`phoenix_guardian/api/main.py` creates the app, configures a CORS allowlist and a processing-time header, opens SQLAlchemy on startup, and mounts routers under `/api/v1`.

- **Authentication:** `/auth/login`, `/refresh`, `/me`, `/logout`, `/change-password`, `/register`, `/validate`.
- **Core clinical flow:** `/encounters`, `/patients`, and individual `/agents/*` endpoints for SOAP, medication safety, coding, navigator, Sentinel, readmission, fraud, clinical decision, pharmacy, deception, and orders.
- **Workflow/operations:** `/orchestration/*`, `/transcription/*`, `/feedback/*`, `/learning/*`, plus health and metrics endpoints.
- **Extension routes:** treatment shadow, silent voice, zebra hunter, security console, PQC, V5 dashboard, and correlation routes.

Pydantic request/response models validate many API payloads. The FastAPI app is the boundary between the browser and Python services; it does not expose the database directly to React.

### React 18 + TypeScript

The active front end is `phoenix-ui`, a Create React App project with React Router. Key pages include `LoginPage`, `DashboardPage`, `CreateEncounterPage`, `EncountersListPage`, `ReviewSOAPNotePage`, `SOAPGeneratorPage`, and feature pages for Treatment Shadow, Silent Voice, Zebra Hunter, and admin/security views.

- **Axios** is configured with an API base URL and request/response interceptors; it adds `Authorization: Bearer <JWT>` and attempts token refresh after an authentication failure.
- **Zustand** persists the auth state in `localStorage`; **TanStack React Query** is included for server-state fetching/mutations.
- `ProtectedRoute` gates routes by role, such as physician-only SOAP generation and admin pages.
- TypeScript interfaces in services such as `encounterService.ts` define API payloads and convert snake_case API data to camelCase UI models. That catches shape mismatches during development, though it does not replace server validation.

### PostgreSQL and ORM schema

The SQLAlchemy models actually define these main tables:

| Table/model | Stores and relationships |
|---|---|
| `hospitals` / `Hospital` | Organization details; a user can belong to a hospital. |
| `users` / `User` | Email, bcrypt hash, role, active flag, provider credentials, optional `hospital_id`. |
| `encounters` / `Encounter` | MRN/demographics, transcript, status, provider, processing/safety metadata. One provider has many encounters. |
| `soap_notes` / `SOAPNote` | Subjective/objective/assessment/plan/full note, model metadata, edits, reviewer/signature. One-to-one with an encounter. |
| `audit_logs` / `AuditLog` | Immutable-style action/audit records; may relate to user and encounter. |
| `agent_metrics` / `AgentMetric` | Agent execution metrics, optionally related to an encounter. |
| `security_events`, `security_incidents` | Security detection/incident records and related actors. |

**Do not claim separate `patients`, `medical_codes`, or `drug_interactions` tables.** They are not part of this ORM schema. The main coding and medication-safety agents use small in-code dictionaries and ephemeral API results. PostgreSQL is a sensible relational choice here because users, encounters, notes, signatures, and audit records have clear relationships and transactional needs.

### Redis: actual usage, not a generic claim

Redis is declared in both Compose files and is configured as a Celery broker/result backend in the larger `docker/docker-compose.yml`. The repository also contains `cache/tenant_redis.py`, a tenant-prefixed cache abstraction with a `MockRedis` implementation.

However, the active FastAPI `main.py` does **not instantiate or inject `TenantRedis`**, and the main `NavigatorAgent` cache is an in-memory Python dictionary. Therefore say: **“Redis support is scaffolded for tenant-scoped caching, worker queues, and monitoring, but it is not proven as the live cache for the primary encounter path.”** Do not claim Redis session storage or agent-response caching as implemented.

### Authentication and authorization

Authentication is JWT-based: bcrypt hashes passwords; HS256 access tokens expire after 60 minutes and refresh tokens after seven days. `get_current_active_user` and role helpers enforce RBAC; roles include admin, physician, nurse, scribe, auditor, and readonly. Only physicians/admins can sign notes; editing permissions are broader.

The UI stores tokens in `localStorage` and Axios sends them in the Bearer header. Login/logout/password-change and many encounter actions are audit-logged.

### Docker and deployment

- The root `docker-compose.yml` is the reliable **local development** setup: PostgreSQL 15 and Redis 7 only.
- `docker/docker-compose.yml` declares a much larger stack: app, worker, beacon, PostgreSQL 16, Redis, Nginx, Grafana/Prometheus, Flower, and exporters.
- A root `Dockerfile` builds a Render-oriented FastAPI image with Gunicorn/Uvicorn. Kubernetes/Terraform manifests are also present.

**Verify before describing the large stack as deployed:** `docker/Dockerfile.app` starts `phoenix_guardian.app:create_app()`, but that module/function is not present in the repository; its worker references are also not present in the searched Python package. Treat the larger Compose/Kubernetes content as deployment design/scaffolding, not confirmed runnable infrastructure.

### Healthcare privacy, security, and safety — honest assessment

Implemented or attempted controls include JWT/RBAC, audit-log models, note signing/review states, encrypted-PHI utilities, a PQC endpoint, CORS configuration, basic Sentinel input scanning, and clinician-review language in the clinical-decision agent.

But the primary model write paths do **not call the PHI encryption service** before storing encounter/SOAP fields; column comments saying “encrypted” do not encrypt data. Tenant middleware/RLS migration code exists but is not mounted by `main.py`, and it targets tables that do not line up cleanly with the current core ORM schema. The fallback JWT secret and seeded well-known demo passwords are unsafe outside development; logout audits an event but does not create a JWT revocation list. Finally, LLM recommendations, code suggestions, and the tiny interaction map are not clinically validated. These are the most important limitations to state plainly.

## 5. My Role in the Project

Use only contributions you personally made. Based on the résumé wording, this is a safe first-person version:

> “I worked on the end-to-end integration of a healthcare AI proof of concept. My focus was connecting the React/TypeScript interface to FastAPI REST APIs, integrating AI-assisted documentation and clinical-support modules, and working with authentication and database-backed encounter/note flows. I also tested workflows across the front end and back end and documented deployment and security considerations. I treat AI output as a draft for clinician review, especially in a healthcare setting.”

Specific contributions you can confidently claim **only if they match your work**:

- I integrated frontend forms/services with FastAPI endpoints for encounter creation, SOAP generation/review, and authenticated workflows.
- I worked with Pydantic request models, SQLAlchemy models, PostgreSQL-backed users/encounters/SOAP notes, and audit logging.
- I integrated AI-assisted modules using a provider abstraction: Groq as primary and Ollama fallback.
- I contributed to a specialist-agent approach, separating documentation, coding, medication safety, navigation, and decision-support responsibilities.
- I tested API/agent behavior and UI flows, using the project’s pytest, E2E, and integration-test structure as guidance.

Good challenge stories:

- **Contract drift:** “As the project grew, different agent generations had different method contracts. I learned to treat API/agent inputs and outputs as explicit contracts and would consolidate them behind one typed interface.” This is grounded in the actual duplicate `BaseAgent`/`ScribeAgent`/`SafetyAgent` paths.
- **Safety versus usefulness:** “A polished clinical sentence is not proof of a safe medical answer. I added/used validation, explicit disclaimers, auditability, deterministic checks where possible, and physician review; I would not allow auto-ordering or auto-signing.”
- **Full-stack data consistency:** “I had to map frontend camelCase models to backend snake_case payloads, attach JWTs consistently, and ensure a note moved from draft to review and signature through protected endpoints.”

Avoid saying you personally built all 35 agents, production-ready HIPAA compliance, real EHR integration, clinically validated models, or a live Redis/Temporal/Kubernetes deployment unless you personally ran and can demonstrate those parts.

## 6. Likely TCS Digital Interview Q&A on This Project

### 1. Explain your project in two minutes.

Phoenix Guardian is an AI-assisted healthcare workflow prototype. It accepts encounter information, generates a draft SOAP note, can suggest ICD-10/CPT codes, checks a small set of medication interactions, and provides decision-support outputs for clinician review. React and TypeScript provide the UI, FastAPI exposes authenticated REST APIs, and PostgreSQL stores users, encounters, notes, and audit data. The design separates responsibilities into specialist agents so that one component is not responsible for every clinical task.

### 2. Why did you choose a multi-agent design instead of one large AI service?

Different clinical tasks need different inputs, outputs, and safety checks. A SOAP-note drafter should not use the same logic as a code suggester or a drug-interaction checker. Separating them improves testability and lets us fail or improve one capability without rewriting the rest. The tradeoff is more integration complexity, which this repository demonstrates through the need for a stable shared agent contract.

### 3. How do agents communicate in this project?

They do not use free-form agent-to-agent chat. The coordinator passes a structured Python dictionary to an agent and collects a structured result. In the classic demo path, Safety runs first, Navigator retrieves history, and Scribe receives the transcript plus that history. The newer coordinator keeps a results dictionary so later agents can use earlier output, such as coding using the Scribe result.

### 4. What happens when one agent fails?

The intended 10-agent coordinator applies a timeout and records an error per agent. A critical safety-gate failure aborts the run, whereas a later non-critical failure returns a partial result. The Temporal workflow also defines retries and SAGA compensation actions. I would add alerting, typed error categories, and a human-review fallback before using such a workflow with real care data.

### 5. What does the ScribeAgent do?

It transforms encounter information into a draft SOAP note with Subjective, Objective, Assessment, and Plan sections. The classic workflow builds a prompt from the transcript and retrieved patient history, then parses the model response into sections. The direct API version accepts chief complaint, symptoms, vitals, and exam findings. Its output is a draft and must be edited/reviewed and signed by an authorized clinician.

### 6. How is drug safety validation implemented?

The direct medication SafetyAgent normalizes a medication list and compares pairs against a small in-code interaction map, for example aspirin plus warfarin. It can add an LLM-generated safety narrative and returns an overall severity. This is useful as a prototype but not enough for clinical use because it lacks a complete, curated drug database, dosing, renal/hepatic context, and formal validation. I would integrate a licensed drug knowledge base and keep high-risk alerts deterministic.

### 7. What does clinical decision support output?

It supports treatment recommendations, differential diagnoses, and selected risk scores. Several scores such as HEART and CHA2DS2-VASc are implemented as deterministic calculations, while treatment suggestions are requested as structured JSON from the LLM. Every recommendation should be presented as support with physician review required. It should never diagnose autonomously or place an order.

### 8. How do you control LLM hallucination risk?

I do not treat generated text as medical truth. I constrain prompts to a narrow task, request structured output where useful, use deterministic rules and validated scores where possible, flag high-risk situations, and require clinician review/signature. The current code has only partial validation, so a next improvement is schema validation, evidence/source retrieval, confidence thresholds, and mandatory human approval for all clinical actions.

### 9. Why PostgreSQL instead of NoSQL?

The central records are relational: a user belongs to a hospital, creates encounters, each encounter has a SOAP note, and all of them need audit references. PostgreSQL plus SQLAlchemy gives transactions, foreign keys, predictable schemas, and queryability for this workflow. A document store could hold raw transcripts, but it would not simplify the core relationships. In a larger design I might store encrypted blobs or object storage references separately while retaining relational metadata in PostgreSQL.

### 10. Where is Redis used?

The codebase has Redis configuration for a larger Docker stack, Celery broker/result settings, monitoring, and a tenant-prefixed cache abstraction. The primary Navigator currently uses an in-memory cache, and FastAPI does not wire the tenant Redis client into the main path. Therefore I describe Redis as an integration scaffold, not as a proven live session or agent-response cache. That distinction is important because it prevents overstating the project.

### 11. Why REST rather than GraphQL?

The UI actions map naturally to operations such as generate a SOAP note, check interactions, or sign a note. FastAPI and Pydantic make typed REST request/response contracts straightforward, and conventional endpoints are easy to test and secure with JWT dependencies. GraphQL could reduce round trips for complex dashboard views, but it would add schema and authorization complexity. For this proof of concept, REST was the simpler and clearer choice.

### 12. How are frontend and backend connected?

React uses an Axios client whose base URL points to `/api/v1`. A request interceptor retrieves the access token from the Zustand auth store and adds it as a Bearer token. Service modules such as `encounterService` define request/response types and translate API snake_case fields into UI camelCase fields. On a 401, the client attempts the refresh endpoint before retrying the original request.

### 13. How does TypeScript help this project?

TypeScript gives explicit contracts for forms, API payloads, note sections, codes, roles, and service responses. That catches common errors such as sending the wrong field name or treating an optional SOAP note as always present. It is especially useful when a clinical UI has many state transitions. It does not validate untrusted server data by itself, so Pydantic remains necessary on the backend.

### 14. How is authentication implemented?

Passwords are hashed with bcrypt, and the backend issues short-lived JWT access tokens plus refresh tokens. FastAPI dependencies decode the token, load the user, and enforce role checks such as physician-only signing. The browser sends the token in the Authorization header. For production, I would remove the default secret and demo credentials, use secure cookie or hardened token storage, add MFA, and support token revocation.

### 15. How do you protect patient data?

The project attempts several controls: JWT/RBAC, audit logs, review/signature states, security scanning, and PHI/PQC encryption utility modules. However, I would be transparent that the main persistence flow does not visibly invoke encryption before storing transcript or note fields, and tenant middleware is not mounted in the main app. So this is not a HIPAA-compliant production system. A real deployment needs centralized key management, encryption integrated at every write/read boundary, least privilege, penetration tests, BAAs, and compliance review.

### 16. How would you scale to thousands of hospitals?

I would first simplify and stabilize a small core of agents, then make every request tenant-aware. API instances should be stateless and scale horizontally behind a load balancer; jobs should go to a durable queue/workflow system and workers should scale independently. PostgreSQL would need backups, replicas/partitioning where justified, and real row-level tenant isolation; Redis could serve a properly wired tenant-scoped cache. Model calls would need rate limits, quotas, observability, and provider failover.

### 17. How would you ensure high availability?

Run multiple API replicas across availability zones, use managed PostgreSQL with backups/failover, and run Redis in a managed high-availability mode. Health checks, retries with backoff, circuit breakers, and idempotency keys prevent a transient dependency issue from becoming a user-facing outage. Temporal-like durable workflows are useful for longer tasks, but only after their activities perform real persistent writes. I would also test restore and disaster-recovery procedures, not just deploy redundancy.

### 18. What was the hardest technical challenge?

The most realistic challenge was integrating evolving modules without breaking their contracts. This repository contains two BaseAgent abstractions and duplicate Scribe/Safety/Navigator implementations, which makes it easy for an orchestrator to pass the wrong shape. I would explain that I diagnosed such issues by tracing endpoint imports, agent method signatures, and expected payloads. The corrective design is one versioned Pydantic input/output contract, adapter tests, and one orchestrator entry point.

### 19. How did you test it?

The repository contains pytest unit tests for agents, auth, models, security, integrations, and workflow areas, plus frontend Playwright E2E files and integration/chaos test folders. I would test each agent with fixed fixtures, then test REST endpoints with authenticated requests, and finally test create-review-sign browser flows. For LLM outputs I would use golden fixtures, schema checks, adversarial prompts, and clinician-reviewed test cases rather than only checking that text was returned. I would not quote a total test count unless I have run that exact suite and can show the result.

### 20. What if an AI agent gives an unsafe answer?

The safest response is not to act on it automatically. The system should show the output as a draft with a clear disclaimer, route high-severity findings to a clinician, preserve an audit trail, and allow correction/feedback. Deterministic rules should guard known safety-critical cases, and failures should be monitored. In the current prototype, those controls are incomplete, which is why I would position it as decision support only.

### 21. Explain the SAGA workflow in this project.

A SAGA is a sequence of distributed steps where each completed step has a compensating action if a later step fails. The Temporal workflow plans to validate data, generate a SOAP draft, run safety and coding, predict risk, check security, run fraud detection, and then store the encounter. If a security threat or unexpected failure occurs, it calls reverse compensation activities such as delete draft or remove flags. In this repository several storage/compensation activities are placeholders, so it is an architectural implementation to complete rather than evidence of transactional clinical storage.

### 22. What is the difference between the two SafetyAgents?

One `SafetyAgent` in `safety_agent.py` screens transcript input for suspicious or prompt-injection patterns and returns a standardized `AgentResult`. The other in `safety.py` checks medication pairs against a small interaction list and adds AI commentary. They share a name but solve different problems and inherit from different bases. I would rename them `InputSecurityAgent` and `MedicationSafetyAgent` in a cleanup to make the architecture clearer.

### 23. Why is clinician review important even after a generated SOAP note?

Clinical documentation has legal and patient-safety consequences, and an LLM can omit, invent, or misinterpret facts. The project supports edit tracking and restricted physician signing so the human remains accountable for the final note. A high-quality workflow reduces typing but does not delegate clinical responsibility. That is especially important for unfamiliar, incomplete, or high-risk encounters.

### 24. If you had more time, what would you improve first?

First, I would consolidate duplicate agents into one typed interface and fix the central orchestration path. Second, I would integrate encryption, tenant isolation, and a real drug knowledge base into the actual request/write path rather than leaving them as utilities or scaffolding. Third, I would add retrieval from approved guidelines, output schemas, evaluation data, and clinician feedback loops. These improvements improve safety and reliability more than adding another experimental agent.

### 25. What did you learn beyond college coursework?

I learned that a system can have impressive individual features yet still fail at the integration boundaries. Real engineering requires following data from UI to API to agent to database, defining contracts, handling timeouts and partial failures, and being honest about operational limitations. Healthcare also taught me that security, privacy, auditability, and human oversight are product requirements, not optional add-ons. That changed how I think about building AI applications.

## 7. Common TCS Digital Project Questions

### Walk me through your résumé/project.

I built/worked on Phoenix Guardian as a full-stack healthcare AI proof of concept. The immediate goal was to help turn encounter information into a reviewable SOAP note and add separate assistance for coding, medication safety, and clinical decision support. I connected a React/TypeScript UI with FastAPI APIs, authenticated access, and PostgreSQL-backed records. I am careful to say it is a prototype, not a clinically validated system.

### What was your individual contribution versus the team’s?

State the exact modules you touched: for example, “I owned the API/frontend integration and the authentication/database workflow, and I helped integrate the AI modules.” Then identify how you coordinated interfaces with others. Do not say you built components you cannot explain. A concise, truthful ownership answer is stronger than claiming every feature.

### What was the toughest technical challenge?

Integrating separately developed agent modules was difficult because they had different input and result conventions. I traced the complete data path and learned that shared typed contracts are essential in multi-agent software. My improvement would be a single base interface plus contract tests at every agent boundary. That answer shows debugging ability and architectural maturity.

### How did you test this project end to end?

I would validate the flow from login to an authenticated API call, encounter creation, agent result display, edit/review, and physician sign-off. I would combine unit tests for parsers/rules, API tests for auth and response schemas, and browser E2E tests for the main UI flow. For AI output, I would use known fixtures and review samples, not only live model calls. I would also test failure cases such as provider timeout or an unsafe input.

### If an AI agent gives a wrong medical output, how do you handle it?

I treat it as decision support, not an automated medical order or diagnosis. The output is clearly marked as a draft, high-risk output is flagged, the clinician reviews and signs the final note, and the event can be audited. In a production version I would add source-grounded retrieval, calibrated confidence, hard rules for safety-critical cases, and feedback-driven evaluation. The present code is a starting point, not enough evidence for autonomous use.

### Why did you pick multi-agent architecture instead of one simple service?

Because documentation, coding, medication safety, security scanning, and workflow navigation need different prompts, data, and evaluation criteria. Separating them makes the system easier to test and evolve. The cost is orchestration complexity, so I would keep only the agents that provide measurable value and standardize their contracts. This project taught me that modularity is useful only when interfaces stay simple.

### Explain one thing you learned that was not taught in college.

I learned that deployment and security claims need to be traced to the live execution path. Seeing an encryption class, Redis configuration, or Kubernetes YAML in a repository is not the same as proving the API uses it. I now verify imports, startup wiring, runtime configuration, and tests before claiming a feature is implemented. That habit makes technical communication more trustworthy.

## 8. Quick Revision Cheat Sheet

- **Problem:** reduce documentation load and provide reviewable coding/safety/decision support; never replace clinicians.
- **Pitch:** React UI → FastAPI REST → specialist Python agents → PostgreSQL/audit records; Groq primary, Ollama fallback.
- **Core demo flow:** input-security Safety → mock-EHR Navigator → SOAP Scribe → clinician review/sign.
- **Direct agents:** Scribe drafts SOAP; Medication Safety checks a small interaction set; Coding suggests ICD-10/CPT; ClinicalDecision gives scores/recommendations.
- **Auth:** bcrypt + JWT + RBAC; physician/admin signs notes.
- **Frontend:** React 18, TypeScript, Axios Bearer interceptor, Zustand auth persistence, React Router.
- **Database:** users, hospitals, encounters, SOAP notes, audit logs, agent metrics, security records.
- **Redis:** scaffolded for caching/queues; not wired as the main encounter-path cache.
- **Orchestrator:** configured 10-agent four phases, timeout/circuit breaker; **verify before demo—current method contracts mismatch.**
- **AI safety:** prompts + some rules + review/signing; no clinical validation or universal output validation.
- **Privacy:** encryption/RLS utilities exist, but primary persistence does not visibly invoke them; not production/HIPAA-ready.
- **My role:** full-stack/API integration, AI module integration, auth/database workflows, end-to-end testing—adjust to your real work.
- **Tough question—multi-agent?** Specialization and testability; shared contracts are essential.
- **Tough question—unsafe output?** Decision support only; deterministic safeguards, physician review, audit, no auto-action.
- **Tough question—scale?** stateless APIs, durable queues/workflows, tenant isolation, managed DB/cache, observability and rate limits.
