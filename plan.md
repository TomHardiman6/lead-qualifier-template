# Lead Qualifier AI Agent — Build Plan

## What This Is
A real estate lead qualifying AI agent (demo). A prospect fills out a form on a landing page. The system detects whether their phone number is mobile or landline, then engages them via SMS (mobile) or email (landline) with qualifying questions powered by Claude AI. The conversation branches based on buying vs selling. Qualified leads get booked into appointments. A dashboard tracks everything.

This is a demo — unqualified leads are simply marked as disqualified (no nurture sequences).

## Tech Stack
- **Backend**: Python + FastAPI
- **Frontend**: Next.js (App Router) + React + Tailwind CSS v4
- **Database**: Supabase (hosted PostgreSQL + realtime subscriptions)
- **Phone Detection**: Numverify API (mobile vs landline)
- **SMS**: Twilio
- **Email**: Mailgun (sending + inbound routing via webhook)
- **AI**: Claude API (Anthropic Python SDK) — Sonnet for conversation, Haiku for data extraction
- **Calendar**: Google Calendar API (OAuth 2.0)
- **Local Webhooks**: ngrok (Twilio + Mailgun need public URLs)

## Database Schema (Supabase)
Create these four tables:
- **leads**: id (uuid), name, email, phone, phone_type (mobile/landline), lead_type (buyer/seller), property_interest, status, qualification_data (jsonb), created_at
- **conversations**: id (uuid), lead_id (FK), channel (sms/email), status (active/closed), created_at
- **messages**: id (uuid), conversation_id (FK), direction (inbound/outbound), content (text), created_at
- **appointments**: id (uuid), lead_id (FK), appointment_type, datetime, status, notes, created_at

Enable Supabase Realtime replication on `leads` and `appointments` tables.

## Qualification Flow

### Lead Statuses
```
new → contacting → qualifying → qualified → appointment_booked → completed
                                    ↘ disqualified
                       ↘ unresponsive
```

### Buy/Sell Branching
The form captures whether the prospect is buying or selling. The AI follows the matching question set:

**Buyer Questions**: area, property type, budget, mortgage pre-approval, timeline, first-time buyer, working with another agent

**Seller Questions**: property location, property type, reason for selling, expected value, timeline, currently listed with another agent

### Disqualification Triggers
- Already working with another agent
- "Just browsing" / no timeline
- Can't proceed financially
- Explicitly not interested

### Appointment Types
| Type | For Whom |
|------|----------|
| Phone consultation | Buyers & Sellers |
| Property viewing | Buyers only |
| Property valuation | Sellers only |

## Build Phases

### Phase 1: Project Setup & Landing Page
- Initialize FastAPI backend with CORS, dotenv, and a health check endpoint
- Initialize Next.js frontend with Tailwind CSS v4
- Create the Supabase tables (schema above)
- Build a custom Supabase REST client with insert, select, select_one, update methods using httpx
- Build a landing page with a lead capture form: name, email, phone, buying or selling, property interest
- POST /api/leads endpoint: validate form, insert lead into Supabase, return success
- Configure Next.js rewrites to proxy /api/* to FastAPI (port 8000)

### Phase 2: Phone Detection & Lead Routing
- Integrate Numverify API to detect mobile vs landline from the phone number
- After lead insertion, call Numverify, store phone_type on the lead record
- Route: mobile → SMS path, landline → email path (don't send messages yet, just update status to "contacting")

### Phase 3: SMS Conversation (Twilio)
- Build Twilio SMS sending service
- Build Claude AI qualifier service:
  - System prompt includes the lead's type (buyer/seller), the question set, and conversation history
  - AI asks questions naturally one at a time, extracts qualification data into JSON after each response
  - Use Sonnet for conversation responses, Haiku for structured data extraction
- On lead creation (mobile): send first qualifying message via SMS, create conversation + message records
- POST /api/webhooks/twilio/inbound: receive SMS replies, match to lead by phone number, get AI response, reply via SMS, store messages
- Update lead status through the flow: contacting → qualifying

### Phase 4: Email Conversation (Mailgun)
- Build Mailgun email sending service (same sending domain you configure)
- Reuse the same AI qualifier — adjust the system prompt to tell Claude this is email (longer, more professional messages)
- On lead creation (landline): send first qualifying email, create conversation + message records
- POST /api/webhooks/mailgun/inbound: receive email replies (use Mailgun's `stripped-text` field to avoid quoted text), match to lead by email, get AI response, reply via email
- Configure a Mailgun inbound route in the Mailgun dashboard to forward to the webhook URL

### Phase 5: Appointment Booking, Disqualification & Follow-ups
- When AI determines the lead is qualified: update status to "qualified", offer appointment booking with available time slots
- Three appointment types: phone consultation (both), property viewing (buyers), property valuation (sellers)
- When lead picks a slot: create appointment record, update lead status to "appointment_booked"
- Google Calendar integration: OAuth 2.0 flow (one-time browser consent saves refresh token), create calendar events when appointments are booked
- Disqualification: when AI detects a disqualification trigger, update status and close the conversation
- Follow-up system: POST /api/followups/check — find leads stuck in "qualifying" with no recent messages, send a follow-up nudge. After multiple unanswered follow-ups, mark as unresponsive.

### Phase 6: Dashboard
- Dashboard layout: sidebar navigation + top bar, teal/dark theme with Tailwind CSS v4
- **Leads overview page** (/dashboard): stats cards (total, qualifying, qualified, appointments), filterable/searchable leads table with status badges
- **Filter pages**: /dashboard/buyers, /dashboard/sellers, /dashboard/qualified, /dashboard/disqualified — each reuses the leads overview component with a pre-applied filter
- **Lead detail page** (/dashboard/leads/:id): two-column layout — left column shows lead info + qualification data + appointment, right column shows full conversation history
- **Appointments page** (/dashboard/appointments): appointments grouped by type with lead info
- **Dashboard API**: GET /api/dashboard/leads, /leads/:id, /appointments, /stats
- **Realtime updates**: Subscribe to Supabase Realtime on leads and appointments tables — dashboard updates live without refresh

## Environment Variables

### backend/.env
```
SUPABASE_URL=
SUPABASE_KEY=           # service_role key
NUMVERIFY_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=    # your Twilio phone number
ANTHROPIC_API_KEY=
MAILGUN_API_KEY=
MAILGUN_DOMAIN=         # your Mailgun sending domain
MAILGUN_FROM_EMAIL=     # e.g. john@mail.yourdomain.com
```

### frontend/.env.local
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

### Google Calendar
Place `credentials.json` (OAuth client secret from Google Cloud Console) in the backend directory. On first run, a browser consent flow creates `token.json` automatically.

## How to Run
1. **ngrok**: `ngrok http 8000` — copy the public URL
2. **Twilio**: Set SMS webhook to `https://<ngrok-url>/api/webhooks/twilio/inbound`
3. **Mailgun**: Set inbound route to forward to `https://<ngrok-url>/api/webhooks/mailgun/inbound`
4. **Backend**: `cd backend && pip install -r requirements.txt && python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload`
5. **Frontend**: `cd frontend && npm install && npm run dev`
6. **Landing page**: http://localhost:3000 | **Dashboard**: http://localhost:3000/dashboard
