# Halal App — Product Architecture Document
**Version:** 1.1 | **Status:** Pre-Development | **Classification:** Founder Reference

**Changelog v1.0 → v1.1:**
- Added Pin-Drop Radius Search (Section 6A) — Uber-style map pin with adjustable 5–30 mile radius
- Changed release region from US-only to global at launch, with platform-controlled country access (Section 18)
- Upgraded V1 language support from "schema-ready" to full 20–30+ language UI, including RTL (Section 14)
- Documented existing dev environment / stack alignment (Section 19)

---

## 1. Vision Statement

A community-driven platform where Muslims discover halal businesses, connect with each other, share experiences, promote events, and build trusted local networks — all in a single app. Replaces the fragmented daily stack of X/Twitter + WhatsApp + Google Maps + Eventbrite + Instagram.

**Core Promise:** Verified Halal Discovery + Local Muslim Community + Messaging + Events — in one place.

---

## 2. Decisions Log

| Decision | Choice | Rationale |
|---|---|---|
| Primary user (V1) | Muslim consumer | Build habit first; business monetization follows audience |
| Business schema | Present in DB from day one | Avoids destructive rebuild at V2 activation |
| Directory seeding | Google Maps/Yelp scrape + certification body import | Data before users; community adds on top |
| Geography | Global at launch, platform-controlled per-country access | App store presence everywhere; functional rollout controlled centrally |
| Halal verification | Manual cross-reference against certification registries | Trust requires human sign-off; automatable later |
| Revenue model | One-time consumer download fee + annual business subscription | No ads, no algorithmic manipulation, community-first |
| Authentication | Email OR phone (user chooses) + OTP verification | Flexible onboarding; both paths protect reputation integrity |
| Platform | Mobile primary (iOS + Android via React Native) + Web companion | WhatsApp model; single API consumed by all surfaces |
| Radius Search | Pin-drop map, 5 mile default, 5–30 mile adjustable, confirm-to-search | Uber-style UX; avoids query overload from live-drag |
| Language Support | 20–30+ languages, full UI, V1/MVP | True global readiness, not a V3 afterthought |

---

## 3. Platform Model

