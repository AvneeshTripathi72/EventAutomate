# EventAutomate — Campus & School Event Automation Platform

EventAutomate is a full-stack web application built for managing college and school events, student fests, hackathons, workshops, club registrations, team formations, and paid ticketing. It equips student councils, campus clubs, and institutions with a dynamic registration form builder, Razorpay checkout and webhooks, participant/team dashboards, mass email announcements, and permanent analytics tables.

---

## Key Features

- **Dynamic Event Form Builder (`src/components/builder/`)**: Drag-and-drop registration forms with custom student fields (Roll No, College Email, Department, Year, Team details).
- **Razorpay Payments & Webhooks (`src/actions/payment.ts`, `src/app/api/webhooks/razorpay/`)**: Native Razorpay checkout modal with HMAC-verified webhook reconciliation so payments and registrations persist even if attendees close their browser early.
- **Participant & Team Management (`src/actions/submissions.ts`, `src/actions/teams.ts`)**: Extracts participant and team entries from form submissions for event organizers.
- **Broadcast Announcements & Email Templates (`src/lib/email.ts`, `src/lib/templates/`)**: Sends mass announcements, verification codes, payment confirmations, and registration passes via Nodemailer.
- **Permanent Analytics Records (`analytics_teams`, `analytics_payments`, `analytics_users`)**: Retains registration and payment history via Supabase PostgreSQL triggers even if original forms are archived.
- **Role-Based Access Control**: Multi-organization workspace under `/dashboard/[orgSlug]` plus Super Admin management under `/dashboard/admin`.
- **Modern UI**: Next.js App Router, React 19, Tailwind CSS v4, shadcn/ui, Recharts, and Lucide icons.

---

## Project Structure

```text
src/
├── actions/                     # Next.js Server Actions (auth, forms, payments, teams, emails, admin)
├── app/
│   ├── (auth)/                  # Login & signup routes
│   ├── api/                     # API routes (Razorpay webhooks, upload)
│   ├── dashboard/[orgSlug]/     # Organization workspace (forms, teams, analytics-teams, billing, members)
│   ├── dashboard/admin/         # Super Admin management console
│   ├── f/[formId]/              # Public registration form & confirmation pages
│   └── onboarding/              # Organization onboarding flow
├── components/
│   ├── builder/                 # Drag-and-drop form builder layout, canvas & properties panel
│   ├── forms/                   # Form card actions
│   ├── notifications/           # Broadcast notification composer
│   ├── teams/                   # Team manager views
│   └── ui/                      # Reusable shadcn/ui primitives
├── hooks/                       # Custom React hooks
├── lib/
│   ├── env.ts                   # Centralized environment variable loader
│   ├── email.ts                 # Nodemailer transport wrapper
│   ├── ram-store.ts             # In-memory fallback store for local/demo mode
│   ├── supabase/                # Supabase browser, server, middleware & admin clients
│   └── templates/               # HTML email templates (OTP, payment, registration, reset)
└── middleware.ts                # Supabase session refresh middleware
```

---

## Tech Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI**: Tailwind CSS v4, shadcn/ui, Framer Motion, Recharts, Lucide React
- **Database & Auth**: Supabase (PostgreSQL, Row Level Security, SSR Auth)
- **Payments**: Razorpay API + Webhooks
- **Email & Storage**: Nodemailer (SMTP), Cloudflare R2

---

## Environment Setup

Copy `.env.example` to `.env.local` and fill in your credentials (never commit `.env.local`):

```bash
cp .env.example .env.local
```

Required and optional environment variables:

| Category | Variables |
|---|---|
| **Supabase** | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` |
| **Razorpay** | `NEXT_PUBLIC_RAZORPAY_KEY_ID`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` |
| **Admin** | `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_PASSWORD` |
| **Email (SMTP)** | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` |
| **Cloudflare R2** | `CLOUDFLARE_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `NEXT_PUBLIC_R2_PUBLIC_URL` |

---

## Installation & Running Locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Database Schema Notes

- `submissions` inserts sync automatically to `analytics_users` via Supabase Postgres triggers.
- `payments` inserts sync to `analytics_payments`.
- `analytics_teams` (see `create_analytics_teams.sql`) retains permanent team registration records independently of archived forms.

---

## Deployment & Security

- Optimized for **Vercel** — configure all variables from `.env.example` in your Vercel Project Settings.
- **Never commit real API keys, service role tokens, SMTP app passwords, or admin credentials** into `next.config.ts` or `src/lib/env.ts`.
