# Helpr

A marketplace that connects clients with home service professionals such as plumbers and electricians. Clients describe their problem, find a nearby professional and book an appointment. An AI assistant reads the request and suggests the right kind of professional.

Built for IFT3150 (Computer Science Project) at Université de Montréal, winter 2025.

## Features

- Search professionals by category, skill and location
- Appointment booking with request, confirmation and cancellation flow
- Real-time chat between clients and professionals
- Request triage with Google Gemini
- Push notifications and reviews
- Admin dashboard for managing professionals

## Stack

Next.js 15, React 19, TypeScript, Tailwind CSS, NextAuth, Drizzle ORM, PostgreSQL (Neon), Pusher, Firebase Cloud Messaging, Upstash, FastAPI.

## Running locally

Requires Node.js 20+, Python 3.11+ and a PostgreSQL database.

```bash
cp .env.example .env.local   # fill in the values
npm install
npm run db:migrate
npm run dev
```

The AI service runs separately:

```bash
pip install -r requirements.txt
python app.py
```
