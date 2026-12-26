# Adda — Your neighbourhood, in your language

## 1. Concept
**Problem:** Instagram, Facebook and YouTube are built around global, English-first, follower-count content. For most Indians, the useful stuff is local: water cuts, tutors, bus routes, local events. Today that lives in messy WhatsApp groups.
**Target audience:** Tier 1–3 city users aged 18–45, including people who are more comfortable in their mother tongue than in English.
**Unique value:** A **local, language-first, usefulness-ranked** social network. You see posts from your city ("Adda"), only in the languages you read, and the feed is ranked by how *helpful* posts are, not by how viral they are.

## 2. Features (★ = built in the MVP)
| # | Feature | Problem solved | Implementation |
|---|---|---|---|
| 1 ★ | **Language-first feed and UI** | English-heavy apps exclude many users | User picks the languages they read at signup, posts are tagged by language, the feed filters on that, and the UI switches between English and Hindi through i18n dictionaries |
| 2 ★ | **Local Addas** | Global feeds bury local information | Every user and post belongs to an Adda (city; pincode-level later). Tabs: My Adda / All India |
| 3 ★ | **"Helpful" votes and trust score** | Vanity metrics reward clickbait | A separate "Helpful" reaction is weighted 3× a like in ranking. Helpful votes received add up to a public trust score on the profile |
| 4 ★ | **Ask Adda** | Local questions get lost in WhatsApp groups | Posts can be marked as questions for your area and get their own tab |
| 5 | **Voice posts with auto-transcription** | Low typing comfort in Indic scripts | Record audio, transcribe with Bhashini / IndicWhisper, and store both |
| 6 | **Verified local pages** | Fake shops and scams | KYC-lite verification (GST/Udyam) for local businesses, shown as a badge |
| 7 | **Lite mode** | Costly data, low-end phones | PWA with text-first content, compressed images and offline caching |

## 3. UI/UX
The working MVP serves as the wireframe. It has five screens: **Feed** (composer at the top, then the My Adda / Ask / All India tabs), **Create** (inline: text, language, question toggle), **Discover** (active Addas and people near you, plus search), **Profile**, and **Comments** (inline). **Notifications** and **Messaging** are wireframed below.
```
Notifications                       Messages
┌───────────────────────────┐       ┌───────────────────────────┐
│ ✅ Priya found your post   │       │ Rahul  · Tutor near Saket? │
│    helpful                 │       │ Priya  · Thanks for the…   │
│ 💬 Rahul replied to your Q │       ├───────────────────────────┤
│ 📍 New in Delhi Adda: 5    │       │ [ type a message…   ] [➤] │
└───────────────────────────┘       └───────────────────────────┘
```
**How it stays simple:** one feed with three tabs, no stories or reels clutter, one composer, large tap targets, the user's own language, and icons paired with text.

## 4. Technical architecture
**Production stack:** React Native (Android first) + Next.js PWA · Node.js (NestJS) REST API · PostgreSQL (+ PostGIS for locality) · Redis (feed cache, rate limits) · S3/Cloudflare R2 + CDN for media · OpenSearch for multilingual search · AWS Mumbai region (data residency, DPDP Act 2023).
**MVP stack:** a single HTML/JS file with localStorage as the database, so it can be deployed anywhere for free. The data model maps 1:1 to the schema below.

```mermaid
flowchart LR
  App[Mobile app / PWA] --> CDN[CloudFront CDN]
  App --> LB[Load balancer] --> API[API servers - stateless, autoscaled]
  API --> PG[(PostgreSQL primary + read replicas)]
  API --> R[(Redis: cache, sessions, rate limit)]
  API --> S3[(Object storage: media)]
  API --> Q[Queue - SQS] --> W[Workers: feed fan-out, moderation, transcription, notifications]
  W --> OS[(OpenSearch)]
  W --> FCM[Push - FCM]
```

