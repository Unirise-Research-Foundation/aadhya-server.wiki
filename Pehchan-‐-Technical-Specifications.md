Pehchan is the foundational Person Information System of the Aadhya ecosystem. It captures a holistic understanding of individuals while prioritizing privacy and minimizing personally identifiable information (PII). Profiles evolve dynamically based on interactions, enabling personalized learning, insights, and analytics.

---

## Table of Contents

1. [Overview](#overview)  
2. [Architecture](#architecture)  
3. [Technology Stack](#technology-stack)  
4. [Data Model](#data-model)  
5. [Activities & Scoring](#activities--scoring)  
6. [APIs](#apis)  
7. [Analytics & Reporting](#analytics--reporting)  
8. [Frontend](#frontend)  
9. [Authentication & Authorization](#authentication--authorization)  
10. [Deployment & Observability](#deployment--observability)  
11. [Audit Logging & Sensitive Data Handling](#audit-logging--sensitive-data-handling)  
12. [Contribution Guidelines](#contribution-guidelines)  

---

## Overview

Pehchan focuses on **representation over identification**, building a dynamic, score-based profile of each individual across these dimensions:

- **Intelligences:** Based on Gardner’s Multiple Intelligences  
- **Physical Attributes:** Mobility, sensory conditions, motor abilities  
- **Personality Traits:** Introversion/extroversion, emotional responsiveness, social confidence  
- **Financial Situation:** General indicators of financial health (non-PII)  
- **People Around Them:** Parents, guardians, teachers, peers  
- **General Metadata:** Region, language, socio-cultural background  

Profiles are **activity-driven**, continuously evolving, and inform downstream modules (content delivery, skill mapping, job matching).

---

## Architecture

- **Backend:** NestJS modular monolith  
- **Frontend:** Vanilla React  
- **Database:** PostgreSQL (relational), with JSONB for flexible attribute storage  
- **Deployment:** Docker container on AWS  
- **Observability:** CloudWatch logs, Sentry for error tracking  
- **Open Source License:** MIT  

---

## Technology Stack

| Layer              | Technology                  |
|-------------------|-----------------------------|
| Backend Framework | NestJS                      |
| Database          | PostgreSQL (JSONB for attributes) |
| Frontend          | React (vanilla)             |
| Auth              | Phone number + OTP          |
| Deployment        | Docker, AWS                 |
| Error Tracking    | Sentry                      |
| Logging           | AWS CloudWatch              |

---

## Data Model

### Core Tables

- **users**: Stores all users (person, teacher, parent) with role-based access  
- **profiles**: One-to-one with user, JSONB column for attribute scores per dimension  
- **assessments**: Groups of activities forming a single evaluation  
- **activities**: Individual assessment items mapped to a single profile attribute  
- **activity_results**: Stores each activity attempt, score contribution, and provenance metadata  
- **audit_logs**: Tracks all manual updates and system changes 


### JSONB Attribute Example

```json
{
  "intelligences": {
    "linguistic": 80,
    "logical_mathematical": 60,
    "spatial": 50
  },
  "personality": {
    "introversion": 70,
    "emotional_responsiveness": 90
  },
  "physical_attributes": {
    "mobility": 95,
    "vision": 65
  }
}
```

## Activities & Scoring

- Activity Types: MVP uses quizzes; extensible to games, observations, passive events
- Mapping: Each activity updates a single attribute
- Scoring Model:
  - Weighted moving average to combine historical score with new contribution
  - Confidence/provenance stored per update (timestamp, source)
  - Manual overrides supported with full audit logs
- Optional Future Enhancements: Score decay over time, multi-attribute activities

## APIs

MVP APIs include:
- CRUD
 - Users, Profiles, Assessments, Activities, Activity Results
- Read-only
 - Profile data for analytics dashboards
 - Comparative insights for teachers and parents

## Analytics & Reporting

Insights available:

- Attribute-level intelligence reports and recommendations
- Trends over time for scores and activity engagement
- Activity completion patterns
- Comparative insights for teachers (assigned students)

## Frontend
- Vanilla React, standard accessibility standards
- Users can view their own scores and analytics
- Teachers/parents view comparative analytics of assigned users along with their own scores

## Authentication & Authorization
- Auth: Phone number + OTP
- Roles: Person, Teacher, Parent, Admin
- Access Control: RBAC + relationship-based filtering (teachers/parents see assigned individuals)

## Deployment & Observability

- Single Docker container
- Hosted on AWS
- Logging via CloudWatch
- Error tracking via Sentry
- Secrets management via Doppler
- Health checks and monitoring optional for MVP

## Audit Logging & Sensitive Data Handling

- All manual profile changes and activity results logged in audit_logs
- PII minimized — phone number is the only direct identifier
- JSONB profile attributes avoid storing sensitive financial or personal info
- Provenance metadata stored for each score update (source, timestamp)

## Contribution Guidelines

- Code Style: Prettier + ESLint
- Pull Requests: Must include tests and description of changes
- Issue Templates: Bug reports, feature requests, and questions
- License: MIT
- Sensitive Data Handling: Contributors must avoid storing PII in code or data; all user data must respect privacy-first principles


