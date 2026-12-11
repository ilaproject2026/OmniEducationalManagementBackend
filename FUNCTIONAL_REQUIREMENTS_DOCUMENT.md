# Functional Requirements Document (FRD)
## OmniEducationalManagement — Multi-Tenant Educational SaaS Platform

---

### Document Control & Metadata

| Attribute | Specification |
| :--- | :--- |
| **Document Title** | Functional Requirements Document (FRD) — Educational SaaS Backend |
| **Project Name** | OmniEducationalManagement |
| **Document Version** | `1.0.0` |
| **System Status** | Production-Ready Modular Monolith Core |
| **Target Runtime** | Python 3.12+ / Django 6.1 / Django REST Framework 3.18 / PostgreSQL 16 |
| **Primary Authors** | Enterprise Architecture & Principal Engineering Team |
| **Confidentiality** | Proprietary & Confidential |
| **Last Updated** | October 2026 |

---

### Revision History

| Version | Date | Author / Role | Summary of Changes |
| :--- | :--- | :--- | :--- |
| `1.0.0` | 2026-10-20 | Principal Backend Architect | Comprehensive Functional Requirements Document capturing all platform modules, multi-tenant isolation, RBAC matrix, workflows, AI educational services, audit logs, and NFRs. |

---

## Table of Contents
1. [Executive Summary & Purpose](#1-executive-summary--purpose)
2. [Project Scope & Institution Typology](#2-project-scope--institution-typology)
3. [Architecture & System Context](#3-architecture--system-context)
4. [User Personas & Role-Based Access Control (RBAC)](#4-user-personas--role-based-access-control-rbac)
5. [Multi-Tenancy & Data Isolation Model](#5-multi-tenancy--data-isolation-model)
6. [Detailed Functional Requirements by Module](#6-detailed-functional-requirements-by-module)
   - [6.1 Tenant & Organization Management (`apps.tenants`)](#61-tenant--organization-management-appstenants)
   - [6.2 Platform SuperAdmin Control Center (`apps.platform_admin`)](#62-platform-superadmin-control-center-appsplatform_admin)
   - [6.3 Identity, Authentication & Memberships (`apps.accounts`)](#63-identity-authentication--memberships-appsaccounts)
   - [6.4 Academic Structure & Curriculum (`apps.academics`)](#64-academic-structure--curriculum-appsacademics)
   - [6.5 Student Information & Admissions (`apps.students`)](#65-student-information--admissions-appsstudents)
   - [6.6 Guardian & Emergency Contacts (`apps.guardians`)](#66-guardian--emergency-contacts-appsguardians)
   - [6.7 Staff & Faculty Management (`apps.staff`)](#67-staff--faculty-management-appsstaff)
   - [6.8 Student Cohort Enrollments (`apps.enrollments`)](#68-student-cohort-enrollments-appsenrollments)
   - [6.9 Attendance Tracking & Correction Workflows (`apps.attendance`)](#69-attendance-tracking--correction-workflows-appsattendance)
   - [6.10 Examinations, Schedules & Marks Management (`apps.examinations`)](#610-examinations-schedules--marks-management-appsexaminations)
   - [6.11 Finance, Invoicing & Idempotent Payments (`apps.finance`)](#611-finance-invoicing--idempotent-payments-appsfinance)
   - [6.12 Communications & Notifications (`apps.communications`)](#612-communications--notifications-appscommunications)
   - [6.13 Immutable Compliance Audit Logging (`apps.audit`)](#613-immutable-compliance-audit-logging-appsaudit)
   - [6.14 Gemini AI Academic Tutor & Study Planning (`apps.common.ai`)](#614-gemini-ai-academic-tutor--study-planning-appscommonai)
7. [Cross-Cutting Functional Requirements](#7-cross-cutting-functional-requirements)
8. [External System Interfaces & Integrations](#8-external-system-interfaces--integrations)
9. [Non-Functional Requirements (NFRs)](#9-non-functional-requirements-nfrs)
10. [Data Dictionary & Key Entity Specifications](#10-data-dictionary--key-entity-specifications)
11. [Verification & Acceptance Criteria](#11-verification--acceptance-criteria)

---

## 1. Executive Summary & Purpose

The **OmniEducationalManagement** platform is a multi-tenant Software-as-a-Service (SaaS) backend engineered to automate, govern, and streamline academic, administrative, and financial workflows across diverse educational institutions. 

Unlike traditional monolithic educational software built for single schools with hardcoded schemas, OmniEducationalManagement delivers a **Modular Monolith** designed around enterprise architectural principles:
- **Strict Data Isolation:** Hardware and schema efficiency via logical row-level tenant partitioning, tenant manager scoping, and cross-tenant IDOR defense.
- **Unified Identity & Multi-Tenancy:** A single user identity can hold distinct roles across multiple institutions (e.g., an educator teaching at School A and pursuing certification at Institute B).
- **Zero-Trust Backend Validation:** All financial computations, grade locking, role transitions, and permission evaluations are strictly calculated on the server.
- **Enterprise Extensibility:** Dual-layer authentication (HttpOnly secure cookies for single-page applications and Bearer JWT for mobile/APIs), comprehensive audit logs, Celery-backed asynchronous tasks, and Gemini AI pedagogical services.

This Functional Requirements Document (FRD) defines the operational capabilities, business rules, entity models, user workflows, and constraints of the platform.

---

## 2. Project Scope & Institution Typology

### 2.1 Target Institution Typology
The platform supports six distinct institutional profiles through configurable operational taxonomies and structural hierarchies:

| Institution Type | Primary Administrative Unit | Primary Grouping Unit | Academic Cadence |
| :--- | :--- | :--- | :--- |
| **K-12 Schools** | School / Branch | Standard / Grade & Section | Annual Academic Year / Terms |
| **Colleges & Higher Secondary** | Department / Faculty | Course / Semester / Batch | Semesters / Trimesters |
| **Universities & Multi-Faculty** | Faculty / School / Dept | Degree Program / Major | Credit-Hour Semesters |
| **Professional Training Institutes**| Branch / Training Center | Track / Module Cohort | Rolling Batches |
| **Coaching Centers & Academies**| Center / Branch | Subject Group / Batch | Target Exam Session |
| **Online EdTech & Tuition** | Virtual Campus | Live Cohort / Self-Paced | Continuous Enrollment |

### 2.2 Scope Boundaries
- **In-Scope (Current Release):**
  - Multi-tenant tenant lifecycle management and public institution onboarding.
  - Granular RBAC (Roles, Permissions, Memberships) and tenant switching.
  - Platform SuperAdmin Console for cross-tenant operations and global health monitoring.
  - Complete Academic Lifecycle: academic years, terms, departments, courses, subjects, class cohorts, and sections.
  - Multi-step atomic student admission with automatic account and guardian profile creation.
  - Guardian management and emergency contact relationships.
  - Staff and faculty profiles with employment metadata and department links.
  - Student cohort enrollment with annual roll numbers.
  - Bulk daily/subject attendance recording and multi-step teacher-to-admin correction workflow.
  - Examination scheduling, grading scales, marks entry, and immutable result publication locks.
  - Fee category configuration, fee structure schedules, invoice generation, and idempotent payment processing.
  - Broadcast announcements and in-app multi-channel notifications.
  - Immutable compliance audit logging with pre- and post-operation delta tracking.
  - Gemini AI interactive academic tutor and study planner with subscription plan gating.
- **Out-of-Scope (Future Phases):**
  - Physical GPS school bus tracking (hardware telemetry).
  - Biometric fingerprint/RFID hardware drivers (integrated via REST API webhooks).
  - Payroll calculation and taxation engine (deferred to external ERP integration).

---

## 3. Architecture & System Context

### 3.1 Architectural Principles
- **Layered Modular Monolith:** Organized strictly by domain bounded contexts (`apps.*`).
- **Defense-in-Depth Multi-Tenancy:** Automated request context resolution via middleware, model inheritance via `TenantScopedModel`, and manager query scoping.
- **Stateless Application Layer:** Scalable behind load balancers with sessionless JWT / secure HttpOnly cookies and centralized PostgreSQL / Redis persistence.

```
                               ┌──────────────────────────────────────────────┐
                               │     Web Client (React / Vite / Next.js)      │
                               │     Mobile Client (iOS / Android / Flutter)  │
                               └──────────────────────┬───────────────────────┘
                                                      │ HTTPS / JSON API
                                                      ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Django REST Framework Backend Core (/api/v1/)                                                          │
│                                                                                                        │
│  [Middleware Pipeline]                                                                                 │
│  ├── RequestIDMiddleware        ──► Generates & binds X-Request-ID for distributed tracing            │
│  ├── Security & CORS Middleware ──► Enforces strict CORS headers & origin whitelists                   │
│  ├── TenantContextMiddleware    ──► Resolves & validates active tenant from X-Tenant-ID / JWT tokens   │
│  └── Centralized ExceptionHandler──► Normalizes all business & validation errors into standard envelope │
│                                                                                                        │
│  [Domain Modules (Apps)]                                                                               │
│  ├── common/          ├── accounts/        ├── platform_admin/  ├── tenants/                           │
│  ├── academics/       ├── students/        ├── guardians/       ├── staff/                             │
│  ├── enrollments/     ├── attendance/      ├── examinations/    ├── finance/                           │
│  ├── communications/  └── audit/                                                                       │
│                                                                                                        │
│  [Service & Isolation Layer]                                                                           │
│  ├── TenantScopedModel          ──► Automatically injects tenant foreign key                           │
│  ├── TenantManager & QuerySet   ──► Scopes all queries: WHERE tenant_id = current_tenant               │
│  ├── HasTenantPermission        ──► Server-side RBAC verification per active tenant context            │
│  └── Gemini AI Pedagogical Core ──► Gated LLM service for AI tutoring & adaptive study generation      │
└─────────────────────────────────┬───────────────────────────────────┬──────────────────────────────────┘
                                  │                                   │
                                  ▼                                   ▼
                    ┌───────────────────────────┐       ┌───────────────────────────┐
                    │    PostgreSQL Database    │       │       Redis & Celery      │
                    │ (UUID PKs, RLS, Cascades) │       │ (Task Queues, Schedulers) │
                    └───────────────────────────┘       └───────────────────────────┘
```

### 3.2 High-Level Entity-Relationship Model

```mermaid
erDiagram
    TENANT ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : holds
    MEMBERSHIP ||--o{ MEMBERSHIP_ROLE : assigned
    ROLE ||--o{ MEMBERSHIP_ROLE : grants
    ROLE ||--o{ ROLE_PERMISSION : contains
    PERMISSION ||--o{ ROLE_PERMISSION : granted_by

    TENANT ||--o{ STUDENT : registers
    TENANT ||--o{ STAFF : employs
    TENANT ||--o{ ACADEMIC_YEAR : configures
    ACADEMIC_YEAR ||--o{ CLASS_COHORT : contains
    CLASS_COHORT ||--o{ SECTION : divides
    
    STUDENT ||--o{ ENROLLMENT : registers
    CLASS_COHORT ||--o{ ENROLLMENT : accepts
    SECTION ||--o{ ENROLLMENT : assigns
    
    STUDENT ||--o{ STUDENT_GUARDIAN : linked_to
    GUARDIAN ||--o{ STUDENT_GUARDIAN : cares_for

    SECTION ||--o{ ATTENDANCE_RECORD : records
    STUDENT ||--o{ ATTENDANCE_RECORD : marked_for
    ATTENDANCE_RECORD ||--o{ ATTENDANCE_CORRECTION : targets

    CLASS_COHORT ||--o{ EXAM : schedules
    EXAM ||--o{ EXAM_SUBJECT : details
    EXAM_SUBJECT ||--o{ MARK : contains
    STUDENT ||--o{ MARK : obtains

    STUDENT ||--o{ INVOICE : billed
    INVOICE ||--o{ INVOICE_LINE : items
    INVOICE ||--o{ PAYMENT : collects

    TENANT ||--o{ AUDIT_LOG : logs
```

---

## 4. User Personas & Role-Based Access Control (RBAC)

### 4.1 Defined User Personas

1. **Super Admin (Platform Operator):**
   - High-privilege SaaS infrastructure owner. Oversees tenant provisioning, global user directories, SaaS subscription tiers, cross-tenant system metrics, and audit logs.
2. **Institution Admin (Tenant Administrator):**
   - Head of school/college administration. Manages institutional branding, academic calendars, role assignments, staff directories, and financial configurations.
3. **Principal / Academic Director:**
   - Academic leadership. Approves attendance corrections, manages curriculum offerings, authorizes fee waivers, and officially publishes exam results.
4. **Teacher / Faculty Member:**
   - Classroom instructor. Enters grades and marks, records daily or period-level attendance, submits attendance correction requests, and views enrolled student lists.
5. **Accountant / Bursar:**
   - Finance officer. Creates fee structures, generates batch student invoices, records and reconciles fee payments, and generates receipt numbers.
6. **Student / Learner:**
   - Active attendee. Accesses individual timetable, attendance percentage, published report cards/transcripts, fee balances, and the Gemini AI Academic Tutor.
7. **Parent / Legal Guardian:**
   - Primary or emergency contact. Accesses academic progress, attendance records, circulars, and outstanding fee invoices for all linked children.

### 4.2 RBAC Permission Matrix

| Functional Domain | Super Admin | Institution Admin | Principal / Director | Teacher / Faculty | Accountant | Student | Parent / Guardian |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tenant Lifecycle & Settings** | Full Global | Full Tenant | View Only | None | None | None | None |
| **User & Role Management** | Full Global | Full Tenant | View Members | None | None | None | None |
| **Academic Hierarchy Config** | Full Global | Full Tenant | Full Tenant | View Only | View Only | View Only | View Only |
| **Student Profiles & Admission**| Full Global | Full Tenant | Full Tenant | View Assigned | View Basic | Own Profile | Linked Children |
| **Daily Attendance Marking** | Full Global | Full Tenant | Full Tenant | Mark Assigned | None | View Own | Linked Children |
| **Attendance Corrections** | Full Global | Approve/Reject| Approve/Reject| Submit Request| None | None | None |
| **Exam Configuration** | Full Global | Full Tenant | Full Tenant | View Assigned | None | View Public | View Public |
| **Marks Entry** | Full Global | Full Tenant | Full Tenant | Enter (Draft) | None | None | None |
| **Result Publication** | Full Global | Full Tenant | Authorize & Lock| None | None | Published Only| Published Only |
| **Invoicing & Fee Structures** | Full Global | Full Tenant | View Reports | None | Full Tenant | View Own | View Linked |
| **Payment Collection** | Full Global | Full Tenant | View Reports | None | Record/Verify | View Own | Pay Linked |
| **Communications & Bulletins** | Full Global | Full Tenant | Full Tenant | Broadcast Class| None | View Inbox | View Inbox |
| **Audit Compliance Logs** | All Tenants | Tenant Scoped | Tenant Scoped | None | None | None | None |
| **Gemini AI Academic Tutor** | Unrestricted | Gated by Plan | Gated by Plan | Gated by Plan | None | Gated by Plan | None |

---

## 5. Multi-Tenancy & Data Isolation Model

### 5.1 Multi-Tenant Isolation Strategy
- **Shared Database, Shared Schema with Logical Row Isolation:** Every tenant-bound database table includes a non-nullable foreign key referencing `tenants(id)`.
- **Tenant Context Resolution Pipeline:**
  1. The incoming request is inspected by `TenantContextMiddleware` for the `X-Tenant-ID` HTTP header (accepting either tenant UUID or canonical slug).
  2. If the header is missing, the middleware checks the authenticated user's active membership or default tenant.
  3. The middleware verifies against the database that the authenticated user possesses an active `Membership` in that specific tenant. If unauthorized, request execution terminates immediately with HTTP `403 Forbidden` (`CROSS_TENANT_FORBIDDEN`).
- **Inherent Query Filtering:**
  - All tenant models inherit from `apps.common.models.TenantScopedModel`.
  - The custom `TenantManager` automatically appends `WHERE tenant_id = <current_tenant>` to every ORM query.
- **IDOR Protection:** Any attempt to perform a read, update, or delete on an entity belonging to another tenant returns HTTP `404 Not Found` rather than `403 Forbidden`, preventing resource enumeration attacks.

---

## 6. Detailed Functional Requirements by Module

### 6.1 Tenant & Organization Management (`apps.tenants`)

#### Overview
Manages institutional organizations (tenants), white-label branding, localization parameters, and subscription tiers.

#### Functional Requirements
- **`FR-TEN-01: Public Institution Registration`**
  - **Description:** The system must allow new educational institutions to self-register via a public endpoint.
  - **Inputs:** Institution name, unique slug, institution type (`school`, `college`, `university`, `institute`, `coaching`, `online_learning`), primary contact email, phone, admin first name, last name, and master password.
  - **Business Rules:**
    - Registration must execute inside an atomic database transaction.
    - Automatically creates the `Tenant` record, the administrative `User` account, a default `Membership`, and assigns the `Institution Admin` role.
    - Slug must be globally unique across all tenants.
  - **Outputs:** Tenant profile and initial JWT credentials.
- **`FR-TEN-02: Tenant Configuration & Branding`**
  - **Description:** Tenant administrators must be able to configure institutional metadata, branding, and localization.
  - **Fields:** Display name, legal registered name, logo URL, brand color hex code, timezone (e.g., `Asia/Kolkata`, `UTC`), currency (e.g., `INR`, `USD`), and locale.
  - **Validation:** Timezone must conform to standard IANA timezone databases; currency must conform to ISO 4217.
- **`FR-TEN-03: Tenant Lifecycle Status Governance`**
  - **Description:** The system must enforce tenant statuses: `trial`, `active`, `past_due`, `suspended`, `archived`.
  - **Business Rules:** Suspended or archived tenants must immediately reject all non-SuperAdmin API requests with HTTP `403 Forbidden` (`TENANT_SUSPENDED`).

---

### 6.2 Platform SuperAdmin Control Center (`apps.platform_admin`)

#### Overview
Dedicated command center for global SaaS operators to administer cross-tenant users, manage organizations, override credentials, and monitor platform health.

#### Functional Requirements
- **`FR-ADM-01: Global User Management`**
  - **Description:** SuperAdmins can search, inspect, create, activate, and deactivate users across all tenant organizations.
  - **Capabilities:** Filter users by active state, staff flag, tenant affiliation, and assigned role.
- **`FR-ADM-02: Cross-Tenant Organization Administration`**
  - **Description:** SuperAdmins can view all registered educational institutions, provision new tenants, modify subscription plans (`Starter`, `Professional`, `Enterprise`), and toggle operational status (`active`, `suspended`).
- **`FR-ADM-03: Global Platform Analytics & Metrics`**
  - **Description:** The system must calculate aggregated SaaS telemetry in real time:
    - Total registered institutions & active institution breakdown.
    - Total students enrolled globally.
    - Total active staff and faculty members.
    - Global billed revenue and successfully processed payments sum.
- **`FR-ADM-04: Emergency Administrative Password Reset`**
  - **Description:** SuperAdmins can initiate administrative password overrides for any user account across any tenant with mandatory audit event recording.

---

### 6.3 Identity, Authentication & Memberships (`apps.accounts`)

#### Overview
Provides unified authentication, role catalogs, permission bindings, and tenant switching.

#### Functional Requirements
- **`FR-AUTH-01: Dual Authentication Modes`**
  - **Description:** System must support both Browser Cookie and Stateless Bearer Token schemes:
    - **HttpOnly Cookies:** `access_token` (60 min expiration) and `refresh_token` (7 days expiration) with `SameSite=Lax` and `HttpOnly` security flags.
    - **Bearer Authorization Header:** `Authorization: Bearer <access_token>` for mobile applications and headless API clients.
- **`FR-AUTH-02: Token Refresh & Rotation`**
  - **Description:** Clients must be able to exchange an unexpired refresh token for a newly issued access token. Refresh tokens must support rotation upon refresh.
- **`FR-AUTH-03: Multi-Tenant Membership & Switching`**
  - **Description:** A single user can belong to multiple educational institutions.
  - **Workflow:** User can query `GET /api/v1/auth/me/` to view all active memberships, roles, and permissions. The endpoint `POST /api/v1/auth/switch-tenant/` switches the user's default active tenant.
- **`FR-AUTH-04: Granular RBAC Engine`**
  - **Description:** Authorization must be verified per tenant context using explicit permission codenames (`<module>.<action>`, e.g., `marks.publish`, `attendance.mark`).

---

### 6.4 Academic Structure & Curriculum (`apps.academics`)

#### Overview
Configures the institutional skeleton: academic years, terms, departments, courses, subjects, class cohorts, and physical/virtual sections.

#### Functional Requirements
- **`FR-ACD-01: Academic Year & Term Scheduling`**
  - **Description:** Institutions can create academic sessions (e.g., "2026-2027") with designated start and end dates.
  - **Business Rules:**
    - Only one academic year can have `is_current=True` at any given time per tenant. Setting a new year as current must automatically deactivate the previous current year.
    - Terms/semesters must fall strictly within their parent academic year's date range.
- **`FR-ACD-02: Departments, Courses & Subjects`**
  - **Description:** Support for organizing faculties/departments (e.g., "Department of Science"), degree courses/programs (e.g., "B.Sc. Computer Science"), and academic subjects with credit weights and subject codes.
- **`FR-ACD-03: Class Cohorts & Sections`**
  - **Description:** Classes (standards/grades) belong to an academic year. Sections (e.g., "Section A", "Section B") represent class subdivisions with specified student capacity limits and room allocations.
  - **Uniqueness Constraint:** Class cohort code/name must be unique within the academic year; section name must be unique within the class cohort.

---

### 6.5 Student Information & Admissions (`apps.students`)

#### Overview
Governs student profiles, lifecycle transitions, and the multi-step admission pipeline.

#### Functional Requirements
- **`FR-STU-01: Atomic Multi-Step Admission Pipeline`**
  - **Description:** The system must provide a unified endpoint (`POST /api/v1/students/admit/`) to execute the complete admission procedure in a single atomic database transaction.
  - **Execution Steps:**
    1. Validates admission number uniqueness within the active tenant.
    2. Provisions a new `User` account for the student (or links existing).
    3. Creates the core `Student` profile (DOB, gender, blood group, medical history).
    4. Creates or links the `Guardian` record and establishes the `StudentGuardian` relationship.
    5. Enrolls the student into the target `AcademicYear`, `ClassCohort`, and `Section` with an assigned roll number.
    6. Emits an immutable `AuditLog` event recording the admission.
  - **Error Rollback:** If any step fails (e.g., duplicate admission number, invalid section capacity), the entire transaction must roll back cleanly.
- **`FR-STU-02: Student Profile Management & Filtering`**
  - **Description:** Staff can query students with comprehensive filters: `status` (`applicant`, `admitted`, `active`, `suspended`, `graduated`, `withdrawn`), `gender`, `blood_group`, and free-text search across admission numbers and names.
- **`FR-STU-03: Confidential Medical Notes Protection`**
  - **Description:** Student medical notes and dietary requirements must be restricted to authorized administrative and medical personnel, shielded from public student endpoints.
- **`FR-STU-04: Student Soft Deletion`**
  - **Description:** Deleting a student record must perform a soft deletion (`is_deleted=True`), preserving historical grade sheets, attendance records, and financial invoices for regulatory compliance.

---

### 6.6 Guardian & Emergency Contacts (`apps.guardians`)

#### Overview
Manages parent/guardian profiles and their relationships to enrolled students.

#### Functional Requirements
- **`FR-GRD-01: Guardian Profiles & Account Binding`**
  - **Description:** Record guardian name, phone number, email, occupation, and home address. Guardians can optionally be bound to a portal `User` account.
- **`FR-GRD-02: Multi-Child & Multi-Guardian Relationships`**
  - **Description:** The system must support many-to-many linkages between students and guardians via `StudentGuardian`.
  - **Attributes:** Relationship type (`father`, `mother`, `legal_guardian`, `other`), `is_primary` flag, and `is_emergency_contact` flag.
  - **Constraints:** A student can have multiple emergency contacts, but only designated primary guardians receive official communications and financial billing.

---

### 6.7 Staff & Faculty Management (`apps.staff`)

#### Overview
Maintains employee profiles, department affiliations, academic qualifications, and employment states.

#### Functional Requirements
- **`FR-STF-01: Faculty Profile & Employee ID Uniqueness`**
  - **Description:** Maintain faculty records bound one-to-one with active `User` accounts.
  - **Constraints:** `employee_id` must be unique per tenant.
- **`FR-STF-02: Employment Taxonomy & Status Tracking`**
  - **Fields:** Employment type (`full_time`, `part_time`, `contract`, `visiting`), designation, academic qualifications, joined date, assigned department, and employment status (`active`, `on_leave`, `resigned`, `terminated`).
- **`FR-STF-03: Subject & Class Teacher Assignments`**
  - **Description:** Administrative personnel can assign faculty members to specific academic subjects and designate class teachers for specific sections.

---

### 6.8 Student Cohort Enrollments (`apps.enrollments`)

#### Overview
Maintains the official historical record of student class allocations per academic year.

#### Functional Requirements
- **`FR-ENR-01: Annual Class Allocation`**
  - **Description:** Links a student to a `ClassCohort` and `Section` within a specific `AcademicYear`.
  - **Constraints:** A student can only have one active enrollment per academic year per tenant (`unique_tenant_student_yearly_enrollment`).
- **`FR-ENR-02: Academic Progression & Promotion Workflow`**
  - **Description:** The system must record lifecycle states for enrollments: `active`, `promoted`, `repeating`, `transferred`, `completed`.
  - **Business Rules:** End-of-year batch promotion must transition prior enrollments to `promoted` or `repeating` before generating new enrollments for the succeeding academic year.

---

### 6.9 Attendance Tracking & Correction Workflows (`apps.attendance`)

#### Overview
Provides classroom and subject-level daily attendance tracking with automated anti-tampering and correction approval workflows.

#### Functional Requirements
- **`FR-ATT-01: Transactional Bulk Attendance Marking`**
  - **Description:** Teachers can submit attendance for an entire class section in a single payload (`POST /api/v1/attendance/records/bulk-mark/`).
  - **Inputs:** `section_id`, `date`, optional `subject_id`, and a list of entries `{ student_id, status, remarks }`.
  - **Allowed Statuses:** `present`, `absent`, `late`, `excused`.
  - **Business Rules:**
    - Must prevent duplicate entries on the same day for the same student/section/subject. Existing records must be safely updated rather than creating orphaned duplicates.
    - All updates occur in a single database transaction.
- **`FR-ATT-02: Attendance Correction Request Pipeline`**
  - **Description:** To prevent retrospective tampering, teachers cannot directly alter locked historical attendance records. They must submit a formal correction request.
  - **Workflow:**
    1. Teacher submits `AttendanceCorrectionRequest` specifying the target record, proposed new status, and justification reason.
    2. Request is created in `pending` status.
    3. Institutional Admin or Principal reviews the request (`POST /approve/` or `POST /reject/`).
    4. Upon approval, the system atomically updates the underlying `AttendanceRecord`, records the reviewer's ID, and logs an audit trail event.

```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant API as Attendance API
    participant DB as PostgreSQL
    actor Admin as Principal / Admin

    Teacher->>API: POST /attendance/records/bulk-mark/
    API->>DB: Atomic write AttendanceRecords
    DB-->>API: 200 OK (Marked)
    Note over Teacher,DB: Historical record becomes locked against direct overwrite
    Teacher->>API: POST /attendance/corrections/ (Proposed status & reason)
    API->>DB: Create CorrectionRequest (Status: PENDING)
    DB-->>Teacher: 201 Created
    Admin->>API: POST /attendance/corrections/{id}/approve/
    API->>DB: Update underlying AttendanceRecord & Mark Approved
    API->>DB: Record AuditLog Entry
    DB-->>Admin: 200 OK (Approved & Applied)
```

---

### 6.10 Examinations, Schedules & Marks Management (`apps.examinations`)

#### Overview
Manages institutional grade scales, examination scheduling, marks entry, and immutable result publication.

#### Functional Requirements
- **`FR-EXM-01: Configurable Grade Scales`**
  - **Description:** Institutions can configure grading rules defining letter grades, percentage thresholds (`min_score`, `max_score`), and GPA grade points (e.g., A+ = 90-100% = 4.0).
- **`FR-EXM-02: Examination Schedules & Max Mark Constraints`**
  - **Description:** Schedule exams (`midterm`, `final`, `quiz`, `assignment`, `term_end`) linked to academic years and class cohorts. Each exam subject has defined `date`, `max_marks`, and `pass_marks`.
- **`FR-EXM-03: Marks Entry & Validation`**
  - **Description:** Faculty members enter marks obtained per student per exam subject.
  - **Validation Rules:**
    - `marks_obtained` must be $\ge 0$ and $\le max\_marks$.
    - Can flag a student as `is_absent=True`, automatically setting marks to zero.
- **`FR-EXM-04: Exam Results Publication & Immutability Lock`**
  - **Description:** When all grading is finalized, an authorized administrator triggers result publication (`POST /api/v1/exams/exams/{id}/publish/`).
  - **Critical Business Rule:**
    - Setting `is_published=True` permanently locks all child marks records against further modification or deletion.
    - Subsequent `PATCH` or `DELETE` requests on marks belonging to a published exam must be rejected with HTTP `400 Bad Request` (`EXAM_RESULTS_ALREADY_PUBLISHED`).

---

### 6.11 Finance, Invoicing & Idempotent Payments (`apps.finance`)

#### Overview
Comprehensive accounts receivable subsystem managing fee structures, student invoice generation, and idempotent payment processing.

#### Functional Requirements
- **`FR-FIN-01: Fee Categories & Fee Structures`**
  - **Description:** Define standard institutional fees (e.g., "Tuition Fee", "Laboratory Fee", "Library Deposit") with recurrence frequencies (`one_time`, `annual`, `termly`, `monthly`) linked to class cohorts.
- **`FR-FIN-02: Automated Batch & Individual Invoice Generation`**
  - **Description:** Generates itemized invoices (`POST /api/v1/finance/invoices/generate/`) for enrolled students from active fee structures.
  - **Calculations (Server-Enforced):**
    - $Subtotal = \sum \text{Fee Structure Amounts}$
    - $Total = Subtotal - DiscountAmount$
    - $BalanceDue = Total - \sum \text{Completed Payments}$
  - **Status Transitions:** `draft` $\rightarrow$ `issued` $\rightarrow$ `partially_paid` $\rightarrow$ `paid` (or `overdue`, `void`).
- **`FR-FIN-03: Idempotent Payment Processing & Receipting`**
  - **Description:** Records payment collections (`POST /api/v1/finance/payments/record/`) with required `idempotency_key` HTTP header or body attribute.
  - **Business Rules:**
    - Replaying the same `idempotency_key` returns the existing transaction result without double-crediting or creating duplicate payments.
    - System verifies that payment amount does not exceed invoice `balance_due`.
    - Automatically updates invoice `balance_due` and transitions status to `paid` or `partially_paid`.
    - Generates a unique, non-repeating `receipt_number`.

```mermaid
stateDiagram-v2
    [*] --> Draft : Generated
    Draft --> Issued : Sent to Student / Parent
    Issued --> Partially_Paid : Partial Payment Received
    Partially_Paid --> Paid : Balance Due == 0
    Issued --> Paid : Full Payment Received
    Issued --> Overdue : Due Date Exceeded
    Partially_Paid --> Overdue : Due Date Exceeded
    Overdue --> Paid : Overdue Settled
    Issued --> Void : Cancelled / Withdrawn
```

---

### 6.12 Communications & Notifications (`apps.communications`)

#### Overview
Broadcasting institutional bulletins and delivering targeted notifications across communication channels.

#### Functional Requirements
- **`FR-COM-01: Targeted Announcements`**
  - **Description:** Administrators and authorized faculty can broadcast institutional circulars.
  - **Audience Targeting:** `all` (entire institution), `students` only, `teachers` only, or `parents` only.
- **`FR-COM-02: In-App & Multi-Channel Notifications`**
  - **Description:** System dispatches notifications for academic events (e.g., fee invoice issued, exam schedule published, attendance correction approved).
  - **Channels:** In-App, Email, SMS, WhatsApp.
  - **Capabilities:** Read/unread state tracking (`is_read=True`) and batch mark-all-read.

---

### 6.13 Immutable Compliance Audit Logging (`apps.audit`)

#### Overview
Tamper-proof compliance log capturing every security-relevant and state-altering operation across the platform.

#### Functional Requirements
- **`FR-AUD-01: Automatic Audit Capture`**
  - **Description:** System automatically logs mutations (`CREATE`, `UPDATE`, `DELETE`, `LOGIN`, `LOGOUT`, `PUBLISH`, `APPROVE`, `REJECT`).
  - **Attributes Captured:** Active tenant ID, actor user ID, client IP address, User-Agent, `X-Request-ID`, target resource type, resource UUID, timestamp, and pre/post state changes JSON.
- **`FR-AUD-02: Immutability Guarantee`**
  - **Description:** The `AuditLog` table is append-only. No API endpoint or application service shall expose `UPDATE` or `DELETE` methods on audit records.

---

### 6.14 Gemini AI Academic Tutor & Study Planning (`apps.common.ai`)

#### Overview
Integrates Google Gemini Large Language Models to deliver contextual AI tutoring, concept explanations, and personalized study schedules with SaaS tier gating.

#### Functional Requirements
- **`FR-AI-01: Plan-Gated Access Control`**
  - **Description:** Gemini AI features are restricted based on the tenant's SaaS subscription tier:
    - `Starter` Tier: Access denied with HTTP `403 Forbidden` (`PLAN_RESTRICTED`).
    - `Professional` & `Enterprise` Tiers: Full access.
    - SuperAdmin users: Bypass tier gating for testing and demonstrations.
- **`FR-AI-02: Interactive Academic Tutor (`/api/v1/ai/tutor/`)`**
  - **Description:** Students and educators can submit questions across academic subjects.
  - **Capabilities:** Incorporates subject matter context, historical chat messages, and educational pedagogical guidelines. Returns structured pedagogical explanations.
- **`FR-AI-03: Adaptive Multi-Day Study Plan Generator (`/api/v1/ai/study-plan/`)`**
  - **Description:** Generates structured multi-day study roadmaps based on subject, topic, and target study duration (e.g., 5-day or 14-day revision schedule).

---

## 7. Cross-Cutting Functional Requirements

### 7.1 Distributed Request Tracing
- Every HTTP request passing through the backend is intercepted by `RequestIDMiddleware`.
- If the incoming client request provides an `X-Request-ID` header, it is validated and propagated. Otherwise, a new UUIDv4 is generated.
- The `X-Request-ID` is stamped onto all log records, audit logs, and response headers.

### 7.2 Standardized JSON API Envelope
All platform API endpoints must conform to a predictable envelope structure:

#### Success Envelope (`2xx`)
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "count": 100,
    "current_page": 1,
    "page_size": 25,
    "request_id": "b78b66e8-...",
    "timestamp": "2026-10-20T10:00:00Z"
  }
}
```

#### Error Envelope (`4xx / 5xx`)
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input validation failed on one or more fields.",
    "details": {
      "admission_number": ["Student with this admission number already exists in this institution."]
    }
  },
  "meta": {
    "request_id": "b78b66e8-...",
    "timestamp": "2026-10-20T10:00:00Z"
  }
}
```

---

## 8. External System Interfaces & Integrations

| Interface / Component | Technology / Protocol | Operational Responsibility |
| :--- | :--- | :--- |
| **Relational Database** | PostgreSQL 16 (TCP 5432) | Primary transactional persistence, foreign key cascades, unique constraints, and indexes. |
| **Caching & Message Broker** | Redis 7 (TCP 6379) | Cache storage, session blacklist, and Celery asynchronous task message broker. |
| **Task Queue & Scheduler** | Celery 5.6 + Celery Beat | Asynchronous background processing (e.g., bulk invoice generation, email dispatch). |
| **Artificial Intelligence** | Google Gemini API (HTTPS REST) | Contextual academic tutoring, quiz generation, and study plan synthesis. |
| **Document Storage** | AWS S3 / MinIO (S3 API) | Encrypted storage for student admission documents, report cards, and fee receipts. |
| **Error Monitoring** | Sentry SDK | Real-time exception tracking and performance APM profiling. |

---

## 9. Non-Functional Requirements (NFRs)

### 9.1 Security & Data Isolation
- **Tenant Isolation:** Enforce absolute data boundary protection. No query shall ever return cross-tenant data. Cross-tenant modification attempts must return HTTP 404.
- **Credential Storage:** User passwords hashed using PBKDF2 with SHA-256 (Django default) or Argon2.
- **OWASP Compliance:** Active protection against SQL injection (ORM parameterized queries), XSS (JSON responses and sanitized inputs), and CSRF (SameSite cookie policies).
- **Transport Security:** All production traffic strictly enforced over HTTPS (TLS 1.3) with HSTS enabled (`Strict-Transport-Security: max-age=31536000`).

### 9.2 Performance & Scalability
- **API Response Latency:** P95 response times must remain under **250ms** for standard CRUD endpoints under standard load.
- **Database Query Efficiency:** All collection endpoints must utilize ORM `select_related` and `prefetch_related` to eliminate $N+1$ query bottlenecks.
- **Pagination:** Maximum page size capped at 100 items per page to prevent memory exhaustion.

### 9.3 Availability & Reliability
- **Health & Readiness Probes:**
  - `GET /api/v1/health/` — Verifies process liveness.
  - `GET /api/v1/ready/` — Actively verifies database and cache connectivity.
- **Graceful Error Handling:** Server-side exceptions must never expose raw stack traces or database schema internals to the client.

---

## 10. Data Dictionary & Key Entity Specifications

| Entity Name | Primary Key | Critical Fields | Relationship / Tenant Isolation |
| :--- | :--- | :--- | :--- |
| **`Tenant`** | UUID | `name`, `slug`, `institution_type`, `status`, `branding`, `timezone` | Root tenant entity; parent of all scoped models. |
| **`User`** | UUID | `email`, `first_name`, `last_name`, `phone_number`, `is_active` | Global user identity; connects to tenants via `Membership`. |
| **`Membership`** | UUID | `user_id`, `tenant_id`, `is_default`, `status` | Scopes a user to a specific tenant; holds assigned roles. |
| **`AcademicYear`** | UUID | `name`, `start_date`, `end_date`, `is_current` | Scoped to Tenant; sets active calendar. |
| **`ClassCohort`** | UUID | `academic_year_id`, `name`, `code` | Scoped to Tenant; represents grade/standard. |
| **`Section`** | UUID | `class_cohort_id`, `name`, `capacity`, `room_number` | Scoped to Tenant; classroom subdivision. |
| **`Student`** | UUID | `admission_number`, `first_name`, `last_name`, `dob`, `gender`, `status` | Scoped to Tenant; unique admission number per tenant. |
| **`Guardian`** | UUID | `first_name`, `last_name`, `phone_number`, `email` | Scoped to Tenant; linked to students via `StudentGuardian`. |
| **`Staff`** | UUID | `employee_id`, `designation`, `department_id`, `employment_type` | Scoped to Tenant; unique employee ID per tenant. |
| **`Enrollment`** | UUID | `student_id`, `academic_year_id`, `class_cohort_id`, `section_id` | Unique per (tenant, student, academic_year). |
| **`AttendanceRecord`** | UUID | `student_id`, `section_id`, `subject_id`, `date`, `status` | Unique per (tenant, student, date, section, subject). |
| **`Exam`** | UUID | `name`, `class_cohort_id`, `academic_year_id`, `is_published` | Scoped to Tenant; locks marks upon publication. |
| **`Mark`** | UUID | `exam_subject_id`, `student_id`, `marks_obtained`, `is_absent` | Scoped to Tenant; immutable after exam publication. |
| **`Invoice`** | UUID | `invoice_number`, `student_id`, `total_amount`, `balance_due`, `status` | Scoped to Tenant; unique invoice number per tenant. |
| **`Payment`** | UUID | `invoice_id`, `amount`, `payment_method`, `idempotency_key`, `status` | Scoped to Tenant; unique idempotency key per tenant. |
| **`AuditLog`** | UUID | `actor_id`, `action`, `resource_type`, `changes`, `request_id`, `timestamp` | Append-only; scoped to Tenant (or null for platform events). |

---

## 11. Verification & Acceptance Criteria

| Requirement ID | Verification Method | Acceptance Pass Criteria |
| :--- | :--- | :--- |
| **`FR-TEN-01`** | Automated Integration Test | Submitting valid registration creates Tenant, User, Membership, and returns 201 with auth tokens. |
| **`FR-AUTH-03`** | End-to-End RBAC Test | Request with `X-Tenant-ID` for a tenant where the user has no membership returns HTTP 403 `CROSS_TENANT_FORBIDDEN`. |
| **`FR-STU-01`** | Automated Transaction Test | Admission payload creates student, user, guardian link, and enrollment. Duplicate admission number causes complete transaction rollback. |
| **`FR-ATT-01`** | Service & API Test | Bulk marking 30 students executes in a single transaction. Repeated calls update existing day records without duplicate rows. |
| **`FR-ATT-02`** | Workflow Test | Non-admin teacher cannot directly modify locked records; approval of correction request alters status and generates audit log. |
| **`FR-EXM-04`** | State Lock Test | Triggering `/publish/` sets `is_published=True`. Subsequent `PATCH /exams/marks/{id}/` returns HTTP 400 rejection. |
| **`FR-FIN-03`** | Idempotency Test | Submitting two payment requests with identical `idempotency_key` records only one transaction; second response returns existing payment data. |
| **`FR-AUD-02`** | Security Test | Attempting `DELETE /api/v1/audit/{id}/` returns HTTP 405 Method Not Allowed; database table permits no row deletions. |
| **`FR-AI-01`** | Feature Gating Test | `Starter` plan tenant calling `/api/v1/ai/tutor/` receives HTTP 403 with `PLAN_RESTRICTED`; `Professional` plan receives 200 OK with AI response. |

---

*End of Functional Requirements Document (FRD) — OmniEducationalManagement Platform*