```
┌─────────────────────────────────────────────────────────┐
│                    MOBILE (PRIMARY)                      │
│              React Native — iOS + Android                │
└─────────────────────────┬───────────────────────────────┘
                          │ REST / GraphQL API
┌─────────────────────────▼───────────────────────────────┐
│                     API LAYER                            │
│         Node.js + Express / Fastify (API-first)          │
└──────┬──────────┬──────────┬──────────┬─────────────────┘
       │          │          │          │
  PostgreSQL   Redis     S3/CDN     Push/Real-time
  (primary)   (cache/    (media)    (WebSockets /
               sessions)            Firebase FCM)
┌─────────────────────────────────────────────────────────┐
│                  WEB COMPANION                           │
│          Next.js — Same API, read-heavy UI               │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Core Navigation Architecture

| Tab | Label | V1 | V2 | V3 |
|---|---|---|---|---|
| 1 | Home Feed | ✅ | ✅ | ✅ |
| 2 | Explore / Discover | ✅ | ✅ | ✅ |
| 3 | Post (FAB) | ✅ | ✅ | ✅ |
| 4 | Events | ✅ | ✅ | ✅ |
| 5 | Messages | ✅ | ✅ | ✅ |
| — | Directory | ✅ (embedded in Explore) | Standalone tab | ✅ |
| — | Reputation / Badges | — | ✅ | ✅ |
| — | Livestream | — | — | ✅ |
| — | Marketplace | — | — | ✅ |

---

## 5. Data Architecture

### 5.1 Core Entity Schema

#### `users`
```
id (UUID)
auth_method (email | phone)
email
phone_e164
display_name
username (unique)
avatar_url
bio
location_city
location_state
location_country
location_lat
location_lng
account_type (consumer | business | mosque | admin)    ← business-ready from day one
account_status (active | suspended | pending_verification)
reputation_score
badge_ids (array)
is_verified (boolean)
created_at
last_active_at
subscription_tier (free | consumer_paid | business_annual)
subscription_expires_at
```

#### `businesses`
```
id (UUID)
claimed_by_user_id (FK → users, nullable)             ← unclaimed = directory only
name
slug (unique)
category (restaurant | product_brand | service | mosque | school | other)
subcategory
description
address_line1
address_line2
city
state
country
postal_code
lat
lng
phone
website
hours_json
logo_url
cover_url
media_urls (array)
halal_status (certified | community_reported | unverified | not_halal)
certification_body (ISNA | HFA | IFANCA | other | none)
certification_number
certification_expires_at
certification_doc_url
certification_verified_by_admin (boolean)
certification_verified_at
data_source (scraped_google | scraped_yelp | certification_import | user_added | admin_added)
import_external_id                                     ← Google Place ID / Yelp ID for deduplication
average_rating
review_count
is_active
created_at
updated_at
```

#### `posts`
```
id (UUID)
author_user_id (FK → users)
post_type (feed | review | event_update | question | announcement | reminder)
body_text
media_urls (array)
linked_business_id (FK → businesses, nullable)
linked_event_id (FK → events, nullable)
location_lat
location_lng
location_label
hashtags (array)
visibility (public | followers | local_radius)
local_radius_miles
like_count
comment_count
share_count
is_pinned
is_flagged
moderation_status (approved | pending | removed)
created_at
updated_at
```

#### `reviews`
```
id (UUID)
post_id (FK → posts)
business_id (FK → businesses)
reviewer_user_id (FK → users)
rating (1–5)
halal_confidence (certain | likely | uncertain)        ← community trust signal
visit_date
review_body
media_urls (array)
helpful_count
flagged (boolean)
verified_visit (boolean)
created_at
```

#### `events`
```
id (UUID)
organizer_user_id (FK → users)
organizer_business_id (FK → businesses, nullable)
title
description
event_type (eid | dinner | conference | fundraiser | youth | class | jummah | other)
start_at (timestamptz)
end_at (timestamptz)
timezone
venue_name
address
city
state
country
lat
lng
cover_url
is_online (boolean)
online_url
rsvp_enabled (boolean)
rsvp_count
capacity (nullable)
ticket_price (nullable)
currency
hashtags (array)
is_recurring (boolean)
recurrence_rule
is_featured
moderation_status
created_at
updated_at
```

#### `messages` / `conversations`
```
conversations
  id (UUID)
  type (direct | group)
  name (nullable, for groups)
  avatar_url (nullable)
  created_by_user_id
  created_at
  last_message_at

conversation_participants
  conversation_id
  user_id
  joined_at
  last_read_at
  is_admin (boolean)

messages
  id (UUID)
  conversation_id
  sender_user_id
  message_type (text | image | video | voice_note | event_share | business_share)
  body
  media_url
  linked_event_id (nullable)
  linked_business_id (nullable)
  is_deleted
  sent_at
  delivered_at
  read_by (array of user_ids)
```

#### `follows`
```
follower_user_id
followee_type (user | business | mosque | topic | city)
followee_id
created_at
```

#### `notifications`
```
id (UUID)
recipient_user_id
notification_type (follow | reply | mention | event_nearby | restaurant_nearby | event_reminder | rsvp | review_helpful | badge_earned)
actor_user_id (nullable)
linked_entity_type (post | event | business | user)
linked_entity_id
body_preview
is_read
is_push_sent
created_at
```

#### `badges` / `reputation`
```
user_badges
  user_id
  badge_type (community_contributor | halal_expert | local_guide | community_builder)
  specialty (food | finance | travel | certification | schools)   ← nullable
  earned_at
  awarded_by (algorithm | admin)

reputation_events
  user_id
  event_type (review_posted | helpful_vote | event_created | rsvp | discovery_added | post_helpful)
  points_delta
  created_at
