# CRM SaaS with Social Integration — SPEC

## 1. Project Overview

**Client:** Freelancer.com buyer — cloud CRM, first release focuses on contact management + social media integration. Needs production-grade SaaS architecture ready for future feature scaling.

**Goal:** Multi-tenant CRM MVP with:
- Contact management (create/import/segment/search)
- Social OAuth (profile data + last 5 posts per platform)
- Responsive UI (Vue.js or React)
- Secure auth + role-based permissions
- Stripe billing hook (ready for activation)
- CI/CD → staging subdomain
- Test coverage audit

**Stack:** Vue.js frontend, Laravel/PHP or Node.js backend, MySQL, Stripe

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Vue.js SPA (frontend)                                         │
│  ───────────────────────────────────────────────────────────    │
│  Auth Guard → JWT token → API calls                            │
│  Contact List | Contact Detail | Social Profile | Settings     │
└────────────┬─────────────────────────────────┬──────────────────┘
             │ HTTPS REST / GraphQL              │
┌────────────▼─────────────────────────┬──────────────────────────┐
│  Laravel Backend (API)              │  Stripe Hook             │
│  ─────────────────────────────────   │  ────────────────────    │
│  Middleware: Auth / RBAC / Tenant   │  billing.webhook()       │
│  Controllers:                        │  → activate / suspend    │
│  ContactController (CRUD + search)  │  subscription lifecycle   │
│  SocialController (OAuth + posts)   │                          │
│  UserController (invite + roles)    │                          │
└──────┬────────────┬─────────────────┴──────────────────────────┘
       │            │
   ┌───▼────┐   ┌──▼──────────────┐
   │ MySQL   │   │ Social APIs     │
   │ ───────│   │ ──────────────── │
   │ tenants │   │ Twitter/X OAuth │
   │ contacts│   │ LinkedIn OAuth  │
   │ users   │   │ Facebook OAuth  │
   │ social  │   │                 │
   │ profiles│   └─────────────────┘
   └─────────┘
```

**Multi-tenancy strategy:** Tenant ID column on all data tables. Middleware injects `tenant_id` from JWT into every query. Row-level security ensures tenants never see each other's data.

---

## 3. Workstreams

### WS1 — Auth & Multi-Tenancy
- Email signup → email confirm → JWT issued
- JWT contains `user_id` + `tenant_id` claims
- Middleware on all protected routes validates JWT + injects tenant context
- Role-based: `owner` (full), `admin` (manage users), `member` (contacts only)

### WS2 — Contact Management
- CRUD contacts with fields: name, email, phone, company, tags, notes, social links
- Search: full-text on name/email/company (MySQL FULLTEXT or Elasticsearch for scale)
- Segmentation: tag-based + filter by source/status
- CSV import with duplicate detection (email hash match + fuzzy name matching)
- Bulk tag operations

### WS3 — Social OAuth Integration
- OAuth flow per platform: Twitter/X, LinkedIn, Facebook
- Store access token encrypted in DB per user
- Profile sync: pull avatar, bio, follower count
- Post stream: last 5 posts via platform API (paginated)
- DM intent: open DM compose UI pre-filled with contact context (note: Twitter/X DMs not accessible via API — open Twitter web intent instead)
- Realistic scope: display-only for now, not automated DM sending

### WS4 — Stripe Billing Hook
- Stripe checkout session for subscription
- Webhook handler: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`
- Subscription status → tenant `plan` field (free/starter/pro)
- Ready for activation — not a working implementation in MVP, but billing hook code complete

### WS5 — CI/CD + Staging Deploy
- GitHub Actions: lint → test → build → deploy to `staging.crm.dev`
- `.env.staging` with test Stripe keys
- Separate staging DB (not production)
- GitHub Actions secrets for DB credentials + Stripe keys

---

## 4. Data Model (MySQL)

