# Zenod Sentinel — Vercel edition

A consolidated, Vercel-first application for verified-domain security posture checks.

## What is real (no mock data)

- Supabase Auth for real user accounts.
- Supabase Postgres for real domains, verification challenges, scan records, and reports.
- DNS TXT ownership verification using live DNS lookups.
- Live HTTPS response-header inspection and TLS certificate/protocol inspection.
- Per-user data filtering on every server API request.
- Reports are written to the database only after checks actually run.

There is no seeded/demo domain, fake scan, placeholder report, or fabricated metric. Empty accounts show empty states.

## Deliberate scope

This version is designed for domains you own or are explicitly authorized to assess. It requires DNS TXT verification before running checks. It performs only non-invasive HTTPS header and TLS checks. It does not perform port scans, subdomain enumeration, brute force, exploit validation, credential testing, or broad vulnerability-template execution.

The scan runs inside a bounded Vercel Node.js function; there is no Docker Compose, Celery worker, Redis queue, or persistent background process in this Vercel edition.

## Deploy

### 1. Create Supabase project

1. Create a project at https://supabase.com.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Project Settings → API, copy:
   - Project URL
   - anon/public key
   - service_role key (server secret; never expose it in browser code)

### 2. Push to GitHub

Upload this project root to a new GitHub repository. Do not upload `.env` or secrets.

### 3. Import into Vercel

1. Import the GitHub repository into Vercel.
2. Framework preset: Next.js.
3. Root directory: `./`.
4. Add these environment variables for Production, Preview, and Development:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY
```

5. Deploy.

### 4. Configure Supabase Auth

In Supabase → Authentication → URL Configuration, set the Site URL to your deployed Vercel URL. Add the Vercel URL to the allowed redirect URLs. Configure email confirmation according to your needs.

### 5. Verify a domain

1. Create an account and sign in.
2. Enter a domain you control.
3. Add the displayed TXT record at your DNS provider:
   - Name/Host: `_zenod-sentinel`
   - Type: `TXT`
   - Value: the exact generated value
4. Wait for DNS propagation and click **Verify DNS**.
5. Run checks after verification.

## Local development

```bash
npm install
cp .env.example .env.local
npm run dev
```

Set the three Supabase values in `.env.local`.

## API

All endpoints except framework assets require `Authorization: Bearer <Supabase access token>`.

- `GET /api/domains`
- `POST /api/domains/challenge` — `{ "domain": "example.com" }`
- `POST /api/domains/verify` — `{ "domainId": "<uuid>" }`
- `GET /api/scans`
- `POST /api/scans` — `{ "domainId": "<uuid>" }`
- `GET /api/scans/<scan-id>`

## Important production hardening

This is a functional MVP, not a completed enterprise security product. Before public commercial use:
- Add rate limiting and abuse monitoring to API routes.
- Add a stronger outbound-network policy and DNS-pinning strategy to mitigate DNS rebinding/SSRF risks.
- Add audit logging, alerting, backups, and database migrations.
- Configure custom-domain HTTPS, security headers, and Supabase key rotation.
- Review Vercel function duration/egress limits for your selected plan.
- Perform an independent security review.

The app does not claim to be a penetration-testing platform or a replacement for a qualified security assessment.