```

#### `certification_bodies` (reference table)
```
id
name (ISNA | HFA | IFANCA | JAKIM | MUI | other)
country
website
lookup_url                                              ← future: API endpoint for auto-verification
is_active
```

---

## 6. Feature Architecture by Phase

### V1 — Consumer Foundation

| Feature | Description | Key Tables |
|---|---|---|
| Auth | Email or phone OTP registration | users |
| Profile | Avatar, bio, location, follow system | users, follows |
| Home Feed | Reverse-chron + location-weighted feed | posts, follows |
| Post | Text, photo, hashtags, business tag | posts |
| Comments + Likes | Threaded replies, reactions | comments, likes |
| Explore | Browse by category, location filter | posts, businesses, events |
| Restaurant Directory | Search, filter by halal status, view menu | businesses, reviews |
| Add to Directory | User-contributed listings | businesses |
| Reviews | Star rating + halal confidence signal | reviews |
| Events | Create, RSVP, map, reminder | events |
| Messaging | 1:1 and group chat, voice notes, media | conversations, messages |
| Notifications | All types, push via FCM | notifications |
| Location Alerts | Nearby business/event notifications | notifications, PostGIS |
| Hashtags | #halalfood, #eid, #muslimowned, etc. | posts (hashtags array + FTS index) |
| **Pin-Drop Radius Search** | **Map-based discovery, see Section 6A** | **businesses, events, PostGIS** |

---

## 6A. Pin-Drop Radius Search

A dedicated discovery mode, distinct from the standard Explore list view — built for "what's around me right now" intent.

### Interaction Model (Uber-style)

```
1. User opens "Nearby" / map search mode
2. Map centers on device GPS location by default
3. A pin marks the search center — draggable
4. User drags map (pin stays centered, like Uber's pickup pin)
   → NO live query firing while dragging (per decision: confirm-only)
5. User releases drag + taps "Search This Area"
6. Radius circle renders around pin (visual overlay)
7. Results list populates below/beside map:
   - Muslim-owned businesses
   - Halal restaurants
   - Mosques
   - Islamic schools
   - Events (if event layer toggled on)
8. List sorted by: distance (default) | rating | halal tier
9. Tapping a list item highlights its map pin; tapping a map pin scrolls list to it
```

### Radius Control

| Property | Value |
|---|---|
| Default radius | 5 miles |
| Minimum | 5 miles |
| Maximum | 30 miles |
| Control | Slider or +/- stepper, overlaid on map |
| Unit | Miles (US) / Kilometers (auto-converted by locale, see Section 14) |
| Behavior on radius change | Does NOT auto-search; user must re-confirm (consistent with drag behavior) |

### Result Filtering (within radius search)

```
Category toggles (multi-select, default = all on):
  ☐ Restaurants
  ☐ Mosques
  ☐ Schools
  ☐ Muslim-Owned Businesses
  ☐ Events happening today/this week

Halal tier filter:
  ☐ Certified only
  ☐ Include community-reported
  ☐ Include unverified
```

### Technical Implementation

```sql
-- Core query pattern, fires only on "Search This Area" confirm
SELECT *, ST_Distance(location, ST_MakePoint(:pin_lng, :pin_lat)::geography) AS distance_meters
FROM businesses
WHERE ST_DWithin(
  location,
  ST_MakePoint(:pin_lng, :pin_lat)::geography,
  :radius_miles * 1609.34
)
AND category = ANY(:selected_categories)
AND halal_status = ANY(:selected_tiers)
ORDER BY distance_meters ASC;
```

| Concern | Approach |
|---|---|
| Query cost | Confirm-only search (not live-drag) keeps query volume low; debounce not needed |
| Map rendering | React Native Maps (Google Maps SDK / Apple MapKit under the hood) |
| Pin drag UX | Center-pin-fixed pattern (map moves under a static pin), matches Uber/DoorDash convention users already know |
| Result caching | Redis cache keyed by rounded geohash + radius + filters, 5 min TTL — avoids recomputing identical nearby searches |
| Empty state | "No results in this radius — try expanding to 30 miles" with one-tap radius bump |

### Relationship to Explore Tab

Pin-Drop Search is a **mode within Explore**, not a separate nav tab — keeps the 5-tab structure from Section 4 intact. Explore opens to list view by default; a map icon toggles into Pin-Drop mode.

### V2 — Business Layer + Reputation

| Feature | Description | Key Tables |
|---|---|---|
| Business Accounts | Claim listing, dashboard, post as business | users (account_type=business) |
| Business Annual Sub | Stripe billing, feature gate | subscriptions |
| Verified Halal Badge | Manual admin cross-reference + badge display | businesses (certification fields) |
| Reputation Badges | Community Contributor, Halal Expert, Local Guide, Community Builder | user_badges, reputation_events |
| Trending | Trending restaurants, events, hashtags, posts | computed/Redis |
| Expert Profiles | Specialty badges (food, finance, travel) | user_badges |
| Business Analytics | Views, RSVP counts, follower trends | analytics_events |
| Promoted Listings | Featured placement for annual subscribers | businesses (is_featured) |

### V3 — Platform Scale

| Feature | Description |
|---|---|
| Livestreaming | Mosques stream khutbahs; businesses stream launches |
| Marketplace | Halal products, discovery, purchase |
| Community Fundraising | Mosque/cause fundraisers with progress tracking |
| Islamic Classes | Structured course content |
| Local Sponsorships | City-level halal business sponsorships |
| AI Recommendations | Personalized discovery based on behavior |
| Global Expansion | Multi-language, international certification bodies |

---

## 7. Halal Verification Architecture

```
TRUST TIER SYSTEM

Tier 1 — CERTIFIED (green badge)
  Source: Certification body registry cross-reference
  Process: Admin manually verifies against ISNA/HFA/IFANCA/etc.
  Display: "Certified Halal — [Body Name]" + expiry date

Tier 2 — COMMUNITY REPORTED (yellow badge)
  Source: User-submitted with photo evidence of certificate
  Process: No admin verification; community flagging available
  Display: "Community Reported Halal"

Tier 3 — UNVERIFIED (grey badge)
  Source: Scraped from Google Maps / Yelp or user-added without evidence
  Display: "Not Yet Verified"

Tier 4 — NOT HALAL (red badge)
  Source: Admin confirmed or overwhelming community reports
  Display: "Not Halal"

DISPUTE FLOW
  User flags incorrect certification → Admin review queue
  → Admin updates tier → Original submitter notified
  → Community sees updated status
```

---

## 8. Location Architecture

- All lat/lng stored as PostGIS `GEOGRAPHY(POINT)` columns
- Geospatial indexes on `businesses`, `posts`, `events`
- Location-based queries: `ST_DWithin(point, user_location, radius_meters)`
- Radius defaults: Feed (25 miles), Notifications (10 miles), Directory (50 miles), Pin-Drop Search (5 miles, see Section 6A) — all user-adjustable
- Global schema: `country` + `timezone` on all location entities from day one
- City/region follow system enables non-location-based discovery (diaspora use case)
- Unit display (miles/km) follows device locale, not fixed to US

---

## 9. Notification Engine

| Trigger | Type | Channel |
|---|---|---|
| New follower | Social | Push + In-app |
| Reply to post | Social | Push + In-app |
| Mention (@username) | Social | Push + In-app |
| New halal restaurant within radius | Location | Push + In-app |
| New event within radius | Location | Push + In-app |
| Event RSVP reminder (24h + 1h before) | Event | Push + In-app |
| Event created by followed user/business | Social | In-app |
| Review marked helpful | Reputation | In-app |
| Badge earned | Reputation | Push + In-app |
| New message | Messenger | Push + In-app |
| Business claim approved | Business | Push + Email |
| Halal certification verified | Business | Push + Email |

**Notification Hygiene:** User controls per-category, per-radius. Location alerts are opt-in at onboarding.

---

## 10. Revenue Architecture

| Tier | Who | Price | Gate |
|---|---|---|---|
| Consumer — Free | Any user | $0 | App download, all V1 consumer features |
| Consumer — Paid | Individual user | One-time download fee (App Store / Google Play pricing) | Full feature access |
| Business — Annual | Business account | Annual subscription (Stripe) | Claimed listing, verified badge, analytics, promoted placement, post as business |
| Mosque — Free | Verified mosque accounts | $0 | Special designation; community goodwill; event posting |

**Stripe integration schema fields:** `subscription_tier`, `subscription_expires_at`, `stripe_customer_id`, `stripe_subscription_id` on `users` table — present in V1 schema even if not activated until V2.

---

## 11. Authentication Architecture

```
REGISTRATION FLOW

User chooses: Email OR Phone

Email path:
  Email input → OTP sent → Verify → Profile setup → Location permission → Feed

Phone path:
  Phone (E.164 format) input → SMS OTP → Verify → Profile setup → Location permission → Feed

Both paths:
  OTP expiry: 10 minutes
  Max attempts: 5 before lockout (15 min)
  Re-verification required: on new device, after 30 days inactivity

ACCOUNT TYPES (set at registration, upgradeable)
  consumer         → default
  business         → self-select at signup or upgrade later
  mosque           → self-select + admin approval required
  admin            → internal only
```

---

## 12. Content Moderation Architecture

| Layer | Method | Applies To |
|---|---|---|
| Automated | Keyword filter + image hash matching (PhotoDNA equivalent) | All posts, reviews, messages (flagged not deleted) |
| Community | Flag button on all content | Posts, reviews, businesses, profiles |
| Admin Queue | Flagged content review dashboard | All flagged content |
| Business Disputes | Halal certification dispute flow | Business listings |
| Trusted Moderators | V2: Mosque/community leader accounts with local mod tools | Local content |

**Rule:** No content is auto-deleted. All removals are human-reviewed. Users notified of decisions.

---

## 13. Directory Data Pipeline

```
SEEDING (Pre-Launch)

Source 1: Google Maps API
  → Pull restaurants tagged "halal" by city
  → Store with data_source = 'scraped_google', import_external_id = Google Place ID
  → Halal status = 'unverified' by default

Source 2: Yelp Fusion API
  → Same process, deduplication by lat/lng proximity + name matching
  → Merge records; Google wins on conflicts (Yelp coverage is US/Canada/UK-centric;
    Google Maps is primary source outside those markets)

Source 3: Certification Body Registries
  → Manual import from ISNA, HFA, IFANCA public lists (US)
    + JAKIM (Malaysia), MUI (Indonesia), and other major bodies in priority markets
  → Cross-reference against scraped records
  → Matched records upgraded to halal_status = 'certified'
  → Unmatched = new records with halal_status = 'certified' (source is authoritative)

PRIORITY MARKET SEQUENCING
  Global app-store availability ≠ uniform directory depth at launch.
  Seeding effort is sequenced: large Muslim-population metros first
  (US, UK, Canada major cities + select global metros), expanding
  directory coverage continuously post-launch rather than waiting
  for full global seeding before shipping.

POST-LAUNCH

User adds business → status = 'community_reported' pending review
User uploads cert photo → goes to admin verification queue
Admin verifies → status upgraded to 'certified'
Certification body lookup (V2) → automated re-verification on expiry
```

---

## 14. Global Language & Localization Architecture (V1 Commitment)

Unlike most MVP builds that stub i18n for later, full multi-language support ships in V1 — this is core to the product's identity, not a V3 nice-to-have.

### Language Set (20–30+ at launch)

| Tier | Languages | Rationale |
|---|---|---|
| Tier 1 — Core | English, Arabic, Urdu, Turkish, Indonesian/Bahasa, Malay, French, Bengali | Largest global Muslim-majority and diaspora populations |
| Tier 2 — Major Diaspora | Spanish, Somali, Hausa, Swahili, Persian/Farsi, Punjabi, Pashto, Albanian, Bosnian | Significant US/Europe diaspora communities |
| Tier 3 — Extended Reach | Hindi, Russian, German, Dutch, Italian, Portuguese, Tagalog, Wolof, Kurdish, Amharic | Broader global accessibility |

*Final list confirmed against actual launch-market demographics before translation work begins — this is a working set, not fixed.*

### RTL (Right-to-Left) Support

```
Arabic, Urdu, Persian/Farsi, Pashto, Kurdish (Sorani) → RTL required

Implementation:
  - React Native: I18nManager.forceRTL() + RTL-aware Flexbox (start/end not left/right)
  - All icons, chevrons, swipe gestures mirror automatically
  - Mixed content (Arabic text + English business names) handled via Unicode bidi algorithm
  - Tested independently — RTL bugs are easy to ship invisibly in LTR-default dev environments
```

### Architecture

| Layer | Approach |
|---|---|
| Translation keys | i18next (React Native + Next.js shared config) |
| Key structure | Namespaced by feature: `feed.json`, `directory.json`, `events.json`, `onboarding.json`, `messages.json` |
| Translation source | Professional translation service for Tier 1 (accuracy on religious terminology is non-negotiable) + community-reviewed for Tier 2/3 |
| Fallback | Untranslated strings fall back to English, never blank |
| User-generated content | NOT translated (posts/reviews stay in original language as written) — only UI chrome, system messages, and category labels are localized |
| Locale detection | Device locale on first launch → user-overridable in settings |
| Date/number/currency formatting | `Intl` API, locale-aware throughout |
| Units | Miles/km auto-switched by locale (affects Section 6A radius display) |

### What Does NOT Get Translated in V1

- User posts, reviews, messages (preserve authentic voice; auto-translate is a V2/V3 feature, not V1)
- Business names (proper nouns)
- Hashtags

### Global Expansion Readiness (Beyond Language)

| Concern | V1 Status | Activation |
|---|---|---|
| Multi-currency | Schema present (`currency` field on events + future marketplace) | Config flag per country |
| Timezone | Fully active — `timezone` on events; all timestamps `timestamptz` | Automatic |
| International certification bodies | `certification_bodies` reference table, seeded at launch with major global bodies | Add rows as needed |
| Multi-language | **Fully active at V1** — 20–30+ languages, full UI, RTL support | Live at launch |
| Country-specific halal standards | `certification_body` + `country` on businesses | Filter by country |
| Right-to-left (Arabic/Urdu) | **Fully active at V1** | Live at launch |
| Country access control | Platform-controlled allow/deny per country (see Section 18) | Admin panel |

---

## 15. Key Blind Spots — Addressed

| Risk | Mitigation |
|---|---|
| Cold start problem (no users, no content) | Directory seeded before launch; events + directory give value before social graph exists |
| Fake halal listings | Tier system; community flagging; admin verification queue; cert expiry tracking |
| Duplicate business records | `import_external_id` deduplication on scrape; lat/lng + name fuzzy match |
| Fragmented community (no single city density) | Global reach + follow-by-city feature lets diaspora stay connected to home city |
| Mosque account abuse | Mosque type requires admin approval; special designation is earned not self-granted |
| Global launch with thin directory coverage in non-priority markets | `directory_only` / `waitlist` country tiers (Section 18) let the app appear "available" without overpromising features it can't yet support locally |
| Religious/political speech laws varying drastically by country | `restricted` country tier gives a manual override per market; legal review required before any country exits `waitlist` |
| Translation quality on religious terminology | Tier 1 languages get professional translation specifically for Islamic terms (salah, halal, zabiha, etc.) — not generic machine translation |
| Matrimonial content moderation | Separate content policy; age verification required for that category; V2 feature |
| Apple/Google 30% fee on subscriptions | Factor into pricing; consider web-based subscription purchase option |
| WhatsApp group migration | Group import or invite link flow in V2 Messenger; lower friction switching |
| Halal standards disagreement (Zabiha vs. non-Zabiha) | Surface the certification body clearly; let community filter by their standard |

---

## 16. Tech Stack Summary

| Layer | Choice | Rationale |
|---|---|---|
| Mobile | React Native (Expo) | Single codebase iOS + Android; WhatsApp model |
| Web | Next.js | Same API; SEO for directory pages |
| API | Node.js + Fastify | Fast, lightweight, TypeScript-friendly |
| Database | PostgreSQL + PostGIS | Relational integrity + geospatial queries |
| Cache | Redis | Sessions, feed cache, trending computation |
| Media | AWS S3 + CloudFront CDN | Scalable; signed URLs for private media |
| Auth | Custom OTP (email: SendGrid / SMS: Twilio) | No social login dependency |
| Push | Firebase Cloud Messaging | Cross-platform push |
| Real-time | WebSockets (Socket.io) | Messenger + live notifications |
| Payments | Stripe | Subscriptions + one-time purchases |
| Search | PostgreSQL FTS (V1) → Typesense or Algolia (V2) | Start simple; upgrade when needed |
| Hosting | AWS or Railway (V1) | Railway for speed; AWS for scale |

---

## 17. Build Sequence Recommendation

```
PHASE 0 — Foundation (Weeks 1–4)
  ✦ Supabase project setup, PostGIS extension enabled
  ✦ Database schema (all entities, even V2/V3 fields in stub form)
  ✦ Supabase Auth config (email + phone OTP)
  ✦ User profiles
  ✦ country_access table + admin toggle (Section 18)
  ✦ i18next scaffolding + Tier 1 language files (Section 14)

PHASE 1 — Directory First (Weeks 5–8)
  ✦ Business entity + seeding pipeline (priority markets first)
  ✦ Certification body import
  ✦ Directory browse + search
  ✦ Pin-drop radius search (Section 6A)
  ✦ Add/claim business flow

PHASE 2 — Social Layer (Weeks 9–14)
  ✦ Posts, comments, likes
  ✦ Follow system
  ✦ Home feed (following + location)
  ✦ Hashtags + Explore
  ✦ Notifications

PHASE 3 — Events + Messenger (Weeks 15–20)
  ✦ Event creation + RSVP
  ✦ 1:1 + group messaging (Supabase Realtime)
  ✦ Voice notes
  ✦ Event chat

PHASE 4 — Polish + Launch (Weeks 21–24)
  ✦ Push notifications (location alerts)
  ✦ Onboarding flow
  ✦ Tier 2/3 language rollout (Section 14)
  ✦ Global app store submission with country_access tiers set (Section 18)
  ✦ Consumer download fee activation

PHASE 5 — V2 Business Layer (Post-Launch)
  ✦ Business account activation
  ✦ Stripe annual subscription
  ✦ Reputation + badges
  ✦ Trending
  ✦ Analytics dashboard
```

---

## 18. Country Access Control Architecture

Following the pattern used by Apple App Store, Google Play, and major global platforms: **wide store-level availability, controlled functional availability underneath.**

### Two-Layer Model

```
LAYER 1 — App Store / Play Store Listing
  Default: Available in all countries/regions (deny-list model)
  Apple: "All Countries or Regions" setting in App Store Connect
  Google: Production country targeting in Play Console, broad by default
  Exceptions: Countries excluded only for hard legal/regulatory blockers
              (e.g., platform restrictions, sanctions compliance)

LAYER 2 — Application Feature Access (the real control plane)
  Admin-managed `country_access` table — independent of store settings
  This is where the founder decides "is this country actually ON"
```

### `country_access` Schema

```
country_access
  country_code (ISO 3166-1 alpha-2, PK)
  status (full_access | directory_only | waitlist | restricted)
  allow_new_signups (boolean)
  allow_directory_browsing (boolean)
  allow_posting (boolean)
  allow_messaging (boolean)
  allow_business_claims (boolean)
  allow_payments (boolean)
  restriction_reason (nullable, internal note)
  updated_by_admin_id
  updated_at
```

### Status Tiers

| Status | Meaning | Use Case |
|---|---|---|
| `full_access` | Everything on | Launch markets + expansion-approved countries |
| `directory_only` | Can browse, can't post/message | Soft-launch testing a new country before full social features |
| `waitlist` | App visible, signup captures interest only | Pre-launch hype building in a target country |
| `restricted` | Store listing visible, app functionally locked | Legal/regulatory caution markets, reviewed case-by-case |

### Operational Flow

```
App ships globally available on app stores (Layer 1)
  → New user opens app, device locale detected
  → Backend checks country_access for their country
  → If full_access → normal experience
  → If directory_only → browse-only mode, "Full features coming soon" banner
  → If waitlist → email capture screen, no app access yet
  → If restricted → graceful message, no functional access

Founder/admin panel:
  → Toggle any country between tiers at any time
  → No app store resubmission required (this is server-side, not a store setting)
  → Changes take effect immediately for new sessions
```

This gives full autonomy to expand market-by-market based on directory readiness, language coverage, legal review, or community demand — without ever touching app store country settings or requiring a new build.

---

## 19. Development Environment Alignment

This section documents the existing dev environment already in use (per Worksmart Toolz / Phase 3 handoff) so the Halal App build inherits proven configuration rather than starting cold.

### Machine / OS Layer

| Component | Configuration |
|---|---|
| Host OS | Windows desktop |
| Dev environment | WSL/Ubuntu running on top of Windows |
| WSL username | andre |
| Project path convention | `/home/andre/Projects/` |

### Editor / Tooling

| Tool | Notes |
|---|---|
| VS Code | Windows-side install, bridged to WSL via the WSL extension |
| Terminal | Work happens directly in the WSL terminal, not VS Code's integrated terminal |
| Claude Code | v2.x, Sonnet 4.6 |

### Application Stack (carried forward where applicable)

| Layer | Choice | Halal App Fit |
|---|---|---|
| Framework | Next.js 14.2, App Router, TypeScript strict | ✅ Direct reuse for Web Companion (Section 3) |
| Styling | Tailwind v4 | ✅ Direct reuse |
| Component library | shadcn base-nova on Base UI primitives (not Radix) | ✅ Direct reuse for Web Companion |
| Database / Backend-as-a-Service | Supabase Pro (pg_cron enabled) | ⚠️ See note below |
| Auth | Supabase Auth | ⚠️ See note below |
| Email | Resend (account created, not yet integrated) | ✅ Reuse for OTP email + transactional |
| Hosting | Vercel Hobby (not yet deployed) | ✅ Fits Web Companion; mobile API needs separate consideration at scale |
| Version control | GitHub — `WorksmartToolz/` org | New repo under same org or new org, founder's call |
| Containers | Docker | ✅ Reuse for local dev parity |

### Stack Reconciliation Note

Section 16 of this document originally specified Node.js/Fastify + raw PostgreSQL + PostGIS as a generic recommendation. Given the existing **Supabase Pro** investment (which is PostgreSQL + PostGIS-capable, plus built-in Auth, Realtime, and Storage), the practical recommendation is:

```
USE SUPABASE AS THE BACKEND, NOT RAW NODE/POSTGRES

Rationale:
  - Supabase Postgres supports PostGIS (required for Sections 6A, 8) — enable via extension
  - Supabase Auth can handle email + phone OTP (Section 11) natively
  - Supabase Realtime can replace a custom Socket.io layer for Messenger (Section 5)
  - Supabase Storage replaces raw S3 setup for media (avatars, business photos, voice notes)
  - pg_cron (already enabled) is well-suited for: certification expiry checks,
    trending recalculation, notification digest jobs
  - Avoids standing up and maintaining a separate Express/Fastify API layer for V1

What still needs custom build regardless of Supabase:
  - React Native mobile app (Supabase has a JS client, but UI/UX is custom)
  - Pin-drop radius search logic (Section 6A) — application-layer query construction
  - Reputation/badge scoring logic (Section 5, badges tables)
  - Directory scraping/seeding pipeline (Section 13) — runs as a separate script/job, writes into Supabase
  - i18n translation management (Section 14) — independent of backend choice
  - Country access control logic (Section 18) — middleware layer checking Supabase data
```

**This supersedes the generic stack listed in Section 16 for backend/auth/realtime/storage.** Section 16's mobile framework (React Native), payments (Stripe), and push (FCM) recommendations stand unchanged.

---

*Document Owner: Founder | Next Step: Validate Phase 0 schema with lead developer before any frontend work begins*
