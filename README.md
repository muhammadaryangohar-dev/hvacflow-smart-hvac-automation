# HVACFlow — Smart HVAC Service Management System

An end-to-end n8n automation that takes an HVAC lead from initial form submission all the way through appointment booking, technician dispatch, and daily reporting.

## What it does

**Module 1 — Lead Capture**
Webhook receives a new lead (name, phone, email, address, service required, message). A Code node generates a unique Lead ID, saves it to MongoDB, and sends the customer an email + SMS confirmation.

**Module 2 — AI Lead Classification**
Gemini AI reads the customer's message and returns a summary, service type (Installation/Repair/Maintenance), and urgency (Low/Medium/High/Emergency). Results are saved back to the lead in MongoDB and routed by urgency via a Switch node.

**Module 3 — Appointment Booking**
Creates an appointment record, queries available technicians from MongoDB, assigns the first free one, and books a Google Calendar event. Both the Emergency and Standard paths converge into this same booking flow.

**Module 4 — Technician Notification**
Geocodes the customer's address into a Google Maps link, then emails and texts the assigned technician the job details (customer, address, service type, map link, appointment time).

**Module 5 — Work Order Creation**
Generates a Work Order ID and saves a full record (customer info, technician info, service type, appointment details, status) to MongoDB.

**Module 6 — Customer Updates**
Emails and texts the customer to confirm their appointment and technician assignment. A Merge node combines both notification results before logging to MongoDB.

**Module 7 — Daily Analytics Report**
Runs every day at 8 AM. Counts the day's leads, appointments, completed jobs, and emergency requests, then emails a summary to the business owner.

## Tech stack

- **n8n** — workflow orchestration
- **MongoDB** — lead, appointment, technician, and work order storage
- **GeminiAI** — lead classification (urgency + service type)
- **Twilio** — SMS notifications (see known limitation below)
- **Gmail** — email notifications
- **Google Calendar** — appointment scheduling
- **Google Maps (HTTP Request)** — address geocoding

## Setup

1. Import `workflows/hvacflow.json` into your n8n instance.
2. Configure credentials for MongoDB, Gmail (OAuth2), Twilio, and Google Calendar — the workflow references credentials by name/ID only; no secrets are stored in this export.
3. Set the `GEMINI_API_KEY` environment variable in your n8n instance (Settings → Environment Variables, or your `.env` file) with your own Google Gemini API key. The "Gemini API - Classify Lead" node reads it via `{{$env.GEMINI_API_KEY}}`.
4. Set your MongoDB collections: `leads`, `appointments`, `technicians`, `workOrders`.
5. Activate the Webhook trigger and Schedule trigger.

## Known limitation — SMS delivery to Pakistani numbers

During testing, SMS/OTP delivery to Pakistani phone numbers was found to be broadly restricted across **multiple** SMS providers (Twilio, MSG91, Infobip, Plivo) — not a Twilio-specific issue, but a regional carrier/regulatory restriction affecting the industry generally.

To keep the workflow resilient, all three Twilio nodes have `Continue on error` enabled, so a failed SMS send does not block the rest of the flow — email notifications and all downstream MongoDB/Calendar/work-order logic continue to run normally regardless of SMS delivery status.

**Suggested improvement:** for regions with unreliable SMS delivery, consider adding WhatsApp Business API as a primary notification channel, since WhatsApp delivery to Pakistani numbers tends to be significantly more reliable than SMS.

## License

MIT (or update as you prefer)
