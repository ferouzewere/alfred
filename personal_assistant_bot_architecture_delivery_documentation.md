# Personal Assistant Assistant Bot (Telegram → WhatsApp Ready)

## 1. Problem Statement
Individuals capture tasks, reminders, plans, and thoughts in unstructured ways (chat messages, notes, memory). This creates fragmentation, missed follow‑ups, and poor prioritization. The goal is to build a personal assistant application that accepts natural language messages, organizes them into structured entities, stores them reliably, and triggers actions such as reminders and summaries.

Phase 1 targets a single-user assistant accessible from anywhere via Telegram, designed from the start to meet WhatsApp Business Platform constraints for future integration.

---

## 2. Vision & Objectives

### Core Vision
A "second brain" assistant that:
- captures messy human input
- converts it into structured actionable data
- persists it
- automates reminders and summaries
- scales into multi-channel (Telegram + WhatsApp) delivery

### Phase 1 Objectives
- Receive messages via Telegram
- Classify into task/reminder/note/plan
- Persist to database
- Provide confirmation responses
- Maintain architecture compatible with Meta Cloud API

---

## 3. Scope

### In Scope (Phase 1)
- Telegram bot integration
- Webhook-based ingestion
- Basic NLP classification (rules or LLM-ready)
- SQLite persistence
- One-user testing deployment

### Out of Scope (Phase 1)
- WhatsApp templates + approvals
- Multi-user auth + roles
- Calendar/email integrations
- Advanced agent execution

---

## 4. Design Guidelines (Meta-Compatible from Day One)

### Channel-Agnostic Core
Assistant logic must not depend on Telegram specifics.

### Message Policy Layer
Support future WhatsApp constraints:
- 24-hour messaging window
- template-required proactive notifications

### Separation of Concerns
Adapters only translate channel payloads.
Core handles intent + storage.

---

## 5. High-Level Architecture

```
Telegram Adapter      WhatsApp Adapter (future)
      |                     |
      v                     v
  Normalized Message Ingress Layer
      |
      v
 Assistant Core (Parsing + Rules)
      |
      v
 Persistence Layer (Tasks/Notes/Reminders)
      |
      v
 Scheduler + Notification Dispatcher
      |
      v
 Channel Policy Layer (Template vs Freeform)
```

---

## 6. Data Model Blueprint

### Entities
- Task
- Reminder
- Note
- Plan

### Example Storage Schema
| Field | Description |
|------|-------------|
| id | unique identifier |
| user_id | phone number or chat identity |
| type | task/reminder/note/plan |
| content | raw text |
| due_time | optional |
| status | pending/completed |
| created_at | timestamp |

---

## 7. Project Phases

### Phase 1 — Capture & Store (Week 1)
- Telegram webhook receiver
- Classification logic
- SQLite database
- Deploy on Render

Deliverable: assistant saves messages + confirms.

### Phase 2 — Retrieval & Organization (Week 2)
- Query commands: list tasks/reminders
- Tagging + categories
- Daily digest via scheduler

### Phase 3 — Automation Layer (Week 3–4)
- Reminder triggers
- Background workers
- Policy-aware notification formatting

### Phase 4 — WhatsApp Expansion (Month 2)
- Meta Cloud API integration
- Template registration
- Opt-in tracking
- Multi-channel dispatcher

### Phase 5 — Multi-User + Productization (Month 3+)
- Auth + tenant separation
- User preferences
- Analytics + monitoring
n---

## 8. Bottlenecks & Risks

### WhatsApp Compliance
- Template approvals slow iteration
- Messaging window restrictions

### Scheduling Reliability
- Reminder jobs must persist across restarts

### LLM Parsing Errors
- Incorrect extraction of dates/intents
- Need validation layer

### Deployment Constraints
- Free tiers sleep services

---

## 9. Optimization Blueprint (Start Right)

- Use adapters to isolate channels
- Store structured fields early
- Introduce async processing for reminders
- Add audit logging for all messages
- Design template registry even before WhatsApp launch

---

## 10. Testing Setup

### Unit Tests
- Message classification
- DB persistence

### Integration Tests
- Telegram webhook payload simulation
- Reminder scheduler trigger

### Future WhatsApp Tests
- Template fallback enforcement
- Opt-in state tracking

---

## 11. Production Steps

### Deployment Pipeline
1. Push to GitHub
2. Render Web Service deploy
3. Configure environment variables
4. Register Telegram webhook

### Monitoring
- Log ingestion
- Error alerts
- Message delivery confirmation

---

## 12. Timelines Summary

| Phase | Duration | Outcome |
|------|----------|---------|
| Phase 1 | 1 week | Capture + store |
| Phase 2 | 1 week | Retrieve + digest |
| Phase 3 | 2 weeks | Automation + reminders |
| Phase 4 | 1 month | WhatsApp integration |
| Phase 5 | ongoing | Multi-user product |

---

## 13. Room for Expansion

- Calendar sync
- Teams + Email alerts
- Voice notes
- AI prioritization + planning
- Enterprise workflow automation

---

## Final Note
This assistant is best approached as a modular automation platform, not a chatbot toy. Telegram provides rapid iteration; WhatsApp introduces compliance constraints that must be respected through architecture, not hacks.

