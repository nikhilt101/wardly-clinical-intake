# Wardly Clinical Intake Agent

A web-based AI agent that conducts structured pre-visit clinical intakes with patients and generates a clinician-ready brief (CC, HPI, ROS) at the end.

Built as part of the Wardly Founding Engineer take-home exercise.

 
---

## What it does

The agent guides a patient through a full intake conversation in three stages:

1. **Chief Complaint** — asks the primary reason for the visit in the patient's own words
2. **HPI** — works through the OLDCARTS framework conversationally, one question at a time, adapting based on what the patient says
3. **Review of Systems** — screens relevant systems based on the chief complaint, then closes the intake warmly

At the end, it generates a structured clinical brief with:
- Chief complaint in the patient's own words
- Full OLDCARTS breakdown
- Flowing HPI narrative written in third person (note-ready)
- ROS with positives and negatives per system
- Red flag highlights
- Suggested initial workup

---

## Demo

| Intake conversation | Generated clinical brief |
|---|---|
| One question at a time, empathetic tone | Structured CC / HPI / ROS output |
| Stage tracker (CC → HPI → ROS → Brief) | Copy-to-clipboard for EHR paste |
| Adapts follow-ups to patient answers | Flags red flag symptoms |

---

## Architecture

Single-file frontend app — no backend, no build step. Runs entirely in the browser.

```
index.html
├── UI layer          — pure HTML/CSS, no framework
├── Conversation loop — vanilla JS, manages chat history
└── Two API calls     — both to Anthropic /v1/messages
```

 
---

 
