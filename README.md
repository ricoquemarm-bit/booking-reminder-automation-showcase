# Booking & Reminder Automation — Portfolio Showcase

![Exact workflow shown on Rico Integration](docs/portfolio-preview.png)

![n8n](https://img.shields.io/badge/n8n-Orchestration-FF6D5A?logo=n8n&logoColor=white) ![Booking](https://img.shields.io/badge/Automation-Booking_Operations-12366D) ![Timezone](https://img.shields.io/badge/Timezone-America%2FNew__York-2E8B57)

A portfolio-safe case study for connecting appointment booking with confirmations, timed reminders, status updates, internal visibility, and no-show recovery.

## Architecture

```mermaid
flowchart LR
  A[Booking request] --> B[Validate request]
  B --> C[Check availability]
  C -->|Available| D[Create calendar event]
  C -->|Unavailable| E[Offer alternatives]
  D --> F{Contact consent?}
  F -->|Yes| G[Confirmation and reminders]
  F -->|No| H[Calendar only]
  G --> I[Status event]
  I -->|No-show| J[Rebooking recovery]
  I --> K[Operations audit]
```

## What this demonstrates

- Calendar and appointment workflow orchestration
- Timezone-aware reminder logic
- Consent-based customer communications
- Reschedule, cancellation, and no-show handling
- Auditable operational outcomes

The included six-node n8n demo is offline and sanitized. It contains no customer identity, contact detail, calendar ID, credential, endpoint, webhook, or production message. The complete implementation remains private.

[Rico Integration](https://ricointegration.com/)
