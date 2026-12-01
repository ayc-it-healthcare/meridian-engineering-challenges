# Meridian Audit Trail – Tamper-Evident Logging & Access Monitoring

**Area:** Security · Compliance

In healthcare software, being able to prove who did what, and when, matters as much as the feature itself. When a pharmacy employee changes a price, edits inventory, issues a refund, or views a customer's order history, Meridian must record it in a way that cannot be quietly altered afterwards, and it should notice when someone's behavior looks unusual. Your task is to build Meridian's audit and access-monitoring service.

## Core Requirements

1. **Audit event model.** Design an audit event schema (actor, role, pharmacy, action, target, before and after values, timestamp, source IP or device) and a small mock Meridian API in Python (FastAPI or Flask) whose actions (login, view order, edit inventory, change price, refund) emit audit events.
2. **Tamper evidence.** Store events in an append-only log in which each entry is linked to the previous one by a cryptographic hash (a hash chain), with periodic signed checkpoints. Build a verification tool that detects and pinpoints any modified, deleted, or reordered entry.
3. **Access control.** Role-based access (owner, pharmacist, technician, platform admin) following least privilege, with audit events for denied attempts as well as successful ones.
4. **Anomaly detection.** Detect suspicious patterns such as bulk viewing of customer records, logins at unusual times or from unusual locations, repeated failed logins, and price changes outside business hours, using rules and/or simple statistics, and raise alerts.
5. **Investigation interface.** A CLI or simple web UI for searching the audit log by user, pharmacy, action, and time range, and for exporting a report on a single incident.
6. **Forensics exercise.** Seed your log with a realistic insider-misuse scenario, then write a short investigation report showing how your tools detected it and reconstructed the timeline.

## Stretch Goals (Optional)

- Write-once storage (e.g., object-lock style) or an external timestamping service for checkpoints.
- Redaction of personal information in audit payloads, with a justification for what you kept.
- A mapping of your controls to the HIPAA Security Rule's audit-control requirements.
- A performance test with more than one million events.

## What to Submit

- A GitHub repository with a README covering setup, the architecture, your threat model, and your AI Usage section.
- Your investigation report (in the README or as a separate PDF).
- A 5–7 minute demo video showing normal activity, the verification tool catching an altered entry, and an anomaly alert.
