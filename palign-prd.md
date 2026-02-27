# Palign — Product Requirements Document

**Version:** 1.0  
**Status:** Draft  
**Last Updated:** February 2026  
**Author:** Palign Founding Team  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Target User](#3-target-user)
4. [Product Vision & Principles](#4-product-vision--principles)
5. [What Palign Is Not](#5-what-palign-is-not)
6. [Core Features](#6-core-features)
7. [User Flows](#7-user-flows)
8. [Groups](#8-groups)
9. [The Offer-a-Spot Feature](#9-the-offer-a-spot-feature)
10. [Privacy Architecture](#10-privacy-architecture)
11. [Notifications](#11-notifications)
12. [MVP Scope](#12-mvp-scope)
13. [Technical Architecture](#13-technical-architecture)
14. [Database Schema](#14-database-schema)
15. [Design System](#15-design-system)
16. [Success Metrics](#16-success-metrics)
17. [Open Questions](#17-open-questions)
18. [Roadmap](#18-roadmap)

---

## 1. Executive Summary

Palign is an ambient availability and social coordination app for people who already know each other. It removes the friction of planning by quietly matching people when they're both free at the same time, in the same area — then helping them commit to a real plan without any messaging, scheduling, or social performance required.

The fundamental insight: most friendship decay isn't about not caring. It's about coordination cost consistently exceeding available energy. Palign eliminates that cost almost entirely.

**The product in one sentence:** When two people who already like each other both happen to be free, Palign surfaces that moment and helps them both say yes to a plan.

---

## 2. Problem Statement

### The Research

- 30% of US adults report feeling lonely on a weekly basis
- Geographic distance — even within the same city — is the number one reason friendships fade post-college and post-move
- The mutual availability problem: two people who genuinely want to hang out are often both free at the same time without either knowing it

### The Specific Failure Mode

The current coordination stack for adult friendships looks like this:

1. Person A thinks about Person B, decides they should hang out
2. Person A has to find the energy to reach out into a void, unsure if Person B is free
3. Person A proposes a time, a place, an activity
4. Person A waits
5. Plans fall through or never get made

This is not a motivation problem. Both people want to see each other. It's a coordination-cost problem. The asking and waiting and proposing is hard enough that most people don't do it consistently. Palign replaces the asking with ambient awareness — both people signal openness, the app surfaces the overlap, and the path to a confirmed plan becomes nearly frictionless.

### Why Existing Solutions Fail

| Tool | Why It Fails |
|------|--------------|
| Instagram DMs | Social performance pressure. Sending "we should hang" and then nothing. |
| Group chats | High noise, diffuse responsibility, no coordination mechanism |
| Calendar apps | Built for meetings, not spontaneous friendship |
| Meetup / discovery apps | Strangers, not the people you already care about |
| Snapchat / BeReal | Real-time presence sharing without coordination layer |

Palign is not any of these. It is specifically a coordination tool for existing relationships.

---

## 3. Target User

### Primary Persona: The Drifted Friend

**Demographics:** Urban adult, 25–40. Lives in a major city (New York, SF, LA, Chicago, London at launch).

**Profile:**
- Has 5–20 people they genuinely want to see more of
- Life got in the way — new job, moved neighborhoods, different life phases, pandemic-era disconnection
- Doesn't describe themselves as lonely, but consistently feels like they're underinvesting in friendships they care about
- Would be slightly embarrassed to describe themselves as using a "friendship app"
- Would use Palign because it feels like a calendar utility, not a social network

**Their relationship to planning:**
- Responds enthusiastically when someone else makes a plan
- Rarely initiates because of the coordination overhead
- Has said "we should hang soon!" and meant it, but it went nowhere
- Would meet up with 3–4 more people per month if the coordination cost were near zero

### Secondary Persona: The Tight-Circle Organizer

- Already somewhat socially active but manages a small group (college friends, work friends, neighborhood crew)
- Finds that group coordination degrades into chat threads where nobody commits
- Wants a tool that gets to a confirmed plan without the back-and-forth
- Values the group RSVP mechanic specifically — just a yes/maybe/no, no discussion required

### Anti-Persona (not building for)

- People looking for new friends or romantic connections
- Power networkers or people who want broad social graphs
- Anyone who needs a messaging layer to feel comfortable making plans

---

## 4. Product Vision & Principles

### Vision

Palign is the ambient social layer for real-life friendships. A slow, private, low-pressure tool that makes the people you care about feel a little closer — not by generating more content or notifications, but by removing the one thing that consistently gets in the way: the ask.

### Principles

**1. Coordination over conversation.**
Every screen, every interaction, every copy line should push toward a confirmed plan. If it doesn't, it probably shouldn't be in the product.

**2. Privacy as a feature, not fine print.**
Mutual consent at every layer. No one sees your availability without your knowledge. No one knows you said no. Surfacing the privacy architecture in the UI is intentional — it's a trust signal, not a legal disclaimer.

**3. Slow social.**
No gamification. No streaks. No engagement metrics. No re-engagement push notifications. Palign should feel like a useful tool that respects your time, not an app trying to maximize your session length.

**4. Ambient, not intrusive.**
The ideal Palign interaction: you went about your day, you got one notification, you tapped it, and now you have plans for Thursday. The app should feel like it's doing work quietly in the background — not demanding your attention.

**5. Real relationships only.**
The pal network is closed. No strangers. No algorithms suggesting who you might know. Only people you've explicitly invited and who've accepted.

---

## 5. What Palign Is Not

These are load-bearing constraints. Violating them changes the product's core hypothesis.

**Not a messaging app.** No chat, no DMs, no comments, no reactions. The hypothesis is that if Palign becomes a place where talking happens, it stops being a place where coordination happens. The RSVP IS the communication.

**Not a discovery app.** You cannot find new people on Palign. You can only connect with people already in your life. This is a feature, not a limitation.

**Not a scheduling tool.** Palign handles ambiguous windows of availability ("I'm generally free Thursday evening"), not precise calendar blocks ("let's find a 30-minute slot"). It does not replace calendars.

**Not a social feed.** No public posts, no likes, no follower counts, no engagement metrics. The activity log is personal and private.

**Not a tracking app.** Palign never stores or transmits precise location. Neighborhood-level proximity only. Always user-declared, never device-derived unless explicitly opted into.

---

## 6. Core Features

### 6.1 The Pal Network

Users invite people they already know via phone number or shareable link. Every connection is mutual — both parties must accept. There are no one-sided follows.

- Soft cap of ~50 pals, enforced by UX nudge rather than hard limit
- No public profiles, no searchability, no suggested connections
- Pals can see each other's first name and avatar emoji only (no photos in V1)

### 6.2 Availability Toggle

A simple binary state: "Open to a hangout" / "Not available."

- When ON: the user's pals can see they are currently available (not where they are — just that they're open)
- Fuzzy location only — neighborhood level, never precise coordinates
- Auto-expires after 4 hours (configurable in settings, up to 8 hours max)
- Toggle state is not remembered between sessions — always starts OFF

### 6.3 Availability Slots

Up to 3 future time windows a user can declare: a date + time-of-day + optional neighborhood.

- Time-of-day options: Morning / Afternoon / Evening
- Calendar strip for quick date selection (14-day window) plus manual date input for further dates
- Slots expire automatically at end of the declared date — no cleanup required
- **Editable:** tapping a filled slot reopens it pre-loaded for updating
- Slots are the "intentional layer" — for when you know a week out that you'll be free

### 6.4 Matching

Two trigger modes:

**Serendipitous (toggle-based):** Both pals have their toggle ON simultaneously, in the same neighborhood. Real-time detection.

**Intentional (slot-based):** Two pals have overlapping slot dates and times. Background check on slot creation and daily scan.

Matching is always **mutual and private.** Neither party knows a match exists until both opt in to reveal. "Not now" is completely silent — the other person never knows you were there.

### 6.5 The Match Flow (1:1)

Once a match is detected, the flow to a confirmed plan:

1. Notification: "Someone you know is free right now" — no name, no identity
2. User opens app → notification banner: "People you've matched with are nearby"
3. User taps "See who →" → mutual consent check before name reveal
4. Both opted in → match screen shows: who it is, shared interests, overlap details
5. Vibe check: 3 quick preference questions (energy level, indoor/outdoor, duration)
6. Venue screen: 3 app-generated suggestions + option to offer your own spot
7. User selects or offers a venue → suggestion sent to the other person
8. Both parties receive RSVP card: Yes / Maybe / Can't make it
9. Both say yes → confirmed plan → logged in activity feed

### 6.6 RSVP Cards

The confirmation mechanism. Appears in the activity log after a plan is proposed.

- Shows: venue name, venue type, who it's with, date and time
- If user offered the spot: displays "👤 Your pick" badge + their note
- RSVP options: ✅ I'm in / 🤔 Maybe / ❌ Can't make it
- Shows when the other person has already responded
- Confirmed plans (both say yes) get a success state and stay in the log
- Declined plans dissolve quietly — no notification to the proposer

### 6.7 Activity Log

Personal record of social history. Private to the user.

- Entry types: confirmed hangouts (✅), matched slots (📅), pal joins (👥), group confirmations
- Completed hangouts can have a photo + caption added after the fact
- Photo is for personal memory — not shared publicly
- Entries are reverse chronological
- Groups have their own shared activity log (visible to all group members)

---

## 7. User Flows

### Onboarding
```
Phone number
  → SMS OTP verification
  → Name + home city
  → Interests (multi-select: coffee shops, parks, bars, music, books, food, wellness, art, film…)
  → Favorite places (free text, up to 5 — "the coffee shop I go to on Saturdays")
  → Invite pals (contacts access → suggestions, or shareable link)
  → Dashboard
```

### Adding a Slot
```
Tap "+ Add slot"
  → Calendar strip (14-day) or manual date input
  → Time of day: Morning / Afternoon / Evening
  → Optional neighborhood
  → Preview: "Thu, Mar 6 · Evening · Brooklyn"
  → Save → slot appears in dashboard, matching begins in background
```

### Editing a Slot
```
Tap filled slot pill
  → Modal opens pre-loaded with existing values
  → Update date / time / neighborhood
  → "Update slot →" → updates in place, re-triggers match check
```

### 1:1 Match (full flow)
```
Toggle ON or slot overlap detected
  → Push notification: "Someone you know is free right now"
  → App: notification banner (no name)
  → "See who →" → mutual consent gate
  → Both revealed → match screen
  → Vibe check (3 questions)
  → Venue screen: app picks + "Offer your own spot" tab
  → Select or offer venue
  → Suggestion sent
  → RSVP card appears in both feeds
  → Both say yes → confirmed → activity log entry
```

### "Not now" Path
```
Notification received
  → "Not now" → silent dismiss
  → Match expires
  → Other person receives no notification of any kind
```

---

## 8. Groups

Groups are small, intentional circles for coordinating with a specific sub-set of pals.

### Setup
- Created by any user, named and given an emoji + color theme
- Max 10 members, invite-only — no open or public groups
- Members must be existing pals (must be in your pal network first)
- No group chat. Ever. The RSVP is the communication.

### Group Availability
- Members can share slots within the group (distinct from personal slots)
- Group slots are private to the group — never visible outside it
- Members can only edit or remove their own slots
- Other members' slots are read-only

### Overlap Detection
- When ≥2 group members have overlapping slots → overlap banner appears
- Any member can initiate a plan from the overlap
- Plan options: app-suggested venues, or offer your own spot

### Group RSVP
- Plan proposed → all group members receive a group RSVP notification
- RSVP modal shows: venue details, live list of all member responses with status
- Response options: ✅ In / 🤔 Maybe / ❌ Can't make it
- Progress bar shows real-time "X / Y in" count
- Confirming creates an activity entry in the group log

### Group Activity Log
- Shared log visible to all members
- Same entry types as personal log
- Confirmed group hangouts support photo + caption

---

## 9. The Offer-a-Spot Feature

### Why It Exists

App-generated venue suggestions are useful but miss a specific social dynamic: sometimes the energy behind a plan is *"I know this great new place, want to check it out?"* That personal endorsement is often what converts a tentative maybe into a yes. The offer-a-spot feature captures that energy.

### Form Fields

| Field | Required | Notes |
|-------|----------|-------|
| Place name | Yes | Free text — "Devoción," "The High Line," "my rooftop" |
| Type | Yes | Chip select: coffee shop / bar / restaurant / park + outdoors / museum / other |
| Neighborhood | No | Free text — "Williamsburg," "West Village" |
| Why it's great | No | 1–2 sentences max — the personal endorsement |

### Design Rules
- No Yelp ratings, no aggregate scores, no hours data in V1. The personal note is the signal.
- "👤 Your pick" badge distinguishes user-offered spots from app suggestions
- In the RSVP card, if the spot was user-offered, the note is shown with the venue details
- In the 1:1 flow: offered spot appears at the top of the venue screen, app suggestions below
- In the group flow: "Offer your own spot" button expands inline below the overlap callout

---

## 10. Privacy Architecture

Privacy is a product feature in Palign, not a compliance box. It should be surfaced in the UI deliberately.

### Core Rules (non-negotiable)

**Toggle visibility:** A user's availability state is only visible to confirmed pals. Never to non-pals, never publicly.

**Match anonymity until mutual consent:** A match record is created internally when overlap is detected. Neither party sees the other's identity until both have explicitly opted in.

**Silent decline:** If a user sees a match notification and taps "not now," the other party receives no notification of any kind. The match expires silently.

**No precise location:** The `neighborhood` field is always a user-declared string ("Brooklyn", "West Village") — never a lat/lng. Proximity logic operates at neighborhood polygon level only. Coordinates are never stored.

**Group slot scoping:** Slots created within a group context are invisible outside that group. They do not appear in personal feeds, match logic, or any cross-group query.

**Notification copy is always anonymous first:** "Someone you know is free" — not "James K. is nearby." Identity is only revealed after mutual consent.

### User Controls
- Toggle can be turned off at any time; takes effect immediately
- Slots can be deleted at any time
- Pals can be removed at any time (both parties lose visibility immediately)
- Groups can be left at any time
- Account deletion: all data purged within 24 hours

---

## 11. Notifications

### What Gets Sent

| Trigger | Copy | Notes |
|---------|------|-------|
| Toggle match nearby | "Someone you know is free right now." | No name. Anonymous. |
| Slot overlap detected | "You have a plan shaping up for [date]." | Shows date, no names. |
| RSVP received | "[Name] responded to [venue]." | After mutual reveal. |
| Group overlap | "[Group name] — 3 members are free [date]." | Sent to all group members. |
| Group RSVP | "New plan for [group name]: [venue]." | Sent to all group members. |
| Confirmed plan reminder | "You have plans tomorrow — [venue] with [name]." | 24 hours before. |

### What Never Gets Sent
- Re-engagement notifications ("You haven't checked in a while!")
- Streak alerts or gamification nudges
- Marketing or promotional push
- "Your friend just joined!" notifications (shown in-app instead)
- Any notification that reveals availability or identity without prior mutual consent

---

## 12. MVP Scope

### In MVP

| Feature | Priority |
|---------|----------|
| Phone number auth (SMS OTP) | P0 |
| Onboarding flow | P0 |
| Pal network (invite, accept, view) | P0 |
| Availability toggle | P0 |
| Availability slots (add, edit, delete) | P0 |
| 1:1 match detection (toggle + slot) | P0 |
| Match flow (reveal → vibe → venue → RSVP) | P0 |
| Offer-a-spot (1:1) | P0 |
| RSVP cards | P0 |
| Activity log | P0 |
| Push notifications (match, RSVP, reminder) | P0 |
| Groups (create, members, slots, overlap) | P1 |
| Group RSVP | P1 |
| Offer-a-spot (group) | P1 |
| Photo upload to activity log | P1 |
| Group activity log | P1 |

### Explicitly Out of MVP

- Messaging of any kind (DMs, group chat, comments, reactions)
- Public discovery or pal suggestions
- Calendar integrations (Google Cal, Apple Cal)
- Map views or visual proximity display
- Recurring slots ("every Friday evening")
- Real-time venue data (hours, menus, reservations)
- Advanced analytics or admin dashboard
- Web version (mobile-first, native or React Native)
- Paid tier or subscription features

---

## 13. Technical Architecture

### Stack

**Frontend:** React Native (Expo) — iOS and Android from one codebase. Mobile-first.

*Alternative for speed:* Next.js 14 web app for MVP if time-to-launch is the priority. The prototype was built as a React component with a fully established design system. Migrate to native once the core loop is validated.

**Backend:** Supabase
- Auth: Phone number via SMS OTP (Twilio via Supabase Auth)
- Database: Postgres
- Edge Functions: Matching logic, notification triggers, slot expiration, RSVP aggregation
- Realtime: Live group RSVP updates

**Hosting:** Vercel (Next.js) or Expo EAS (React Native)

**Push Notifications:** Expo Notifications (React Native) or OneSignal

**Location:** User-declared neighborhood string only. No device GPS in V1.

**Venue Data:** Curated static list per city (20–30 venues per neighborhood) in V1. Yelp / Google Places integration deferred to V2.

### Environments
- `localhost:3000` — local development
- `staging.palign.app` — internal testing
- `palign.app` — production

### Deployment
Every push to `main` triggers automatic Vercel deploy. Feature branches deploy to preview URLs automatically.

---

## 14. Database Schema

```sql
-- Users
users (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name            text NOT NULL,
  phone           text UNIQUE NOT NULL,
  city            text,
  neighborhood    text,           -- user-declared string, never lat/lng
  avatar_emoji    text DEFAULT '🧑',
  is_available    boolean DEFAULT false,
  available_since timestamptz,    -- for auto-expiry logic
  created_at      timestamptz DEFAULT now()
)

-- User profile preferences
user_interests (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    uuid REFERENCES users ON DELETE CASCADE,
  interest   text NOT NULL
)

user_places (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    uuid REFERENCES users ON DELETE CASCADE,
  place      text NOT NULL
)

-- Pal connections (always mutual)
pals (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_a      uuid REFERENCES users ON DELETE CASCADE,
  user_b      uuid REFERENCES users ON DELETE CASCADE,
  status      text CHECK (status IN ('pending', 'accepted')) DEFAULT 'pending',
  created_at  timestamptz DEFAULT now(),
  UNIQUE(user_a, user_b)
)

-- Availability slots
slots (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid REFERENCES users ON DELETE CASCADE,
  date         date NOT NULL,
  time_of_day  text CHECK (time_of_day IN ('Morning', 'Afternoon', 'Evening')),
  neighborhood text,
  group_id     uuid REFERENCES groups ON DELETE CASCADE,  -- null = personal
  created_at   timestamptz DEFAULT now(),
  expires_at   timestamptz NOT NULL    -- auto-set to end of slot date
)

-- Groups
groups (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL,
  emoji       text DEFAULT '👥',
  color_accent text,
  created_by  uuid REFERENCES users,
  max_members int DEFAULT 10,
  created_at  timestamptz DEFAULT now()
)

group_members (
  group_id   uuid REFERENCES groups ON DELETE CASCADE,
  user_id    uuid REFERENCES users ON DELETE CASCADE,
  joined_at  timestamptz DEFAULT now(),
  PRIMARY KEY (group_id, user_id)
)

-- Match records (1:1)
matches (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_a           uuid REFERENCES users,
  user_b           uuid REFERENCES users,
  triggered_by     text CHECK (triggered_by IN ('toggle', 'slot')),
  status           text CHECK (status IN (
                     'pending_reveal', 'revealed', 'planning',
                     'confirmed', 'declined', 'expired'
                   )) DEFAULT 'pending_reveal',
  user_a_revealed  boolean DEFAULT false,
  user_b_revealed  boolean DEFAULT false,
  created_at       timestamptz DEFAULT now(),
  expires_at       timestamptz    -- silent expiry if no action taken
)

-- Plans (outcome of match or group overlap)
plans (
  id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id           uuid REFERENCES matches,     -- null if group plan
  group_id           uuid REFERENCES groups,      -- null if 1:1 plan
  venue_name         text NOT NULL,
  venue_type         text,
  venue_neighborhood text,
  venue_why          text,                        -- the "offer a spot" note
  offered_by         uuid REFERENCES users,       -- who suggested it
  is_user_pick       boolean DEFAULT false,       -- true = user offered
  planned_date       date,
  planned_time       text,
  status             text CHECK (status IN ('proposed', 'confirmed', 'cancelled'))
                     DEFAULT 'proposed',
  created_at         timestamptz DEFAULT now()
)

-- RSVPs
rsvps (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  plan_id      uuid REFERENCES plans ON DELETE CASCADE,
  user_id      uuid REFERENCES users ON DELETE CASCADE,
  response     text CHECK (response IN ('yes', 'maybe', 'no')),
  responded_at timestamptz DEFAULT now(),
  UNIQUE(plan_id, user_id)
)

-- Activity log
activity (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    uuid REFERENCES users ON DELETE CASCADE,
  group_id   uuid REFERENCES groups ON DELETE CASCADE,  -- null = personal feed
  type       text CHECK (type IN (
               'hangout', 'match', 'pal_joined', 'group_confirmed'
             )),
  text       text,
  plan_id    uuid REFERENCES plans,
  photo_url  text,
  caption    text,
  created_at timestamptz DEFAULT now()
)
```

### Row Level Security (Supabase RLS)
All tables must have RLS enabled. Key policies:

- `users`: readable only by confirmed pals and self
- `slots`: personal slots readable only by confirmed pals; group slots readable only by group members
- `matches`: readable only by the two matched users; identity fields hidden until both `_revealed = true`
- `plans`: readable by plan participants only (match pair or group members)
- `rsvps`: readable by plan participants only
- `activity`: personal feed readable by self only; group feed readable by group members only

---

## 15. Design System

### Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `cream` | `#F8F3ED` | App background |
| `warmWhite` | `#FFFCF8` | Card / panel background |
| `terra` | `#C4593E` | Primary brand, CTAs, active states |
| `terraLight` | `#E8856E` | Hover states, active nav text |
| `terraDark` | `#A3412C` | Button hover |
| `terraTint` | `#FDF0EB` | Tinted backgrounds, filled slots |
| `sage` | `#6B8F71` | Online indicator, confirmed RSVP |
| `sageDark` | `#4A7250` | Confirmed RSVP text |
| `amber` | `#D4860A` | "Maybe" RSVP, "Tomorrow" countdown |
| `amberTint` | `#FEF6E4` | Amber backgrounds |
| `rose` | `#C4596E` | "Can't make it" RSVP |
| `roseTint` | `#FDF0F3` | Rose backgrounds |
| `charcoal` | `#1E1B18` | Primary text |
| `warm600` | `#6B5E52` | Secondary text |
| `warm400` | `#9A8880` | Muted / placeholder text |
| `warm200` | `#E8DDD5` | Standard borders |
| `warm100` | `#F4EEE8` | Subtle backgrounds |
| `nav` | `#17140F` | Left navigation sidebar |

### Typography

| Role | Font | Usage |
|------|------|-------|
| Display | Playfair Display | Headings, modal titles, section headers |
| Body | DM Sans | All UI text, buttons, labels, metadata |

### Component Rules

**Cards:** `border-radius: 20px`, `border: 1px solid warm200`, `background: warmWhite`

**Buttons — Primary:** `background: terra`, `border-radius: 12px`, `font-weight: 600`, shadow `0 4px 16px rgba(196,89,62,.28)`

**Buttons — Ghost:** `border: 1.5px solid warm200`, `background: transparent`, `border-radius: 12px`

**Modals:** `border-radius: 24px`, centered with `backdrop-filter: blur(5px)`, dark overlay at 55% opacity

**Slots:** Pill-shaped, `border-radius: 14px`. Empty = dashed `warm200` border. Filled = solid `terra` border, `terraTint` background.

**Availability countdown pills:**
- Today → terracotta background
- Tomorrow → amber background  
- 3+ days → warm100 background

**Avatars:** Circular, emoji-based in V1. No user photos.

**Animations:** All entrances use `fadeUp` with `cubic-bezier(.22, 1, .36, 1)` — fast in, slow settle. Stagger sequential items by 70ms.

---

## 16. Success Metrics

Palign does not optimize for engagement, session length, or DAUs. The product succeeds when people have real hangouts.

### North Star
**Confirmed plans per active user per month.** Everything else is downstream of this.

### Supporting Metrics

| Metric | Why It Matters |
|--------|---------------|
| Match → RSVP → Confirmed conversion | Where does the funnel leak? |
| Slot fill rate | Are users adding slots or just toggling? Slots = more intentional behavior |
| Toggle → match rate | Is the ambient layer actually surfacing real overlaps? |
| Group plan rate | Are groups generating real coordination or are they ghost networks? |
| Retention after first confirmed plan | Did the product work? Would they use it again? |
| Time from match detected → plan confirmed | Is the flow fast enough? |

### Anti-Metrics (explicitly not optimizing for)
- Daily active users
- Session duration
- Notification open rate
- Messages sent (there are no messages)
- Pal count growth

---

## 17. Open Questions

Decisions that need to be made before Day 2 of development:

**1. Web or native first?**
Native = better for a real-time proximity product, real push notifications, natural feel. Web = faster to ship and validate. Recommendation: Next.js web for MVP, native once core loop validated.

**2. Toggle auto-off duration.**
How long before the availability toggle turns itself off? 4 hours is the current recommendation. Options: 2 hours (more accurate but more friction), 4 hours (good balance), 8 hours (max, user-configurable).

**3. Neighborhood granularity.**
User-declared string ("Brooklyn") vs. borough-level ("Brooklyn" rather than "Williamsburg") vs. user-declared with structured select. Recommendation: free text with soft suggestions for major neighborhoods in each launch city.

**4. Venue data source.**
V1: curated static list per city (20–30 venues per neighborhood), maintained manually. V2: Yelp or Google Places API integration. Static list avoids API dependency and cost for MVP.

**5. Slot overlap notification timing.**
Immediate (fires when overlap detected on slot creation) or batched daily digest? Recommendation: immediate, rate-limited to 1 notification per match pair per day to avoid spam.

**6. Match expiry window.**
How long does an unacted-on match stay alive before it silently expires? Recommendation: 6 hours for toggle-triggered matches, 48 hours for slot-triggered matches.

**7. Invite mechanism.**
Phone contacts import + shareble link, or link-only to avoid contacts permission friction? Recommendation: link-first, contacts import as optional enhancement.

---

## 18. Roadmap

### V1 — Core Loop (MVP)
Onboarding, pal network, toggle, slots, 1:1 match flow, RSVP, basic activity log.

### V2 — Groups + Depth
Groups, group slots, group RSVP, offer-a-spot, photo log. Native mobile app (React Native + Expo).

### V3 — Intelligence Layer
Real venue data (Yelp/Google Places API). Smarter venue suggestions based on past confirmed plans. "You two tend to meet in the morning on weekdays" pattern awareness.

### V4 — Expansion
Multi-city support. Recurring slots ("Every Friday evening"). Calendar integration (read-only — show conflicts, not write).

### Never (by design)
- Messaging / chat
- Public discovery
- Paid promoted venues
- Engagement optimization features
- Stranger matching

---

## Appendix A — Copy Principles

The voice of Palign is a thoughtful friend, not an app.

| Principle | Example |
|-----------|---------|
| Warm, unhurried | "We'll quietly look for matching pals. You'll only hear from us when there's a real overlap." |
| Privacy as feature | "Names only appear if both of you say yes." |
| Silent no | "Saying no leaves no trace. They'll never know you were here." |
| No guilt | After declining: "No worries. We'll look for another time that works." |
| No gamification | Never: "You're on a roll! 🔥" |
| Confirm with warmth | "🎉 You're in. See you there." |

---

## Appendix B — Prototype Reference

A fully interactive React prototype was built to validate all flows in this document. It includes the complete design system, all UI components, the full 1:1 match flow, group creation and RSVP, offer-a-spot, editable slots, and photo upload.

Files: `palign-dashboard.jsx`, `palign-onboarding.jsx`

Use the prototype as the UI reference for implementation. The design tokens in Section 15 are extracted directly from it.

---

*Palign PRD v1.0 — February 2026*
