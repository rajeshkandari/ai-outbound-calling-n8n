# AI Outbound Calling Workflow (n8n + ElevenLabs + Google Sheets)

An automated B2B outbound calling workflow built with **n8n**, **Google Sheets**, and **ElevenLabs Conversational AI**. It reads eligible leads from a spreadsheet on a schedule, enforces Indian business hours (9:00 AM–9:00 PM IST), places personalized AI voice calls over a SIP trunk, caps retries, and logs each call result back to the sheet.



* **Scheduled outreach:** Runs twice daily (10:00 and 17:30 by the n8n instance clock).
* **Business-hours gating:** Only places calls between **9:00 AM and 9:00 PM IST** (`Asia/Kolkata`).
* **Batch processing & retry limits:** Processes leads in batches of 3, skips leads already marked `Initiated`, and caps `failed` lead retries at **3 attempts**.
* **Phone normalization:** Formats Indian mobile numbers into E.164 format (`+91XXXXXXXXXX`) and skips invalid numbers.
* **Personalized AI calls:** Passes dynamic lead variables (`Contact_Name`, `Location`, `Attribute_1`, `Attribute_2`) to an ElevenLabs Conversational AI agent via SIP trunk.
* **Closed-loop logging:** Writes call status, conversation ID, SIP call ID, timestamp (IST), and updated attempt count back to Google Sheets, matched on `Lead_ID`.

## Workflow Architecture

```text
Schedule Trigger (10:00 & 17:30)
        │
        ▼
Get row(s) in sheet (Google Sheets)
        │
        ▼
Loop Over Items (batch size: 3) ◄─────────────┐
        │                                     │
        ▼                                     │
If (IST hour >= 21?) ── True ───────────────┤
        │                                     │
      False                                   │
        ▼                                     │
Code in JavaScript                            │
(9 AM–9 PM IST check, status filter,          │
 +91 phone normalization, attempt counter)    │
        │                                     │
        ▼                                     │
HTTP Request (POST to ElevenLabs SIP API)     │
        │                                     │
        ▼                                     │
Update row in sheet (matched on Lead_ID)      │
        │                                     │
        ▼                                     │
Wait ─────────────────────────────────────────┘
```

> **Where the conversational AI lives:** The voice agent's prompt, voice, and conversation logic are configured inside ElevenLabs—outside this workflow JSON. The Google Sheet schema also includes qualification columns (such as `Recommended_Product`, `Call_Summary`, and `Transferred_To_Rep`), which are excluded from this workflow's update mapping and expected to be populated by a separate post-call webhook or agent tool.

## Google Sheet Schema

Create a Google Sheet (default tab name `Leads`) with at least the following active columns:

| Column | Purpose |
| ----- | ----- |
| `Lead_ID` | Unique row identifier used to match updates back to the sheet. |
| `Phone_Number` | Lead phone number (normalized to `+91XXXXXXXXXX` during the run). |
| `Contact_Name` | Personalization variable passed to the ElevenLabs agent. |
| `Location` | City/location variable passed to the ElevenLabs agent. |
| `Attribute_1` | Custom variable passed to the agent (e.g., years in operation). |
| `Attribute_2` | Custom variable passed to the agent (e.g., working capital). |
| `Call_Status` | Controls eligibility: blank, `failed`, or `retry` are called; `Initiated` is skipped. |
| `call_attempt_count` | Tracks call attempts; `failed` leads stop after 3 attempts. |
| `Conversation_Id` | ElevenLabs conversation ID returned by the API. |
| `sip_call_id` | SIP trunk call ID for tracing and debugging. |
| `success` | API response message written back on each attempt. |
| `message` | API message field returned by the ElevenLabs endpoint. |
| `NowTimestamp` | Timestamp of the call attempt in `dd/MM/yyyy HH:mm:ss` (`Asia/Kolkata`). |

## Setup & Import Guide

1. **Import the workflow into n8n**
   * Open your n8n instance and go to **Workflows → Import from File**.
   * Select `AI-calling-workflow-redacted.json`.
2. **Connect Google Sheets credentials**
   * Open **Get row(s) in sheet** and **Update row in sheet**.
   * Replace `YOUR_CREDENTIAL_ID` / `YOUR_CREDENTIAL_NAME` with your Google Sheets OAuth2 credential.
   * Replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID and select the `Leads` tab.
3. **Configure the ElevenLabs HTTP Request node**
   * Replace `YOUR_ELEVENLABS_API_KEY` (ideally stored as an **n8n Header Auth credential**, not plain text).
   * Replace `YOUR_ELEVENLABS_AGENT_ID` with your ElevenLabs Conversational AI agent ID.
   * Replace `YOUR_AGENT_PHONE_NUMBER_ID` with your connected SIP trunk phone number ID.
   * Confirm the endpoint URL (`https://api.in.residency.elevenlabs.io/v1/convai/sip-trunk/outbound-call`) matches your ElevenLabs data residency region.
4. **Verify the Wait node**
   * Configure an explicit wait interval (for example, a fixed number of seconds) so the workflow pauses cleanly between batches instead of waiting indefinitely on a webhook.
5. **Test before activating**
   * Run a manual test with 1–2 test phone numbers and verify the row updates properly in Google Sheets.

## Production Checklist / Known Limitations

Before running this workflow in production, address these items:

* **Move the API key to n8n credentials:** Store the ElevenLabs API key using n8n's credential manager rather than hardcoding it in the HTTP Request node. Rotate any key that was previously saved in plain text.
* **Stop after-hours loops cleanly:** The `If` node currently routes after-hours items back into `Loop Over Items` instead of exiting. The JavaScript node still blocks calls after 9 PM IST, so no off-hours calls are placed, but updating the branch avoids unnecessary executions.
* **Explicitly set schedule timezone:** The cron expressions (`0 10 * * *` and `30 17 * * *`) inherit the n8n instance timezone. If the instance runs in UTC, those trigger at 15:30 and 23:00 IST. Set the workflow timezone to `Asia/Kolkata` in n8n workflow settings.
* **Confirm the Wait node mode:** The Wait node parameters are blank in the exported template—verify it is set to wait a fixed time interval before activating the schedule.

## Files in This Repository

* `AI-calling-workflow-redacted.json` — Redacted n8n workflow export ready for import.
* `README.md` — Project overview, architecture, schema, and setup instructions.
