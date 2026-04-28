# Bustle — MVP Product Document
Bustle connects you to rides and deliveries across Ibadan instantly. Book a trip, send a package, track it live. One app, every move.

**Version:** 1.0 · **Stage:** Pre-Development · **Market:** Ibadan, Nigeria  
**Entity Type:** Asset-Light Marketplace · **Stack:** React Native (Expo) Monorepo

-----

## Table of Contents

1. [Product Overview](#1-product-overview)
1. [Problem Statement](#2-problem-statement)
1. [Solution](#3-solution)
1. [Target Users](#4-target-users)
1. [Core Features — MVP Scope](#5-core-features--mvp-scope)
1. [Vehicle & Service Types](#6-vehicle--service-types)
1. [Reputation & Trust System](#7-reputation--trust-system)
1. [Tech Stack](#8-tech-stack)
1. [Monorepo Architecture](#9-monorepo-architecture)
1. [Database Schema](#10-database-schema)
1. [Screen Flow](#11-screen-flow)
1. [Driver Matching Algorithm](#12-driver-matching-algorithm)
1. [Payments](#13-payments)
1. [Build Order & Milestones](#14-build-order--milestones)
1. [Risks & Mitigations](#15-risks--mitigations)
1. [Success Metrics](#16-success-metrics)

-----

## 1. Product Overview

**Bustle** is a mobility and delivery super-app built for Nigerian secondary cities, starting with Ibadan. The name captures the spirit of the product — energetic, urban movement.

Under one platform, Bustle connects passengers and senders to a network of independent drivers across four vehicle classes: 2-Wheeler (okada), 4-Seater (car), M-Van, and Bus (shared ride). It serves both people movement and goods movement, with a single driver network powering both.

Bustle is **asset-light** — drivers own their vehicles. Bustle owns the network, the trust layer, and the transaction rails.

-----

## 2. Problem Statement

Ibadan is Nigeria’s third-largest city with a population exceeding 3.5 million and no reliable, tech-enabled mobility or courier solution built specifically for it. The existing experience is broken across three dimensions:

**For riders and senders:**

- No way to know when or where to get a vehicle
- No fare transparency — pricing is arbitrary and negotiated on the spot
- No safety layer — no tracking, no accountability
- Cash-only transactions create friction and disputes

**For drivers:**

- No steady demand pipeline
- No reputation system to reward good service
- Earnings are unpredictable and cash-dependent

**For businesses (small vendors, pharmacies, food sellers):**

- Same-day delivery is unreliable
- Jumia and Sendbox have poor last-mile coverage in Ibadan
- No affordable on-demand option for intra-city goods movement

-----

## 3. Solution

Bustle solves these problems through:

- **Instant matching** — users request a ride or delivery, the nearest suitable driver is matched within seconds
- **Upfront pricing** — fare shown before booking, no surprises
- **Live tracking** — real-time driver location visible to user from acceptance to arrival
- **Two-sided reputation** — drivers and passengers both carry ratings that travel across every trip
- **Digital payments** — Paystack-powered in-app wallet and card payments, eliminating cash friction
- **Weather-aware delays** — contextual notification layer informing users of conditions affecting ETAs

-----

## 4. Target Users

### Primary Users — Passengers / Senders

- University students (UI, Polytechnic) — frequent, repeat trips, tech-comfortable
- Working-class residents — daily commuters needing reliable rides
- Small business owners — Instagram vendors, pharmacies, food sellers needing courier
- New residents / visitors — unfamiliar with routes and fare norms

### Secondary Users — Drivers

- Okada riders looking for consistent digital demand
- Private car owners seeking income on their schedule
- Van operators currently doing informal haulage
- Bus operators wanting a formal demand layer

-----

## 5. Core Features — MVP Scope

### For Users (Passenger / Sender App)

|Feature            |Description                                                     |
|-------------------|----------------------------------------------------------------|
|Onboarding & Auth  |Phone number signup, OTA verification, profile setup            |
|Home Screen        |Current location, search destination, recent trips, promo banner|
|Booking Flow       |Select vehicle type → see fare → confirm → match driver         |
|Live Tracking      |Real-time driver location on map from acceptance to dropoff     |
|In-App Payment     |Wallet top-up, card payment, trip payment                       |
|Trip History       |Past rides and deliveries with receipts                         |
|Rating & Review    |Post-trip structured rating for driver                          |
|Driver Profile View|Photo, rating, badges, service-specific scores, recent reviews  |
|Choose My Driver   |Browse nearby drivers, sort by rating / distance / experience   |
|Notifications      |Push alerts for driver match, arrival, trip complete, promos    |
|Weather Alert      |Contextual delay banner on home screen                          |

### For Drivers (Driver App)

|Feature            |Description                                                      |
|-------------------|-----------------------------------------------------------------|
|Onboarding         |Vehicle registration, document upload, KYC                       |
|Go Online / Offline|Toggle availability                                              |
|Trip Requests      |Accept / decline incoming requests with passenger info and rating|
|Navigation         |In-app turn-by-turn via Google Maps SDK                          |
|Earnings Dashboard |Daily, weekly, monthly summary                                   |
|Ratings View       |See own ratings, reviews, badge progress                         |
|Payout             |Withdraw earnings to bank account via Paystack Transfer          |

### Admin Dashboard (Web)

|Feature            |Description                                 |
|-------------------|--------------------------------------------|
|User Management    |View, suspend, verify passengers and drivers|
|Trip Monitoring    |Live map of all active trips                |
|Driver Verification|Approve documents, toggle verified badge    |
|Dispute Resolution |Flag trips, issue refunds                   |
|Analytics          |Revenue, trips, active users, top routes    |
|Promo Management   |Create discount codes and banner campaigns  |

-----

## 6. Vehicle & Service Types

|Vehicle          |Use Case                                              |Launch Phase|
|-----------------|------------------------------------------------------|------------|
|2-Wheeler (Okada)|Small deliveries, urgent courier, short personal trips|**Phase 1** |
|4-Seater (Car)   |Personal rides, ride-hailing                          |**Phase 2** |
|M-Van            |Bulk delivery, business logistics, event haulage      |**Phase 3** |
|Bus (Shared Ride)|Affordable shared commute on fixed/popular routes     |**Phase 4** |

Each vehicle type has its own pricing model, service-specific driver rating, and matching logic.

-----

## 7. Reputation & Trust System

### Philosophy

The reputation system is the primary trust mechanism replacing physical familiarity. In Ibadan where informal transport is the norm, a credible rating system is what makes Bustle feel safe.

### Driver Profile Components

```
Driver Profile
├── Identity: Name, photo, vehicle type, plate number
├── Verified badge (documents confirmed by admin)
├── Member since date
├── Overall rating: weighted average across all trips
├── Service ratings (separate):
│   ├── Ride Rating (for 4-seater trips)
│   └── Delivery Rating (for courier trips)
├── Trip stats: total completed, cancellation rate, acceptance rate
├── Recent reviews: last 5 visible to users
└── Earned badges
```

### Earned Badges

|Badge            |Criteria                                   |
|-----------------|-------------------------------------------|
|🏅 Top Courier    |4.7+ delivery rating over 50+ deliveries   |
|⚡ Fast Responder |Accepts requests within 60s consistently   |
|💎 Platinum Rider |4.8+ ride rating over 100+ rides           |
|📦 Fragile Handler|Zero damage complaints over 30+ deliveries |
|🔁 Reliable       |Less than 3% cancellation rate over 60 days|

### Passenger Profile (Visible to Drivers)

Drivers see a passenger’s rating, trip count, and cancellation history before accepting. A driver with 4.9 stars can decline a 2.8-rated passenger with no penalty. This protects high-performing drivers.

### Rating Collection — Structured Questions

Rather than a free-form 1–5 stars, ratings are built from specific yes/no questions that produce a score automatically. This prevents rating inflation.

**For rides:**

- Did the driver arrive on time? ✓/✗
- Was the vehicle clean and comfortable? ✓/✗
- Did you feel safe? ✓/✗
- Would you ride with this driver again? ✓/✗

**For deliveries:**

- Did the driver arrive promptly? ✓/✗
- Was the package handled carefully? ✓/✗
- Did the driver communicate well? ✓/✗
- Was the delivery completed successfully? ✓/✗

Stars = (Yes count / Total questions) × 5 — displayed as aggregate.

### Driver Matching Score

```
Match Score = (Distance × 0.40) + (Rating × 0.30) + (Service Experience × 0.20) + (Acceptance Rate × 0.10)
```

The top match is shown as the recommended driver. Users can tap **“See other drivers”** to browse and manually select. List is sortable by: Closest, Highest Rated, Most Experienced.

-----

## 8. Tech Stack

### Mobile (Passenger + Driver Apps)

|Layer             |Choice                             |Reason                                          |
|------------------|-----------------------------------|------------------------------------------------|
|Framework         |React Native (Expo SDK 51)         |Cross-platform iOS + Android, OTA updates       |
|Navigation        |Expo Router (file-based)           |Clean, typed, works with deep links             |
|Styling           |NativeWind v4                      |Tailwind syntax in RN — consistent design system|
|State Management  |Zustand                            |Lightweight, no boilerplate                     |
|Server State      |TanStack Query (React Query)       |Caching, background refresh, optimistic updates |
|Maps              |react-native-maps + Google Maps SDK|Ibadan routing, driver tracking overlay         |
|Location          |expo-location                      |Foreground + background GPS with task manager   |
|Push Notifications|Expo Notifications + FCM           |Cross-platform push                             |
|Real-time         |Supabase Realtime (websockets)     |Live driver location, trip status updates       |
|Payments          |Paystack React Native SDK          |Card payments, wallet, transfers                |
|Storage           |expo-secure-store                  |Auth tokens                                     |
|Analytics         |PostHog (self-hosted or cloud)     |Event tracking, funnels                         |

### Backend

|Layer          |Choice                    |Reason                                              |
|---------------|--------------------------|----------------------------------------------------|
|Platform       |Supabase                  |Auth, Postgres DB, Realtime, Storage, Edge Functions|
|Database       |PostgreSQL (via Supabase) |Relational, PostGIS for geo queries                 |
|Auth           |Supabase Auth (phone/OTP) |Built-in Nigerian phone auth flow                   |
|Edge Functions |Deno (Supabase Edge)      |Fare calculation, matching logic, webhooks          |
|File Storage   |Supabase Storage          |Driver documents, profile photos                    |
|Background Jobs|Supabase pg_cron          |Rating recalculation, payout triggers               |
|Geo / Routing  |Google Maps Directions API|Route calculation, ETA estimation                   |

### Admin Dashboard

|Layer      |Choice                                      |
|-----------|--------------------------------------------|
|Framework  |Next.js 14 (App Router)                     |
|UI         |shadcn/ui + Tailwind CSS                    |
|Data Tables|TanStack Table                              |
|Maps       |Google Maps JS API                          |
|Auth       |Supabase Auth (email + password, admin role)|
|Hosting    |Vercel                                      |

### DevOps & Tooling

|Tool          |Purpose                                          |
|--------------|-------------------------------------------------|
|Turborepo     |Monorepo orchestration, caching                  |
|EAS Build     |Expo Application Services — builds + OTA         |
|EAS Submit    |Automated app store submission                   |
|GitHub Actions|CI/CD pipelines                                  |
|Biome         |Linting + formatting (replaces ESLint + Prettier)|
|TypeScript    |Strict mode across entire monorepo               |

-----

## 9. Monorepo Architecture

```
bustle/
├── apps/
│   ├── passenger/               # Expo app — rider/sender
│   │   ├── app/                 # Expo Router pages
│   │   │   ├── (auth)/
│   │   │   │   ├── login.tsx
│   │   │   │   └── verify.tsx
│   │   │   ├── (tabs)/
│   │   │   │   ├── index.tsx    # Home
│   │   │   │   ├── activity.tsx
│   │   │   │   ├── notifications.tsx
│   │   │   │   └── profile.tsx
│   │   │   ├── booking/
│   │   │   │   ├── [vehicleType].tsx
│   │   │   │   ├── confirm.tsx
│   │   │   │   └── tracking.tsx
│   │   │   └── driver/
│   │   │       └── [id].tsx     # Driver profile
│   │   ├── components/
│   │   └── hooks/
│   │
│   ├── driver/                  # Expo app — driver
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   ├── (tabs)/
│   │   │   │   ├── index.tsx    # Requests / online toggle
│   │   │   │   ├── earnings.tsx
│   │   │   │   └── profile.tsx
│   │   │   └── trip/
│   │   │       └── [id].tsx     # Active trip view
│   │   └── components/
│   │
│   └── admin/                   # Next.js dashboard
│       ├── app/
│       │   ├── dashboard/
│       │   ├── users/
│       │   ├── trips/
│       │   ├── drivers/
│       │   └── analytics/
│       └── components/
│
├── packages/
│   ├── ui/                      # Shared component library
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Avatar.tsx
│   │   ├── RatingStars.tsx
│   │   ├── Badge.tsx
│   │   └── index.ts
│   │
│   ├── config/                  # Shared configuration
│   │   ├── tailwind.config.ts
│   │   ├── tsconfig.base.json
│   │   └── biome.json
│   │
│   ├── types/                   # Shared TypeScript types
│   │   ├── trip.ts
│   │   ├── driver.ts
│   │   ├── user.ts
│   │   ├── vehicle.ts
│   │   └── index.ts
│   │
│   ├── api/                     # Supabase client + typed queries
│   │   ├── supabase.ts
│   │   ├── trips.ts
│   │   ├── drivers.ts
│   │   ├── ratings.ts
│   │   └── payments.ts
│   │
│   └── utils/                   # Shared utility functions
│       ├── fare.ts              # Fare calculation logic
│       ├── matching.ts          # Driver match scoring
│       ├── geo.ts               # Distance, bearing helpers
│       └── format.ts            # Currency, date formatters
│
├── supabase/
│   ├── migrations/              # SQL migration files
│   ├── functions/               # Edge functions (Deno)
│   │   ├── match-driver/
│   │   ├── calculate-fare/
│   │   ├── paystack-webhook/
│   │   └── send-notification/
│   └── seed.sql
│
├── turbo.json
├── package.json                 # Root workspace
└── .github/
    └── workflows/
        ├── ci.yml
        ├── eas-build.yml
        └── deploy-admin.yml
```

### Key Monorepo Principles

- All apps import from `@bustle/ui`, `@bustle/types`, `@bustle/api`, `@bustle/utils`
- No duplicated logic — fare calculation lives once in `packages/utils/fare.ts`
- Turborepo caches builds — only rebuilds what changed
- Shared TypeScript config via `packages/config/tsconfig.base.json`
- Each app has its own `tsconfig.json` extending base

-----

## 10. Database Schema

### Core Tables

```sql
-- Users (passengers)
users (
  id            uuid PRIMARY KEY,
  phone         text UNIQUE NOT NULL,
  full_name     text,
  avatar_url    text,
  rating        numeric(3,2) DEFAULT 5.00,
  total_trips   integer DEFAULT 0,
  cancel_count  integer DEFAULT 0,
  created_at    timestamptz DEFAULT now()
)

-- Drivers
drivers (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  full_name       text NOT NULL,
  avatar_url      text,
  vehicle_type    text CHECK (vehicle_type IN ('2_wheeler','4_seater','m_van','bus')),
  plate_number    text UNIQUE,
  is_verified     boolean DEFAULT false,
  is_online       boolean DEFAULT false,
  rating_overall  numeric(3,2) DEFAULT 5.00,
  rating_rides    numeric(3,2),
  rating_delivery numeric(3,2),
  total_trips     integer DEFAULT 0,
  cancel_count    integer DEFAULT 0,
  acceptance_rate numeric(5,2),
  current_lat     numeric(10,7),
  current_lng     numeric(10,7),
  last_seen_at    timestamptz,
  created_at      timestamptz DEFAULT now()
)

-- Trips
trips (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  driver_id       uuid REFERENCES drivers,
  vehicle_type    text NOT NULL,
  service_type    text CHECK (service_type IN ('ride','delivery')),
  status          text CHECK (status IN ('pending','matched','in_progress','completed','cancelled')),
  origin_lat      numeric(10,7),
  origin_lng      numeric(10,7),
  origin_address  text,
  dest_lat        numeric(10,7),
  dest_lng        numeric(10,7),
  dest_address    text,
  fare_estimate   numeric(10,2),
  fare_final      numeric(10,2),
  distance_km     numeric(6,2),
  payment_method  text,
  payment_status  text,
  started_at      timestamptz,
  completed_at    timestamptz,
  created_at      timestamptz DEFAULT now()
)

-- Ratings
ratings (
  id              uuid PRIMARY KEY,
  trip_id         uuid REFERENCES trips UNIQUE,
  rated_by        text CHECK (rated_by IN ('user','driver')),
  target_id       uuid,           -- driver_id or user_id
  score           numeric(3,2),
  answers         jsonb,          -- structured yes/no answers
  comment         text,
  service_type    text,
  created_at      timestamptz DEFAULT now()
)

-- Driver Badges
driver_badges (
  id          uuid PRIMARY KEY,
  driver_id   uuid REFERENCES drivers,
  badge_code  text NOT NULL,
  earned_at   timestamptz DEFAULT now(),
  UNIQUE(driver_id, badge_code)
)

-- Wallets
wallets (
  id          uuid PRIMARY KEY,
  owner_id    uuid NOT NULL,
  owner_type  text CHECK (owner_type IN ('user','driver')),
  balance     numeric(12,2) DEFAULT 0.00,
  updated_at  timestamptz DEFAULT now()
)

-- Transactions
transactions (
  id              uuid PRIMARY KEY,
  wallet_id       uuid REFERENCES wallets,
  trip_id         uuid REFERENCES trips,
  type            text CHECK (type IN ('topup','payment','payout','refund')),
  amount          numeric(12,2),
  reference       text UNIQUE,
  paystack_ref    text,
  status          text DEFAULT 'pending',
  created_at      timestamptz DEFAULT now()
)
```

-----

## 11. Screen Flow

### Passenger App

```
Splash
  └── Onboarding (first launch)
        └── Phone Entry → OTP Verify → Profile Setup
              └── Home
                    ├── Search Destination
                    │     └── Select Vehicle Type
                    │           └── Fare Preview + Driver Options
                    │                 ├── Accept Recommendation → Confirm Booking
                    │                 └── Choose My Driver → Browse List → Confirm
                    │                       └── Matching Screen (finding driver)
                    │                             └── Driver Accepted
                    │                                   └── Live Tracking
                    │                                         └── Trip Complete → Rate Driver
                    ├── Activity Tab (trip history)
                    ├── Notifications Tab
                    └── Profile Tab
                          ├── Wallet + Top-up
                          └── Settings
```

### Driver App

```
Splash → Onboarding
  └── Phone → OTP → Profile + Vehicle → Document Upload
        └── Pending Verification
              └── Verified → Home (Dashboard)
                    ├── Go Online Toggle
                    │     └── Incoming Request Card (passenger info + rating)
                    │           ├── Accept → Navigation View → Trip Complete → Rate Passenger
                    │           └── Decline
                    ├── Earnings Tab
                    │     ├── Today / Week / Month summary
                    │     └── Withdraw to Bank
                    └── Profile Tab
                          ├── My Ratings + Reviews
                          └── My Badges
```

-----

## 12. Driver Matching Algorithm

When a user confirms a booking, the matching engine runs as a Supabase Edge Function:

```typescript
// packages/utils/matching.ts

interface Driver {
  id: string;
  lat: number;
  lng: number;
  rating_overall: number;
  rating_rides?: number;
  rating_delivery?: number;
  total_trips: number;
  acceptance_rate: number;
  vehicle_type: string;
}

interface MatchInput {
  service_type: 'ride' | 'delivery';
  vehicle_type: string;
  origin: { lat: number; lng: number };
}

function scoreDriver(driver: Driver, input: MatchInput): number {
  const distance = getDistanceKm(input.origin, { lat: driver.lat, lng: driver.lng });
  const maxDistance = 5; // km
  const distanceScore = Math.max(0, 1 - distance / maxDistance);

  const ratingScore = (driver.rating_overall ?? 3) / 5;

  const serviceRating = input.service_type === 'delivery'
    ? driver.rating_delivery ?? driver.rating_overall
    : driver.rating_rides ?? driver.rating_overall;
  const experienceScore = Math.min(driver.total_trips / 100, 1) * (serviceRating / 5);

  const acceptanceScore = (driver.acceptance_rate ?? 80) / 100;

  return (
    distanceScore   * 0.40 +
    ratingScore     * 0.30 +
    experienceScore * 0.20 +
    acceptanceScore * 0.10
  );
}

export function rankDrivers(drivers: Driver[], input: MatchInput): Driver[] {
  return drivers
    .filter(d => d.vehicle_type === input.vehicle_type)
    .map(d => ({ ...d, score: scoreDriver(d, input) }))
    .sort((a, b) => b.score - a.score);
}
```

The top-ranked driver gets a push notification request. If no response in 15 seconds, request goes to the next driver. After 3 declines, the user is notified and re-queued.

-----

## 13. Payments

### Architecture

Bustle uses **Paystack** as the primary payment processor.

```
User pays ₦X for a trip
  → Paystack charges card / debit wallet
  → Bustle holds full amount
  → Trip completes
  → Driver's earnings credited to Bustle-held driver wallet
  → Driver requests payout
  → Paystack Transfer API sends to driver's bank account
```

### Fare Calculation

```typescript
// packages/utils/fare.ts

interface FareInput {
  vehicle_type: 'ride' | 'delivery' | 'm_van' | 'bus';
  distance_km: number;
  time_of_day: 'peak' | 'offpeak';
}

const BASE_FARES = {
  '2_wheeler': { base: 300, per_km: 80 },
  '4_seater':  { base: 600, per_km: 150 },
  'm_van':     { base: 1200, per_km: 250 },
  'bus':       { base: 200, per_km: 40 },
};

const PEAK_MULTIPLIER = 1.3; // 7–9am, 4–7pm

export function calculateFare(input: FareInput): number {
  const { base, per_km } = BASE_FARES[input.vehicle_type];
  const raw = base + per_km * input.distance_km;
  const multiplier = input.time_of_day === 'peak' ? PEAK_MULTIPLIER : 1;
  return Math.round(raw * multiplier / 50) * 50; // round to nearest ₦50
}
```

### Revenue Model

|Stream                             |Rate                   |
|-----------------------------------|-----------------------|
|Platform commission per trip       |15% of fare            |
|M-Van business bookings            |18% commission         |
|Bus shared rides                   |12% commission         |
|Driver wallet payout fee           |₦50 flat per withdrawal|
|Promo / banner advertising (future)|TBD                    |

-----

## 14. Build Order & Milestones

### Phase 1 — Foundation (Weeks 1–6)

**Goal:** Working booking + matching + payment for 2-Wheeler courier only.

- [ ] Monorepo setup (Turborepo, Expo, Next.js admin)
- [ ] Supabase project init — auth, DB schema, storage
- [ ] Passenger app: auth flow, home screen, booking flow
- [ ] Driver app: auth flow, online toggle, request accept/decline
- [ ] Google Maps integration — origin/destination picker, live tracking
- [ ] Supabase Realtime — driver location sync
- [ ] Fare calculation edge function
- [ ] Driver matching edge function
- [ ] Paystack integration — card payment + wallet
- [ ] Post-trip rating (structured questions)
- [ ] Admin dashboard: trip monitor, driver verify

**Milestone:** First real delivery completed end-to-end in Ibadan.

-----

### Phase 2 — Rides (Weeks 7–10)

**Goal:** Add 4-Seater ride-hailing on top of existing infrastructure.

- [ ] Vehicle type selector UX (2-Wheeler + 4-Seater)
- [ ] Separate fare model for rides
- [ ] Driver profile — separate ride vs delivery ratings
- [ ] Badge engine (cron job checks criteria nightly)
- [ ] “Choose My Driver” flow
- [ ] Driver earnings dashboard
- [ ] Payout via Paystack Transfer

**Milestone:** Bustle publicly available in Ibadan for rides + courier.

-----

### Phase 3 — M-Van + Business (Weeks 11–14)

**Goal:** Unlock B2B logistics for Ibadan merchants and vendors.

- [ ] M-Van vehicle class onboarding
- [ ] Business account type (sender profile)
- [ ] Bulk booking UI
- [ ] Scheduled delivery (book for later)
- [ ] Business analytics in admin

**Milestone:** 10 active business accounts using Bustle for regular delivery.

-----

### Phase 4 — Bus / Shared Ride (Weeks 15–20)

**Goal:** Affordable shared commute on popular Ibadan routes.

- [ ] Route definition engine (fixed + dynamic routes)
- [ ] Shared ride seat booking
- [ ] Multi-passenger trip logic
- [ ] Route intelligence from historical trip data
- [ ] Bus driver onboarding flow

**Milestone:** 3 active bus routes live on Bustle.

-----

## 15. Risks & Mitigations

|Risk                                                 |Likelihood|Impact|Mitigation                                                     |
|-----------------------------------------------------|----------|------|---------------------------------------------------------------|
|Background GPS killed by Android battery optimization|High      |High  |Use Expo TaskManager + foreground service notification         |
|Network dead zones on Ibadan routes                  |Medium    |High  |Offline location buffering — sync on reconnect                 |
|Driver supply shortage at launch                     |High      |High  |Pre-register 30+ drivers before going live                     |
|Rating inflation — everyone gets 5 stars             |High      |Medium|Structured yes/no questions remove subjective bias             |
|Paystack payout delays                               |Low       |Medium|Communicate 24hr payout SLA to drivers clearly                 |
|Google Maps cost at scale                            |Medium    |Medium|Cache routes, use distance matrix sparingly, set billing alerts|
|Driver document fraud                                |Medium    |High  |Manual admin review + periodic re-verification                 |

-----

## 16. Success Metrics

### Phase 1 KPIs (End of Week 6)

- 30+ registered drivers (2-Wheeler)
- 100+ completed deliveries
- Average match time < 90 seconds
- App rating ≥ 4.2 on Play Store
- Driver cancellation rate < 10%

### Phase 2 KPIs (End of Week 10)

- 500+ registered users
- 200+ trips/week
- Driver average earnings ≥ ₦15,000/day active
- Average trip rating ≥ 4.3

### North Star Metric

**Weekly Active Trips** — the total number of completed trips (rides + deliveries) per week. This single number captures supply health, demand growth, and platform reliability simultaneously.

-----

*Document maintained by Bustle founding team. Last updated April 2026.*