**Schema (initial):**
```sql
users(id PK, username UNIQUE, name, phone UNIQUE, password_hash, adda_id FK, bio, created_at)
user_languages(user_id FK, lang_code, PK(user_id, lang_code))
addas(id PK, name, city, pincode, geo GEOGRAPHY)
posts(id PK, user_id FK, adda_id FK, lang_code, type ENUM('post','ask'), text, media_url, created_at,
      INDEX(adda_id, lang_code, created_at))
reactions(post_id FK, user_id FK, kind ENUM('like','helpful'), PK(post_id, user_id, kind))
comments(id PK, post_id FK, user_id FK, text, created_at)
follows(follower_id, followee_id, PK(both))
messages(id PK, sender_id, receiver_id, text, created_at, read_at)
notifications(id PK, user_id, type, ref_id, seen, created_at)
```
**Auth and security:** phone OTP login (the norm in India) issuing a JWT access token plus a refresh token; bcrypt/argon2 password hashes (the MVP uses salted SHA-256); HTTPS everywhere; input validation and output escaping (as done in the MVP); rate limiting per IP and per user; report/block tools; DPDP-compliant consent and data deletion.
**Performance and scale (10K → 1M+):**
- *10K:* one API server, one Postgres instance, Redis.
- *100K:* autoscaled stateless API, read replicas, CDN for media, feeds precomputed per Adda+language in Redis.
- *1M+:* shard posts by `adda_id` (locality is a natural partition key), queue-based fan-out, OpenSearch for search, and moderation and transcription moved to async workers.

## 5. MVP
`index.html` — open it in a browser, or deploy free on **GitHub Pages / Netlify Drop**.
Done: register/login · profiles (edit bio and Adda) · publishing · ranked feed · likes and comments · search and discovery · **4 innovative features** (language-first, Addas, Helpful/trust score, Ask Adda). Demo data is seeded on first run. Sign up with Delhi + Hindi to see it in action.

## 6. Feasibility
**Why it can succeed:** (1) 500M+ non-English internet users are underserved; (2) hyperlocal needs are real and daily; (3) cheap data drives mobile-first usage; (4) WhatsApp groups prove the demand but are unstructured and unsearchable; (5) local businesses need cheap local reach, which is a clear revenue path.

| Challenge | Solution |
|---|---|
| Competition (Meta, ShareChat) | Own the "useful local" niche, not entertainment. Launch city by city |
| Cold start / user acquisition | Seed with RWAs, college groups and local admins; let people share posts to WhatsApp |
| Retention | Ask Adda answers and local alerts give a daily reason to return; push notifications for your area only |
| Moderation in many languages | Community reporting + trust-weighted moderators + Indic toxicity models; strict rules on misinformation |
| Infra costs | Text-first, compressed media, CDN, serverless workers, Mumbai region |
| Monetisation | Local business listings, promoted posts per Adda, verified page subscriptions. No invasive tracking |

## 7. Team and execution (5 developers)
- **Tech lead (me):** architecture, reviews, infra/DevOps
- **2 × Backend:** API/auth/feed; search/moderation/workers
- **1 × Mobile/Frontend:** React Native + PWA
- **1 × Full-stack/QA:** admin tools, test automation, i18n

**Process:** 2-week sprints; GitHub PRs with at least 1 reviewer and CI (lint, unit tests, integration tests); trunk-based development with feature flags; staging → production through GitHub Actions; short ADRs (architecture decision records) for big decisions; weekly demo.

**30–60–90 roadmap**
- **Days 0–30:** auth (OTP), profiles, posts, Adda feed, languages, CI/CD, staging. Pilot in 1 city.
- **Days 31–60:** Ask Adda, Helpful/trust, comments, notifications, search, reporting/moderation, Hindi + 2 more languages.
- **Days 61–90:** voice posts + transcription, messaging, verified local pages, analytics, load-testing to 100K, expand to 3 cities.

## 8. Presentation outline (5 slides, about 5 minutes)
1. The problem: global feeds vs local needs
2. Adda: concept and the 4 MVP features
3. Live demo: sign up, Hindi UI, post a question, mark a post helpful, search
4. Architecture and scaling plan
5. Feasibility, team plan and roadmap
