# APEX #2 — Follow-Up Sequence Engine

Automated follow-up workflow in the APEX B2B sales suite. Runs timed, personalized follow-up sequences for leads that don't convert immediately.

## What it does
- Triggered by APEX #1 when a lead is qualified but not yet converted
- Waits on a configurable delay schedule
- Sends personalized follow-up messages via email using lead context from CRM
- Logs all touchpoints back to the CRM
- Stops the sequence automatically on reply detection

## Stack
n8n, OpenAI (GPT-4o-mini), CRM API, Email (SMTP/SendGrid), Docker (Render)

## Status
Active — handles the full post-qualification follow-up loop for APEX leads.