```sql
-- Tenants
tenants (
  id PK,
  name,
  slug UNIQUE,
  plan ENUM('free','starter','pro'),
  stripe_customer_id,
  created_at
)

-- Users (belongs to tenant)
users (
  id PK,
  tenant_id FK → tenants.id,
  email UNIQUE,
  password_hash,
  name,
  role ENUM('owner','admin','member'),
  email_confirmed BOOLEAN DEFAULT FALSE,
  created_at
)

-- Contacts (belongs to tenant)
contacts (
  id PK,
  tenant_id FK → tenants.id,
  name,
  email,
  phone,
  company,
  source ENUM('manual','import','oauth'),
  tags JSON,            -- ['vip','cold-lead','referral']
  notes TEXT,
  twitter_handle,
  linkedin_url,
  facebook_url,
  created_at,
  updated_at
)

-- Social profiles (per user, not tenant)
social_profiles (
  id PK,
  user_id FK → users.id,
  provider ENUM('twitter','linkedin','facebook'),
  provider_user_id,
  access_token_encrypted,
  profile_data JSON,   -- {avatar, name, bio, follower_count}
  last_synced_at,
  created_at
)

-- Contact social activity
social_activities (
  id PK,
  contact_id FK → contacts.id,
  provider,
  post_text,
  post_url,
  posted_at,
  fetched_at
)
```

---

## 5. API Design

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Email + password signup → send confirm email |
| POST | `/api/auth/confirm/{token}` | Confirm email → activate account |
| POST | `/api/auth/login` | Login → JWT |
| GET | `/api/contacts` | List contacts (paginated, filterable, searchable) |
| POST | `/api/contacts` | Create contact |
| GET | `/api/contacts/{id}` | Get single contact |
| PUT | `/api/contacts/{id}` | Update contact |
| DELETE | `/api/contacts/{id}` | Delete contact |
| POST | `/api/contacts/import` | CSV upload → deduplicated import |
| POST | `/api/contacts/{id}/tags` | Add/remove tags |
| GET | `/api/social/profiles` | List connected social accounts |
| GET | `/api/social/{provider}/authorize` | Start OAuth flow |
| GET | `/api/social/{provider}/callback` | OAuth callback → store token |
| GET | `/api/social/{provider}/posts` | Get last 5 posts for connected account |
| GET | `/api/social/{provider}/profile` | Get profile data |
| POST | `/api/stripe/webhook` | Stripe webhook handler |
| GET | `/api/me` | Current user info + tenant |
| PUT | `/api/me/password` | Change password |
| GET | `/api/tenant/users` | List tenant users (owner/admin only) |
| POST | `/api/tenant/users/invite` | Invite user to tenant |

---

## 6. Technical Decisions

1. **Vue.js + Laravel** — Laravel's ecosystem handles multi-tenancy, auth, and Stripe elegantly. Vue.js SPA communicates via REST. Vue 3 + Composition API + Pinia for state.

2. **MySQL with tenant_id column** — Simpler than separate DBs per tenant for MVP. Row-level isolation via middleware-scoped queries. Can migrate to separate DBs per tenant at scale.

3. **JWT via Sanctum** — Laravel Sanctum for API auth. Token stored in `HttpOnly` cookie for SPA. Refresh rotation for security.

4. **Social OAuth scope is READ-ONLY display** — No DM sending via API (platform restrictions). Open Twitter web intent for DMs. LinkedIn basic profile + email scope only.

5. **Stripe webhook for billing** — Subscriptions create milestones in Freelancer.com automatically. Stripe webhook updates tenant plan. Billing hook code is complete and testable; subscription activation is a separate step after client approves.

6. **CSV dedup: email hash + name similarity** — Emails are primary dedup key. For same email, update existing. For similar names + same company, flag for manual review.

7. **GitHub Actions: test → build → deploy** — `phpunit` on PRs, staging deploy on merge to `main`. Staging URL configurable via env var.

---

## 7. Out of Scope

- Email sending automation / cold outreach
- Advanced analytics / reporting dashboards
- Mobile app
- White-labeling
- Zapier/Make integrations
- Automated DM sending (platform TOS prohibits this)
- Full Stripe subscription billing (webhook hook only — activation TBD)
- Production deploy (staging only in MVP)

---

## 8. Success Metrics

- User can sign up, confirm email, and see empty contact list in < 2 minutes
- CSV import of 500 contacts completes in < 10 seconds, with < 1% false positive dedup
- Social OAuth connects in < 3 clicks and displays profile + last 5 posts
- API documentation complete in Swagger (Postman collection exportable)
- CI/CD pipeline completes in < 5 minutes from commit to staging deploy
- Test coverage ≥ 70% (PHPUnit + Vue Test Utils)
- No tenant data leakage (isolation verified by integration tests)