# ⚽ Arena Madness — A World Cup Prediction Game for 7,400+ Players

> A real-time, March Madness–style FIFA World Cup 2026 prediction platform I designed, built, and operated **solo in ~2 days** using AI-assisted development — then scaled and improved over a month to serve **7,400+ players** with **zero downtime**.

*This repository is a case study / write-up. The application was an internal tool, so the source code is not published here. This document explains what I built, how, and what I learned.*

---

## 📊 At a Glance

| Metric | Result |
|---|---|
| 👥 Registered players | **7,400+** |
| 🎯 Predictions made | **180,000+** |
| 🏆 Matches covered | **104** (group stage + full knockout) |
| 🌍 Player countries | **25+** |
| 📅 Days live | **31**, continuous |
| ⏱️ Downtime | **Zero** |
| 🛠️ Initial build time | **~2 days**, solo |
| 💰 Running cost | **~$3–5 / month** (serverless) |

---

## 🎯 The Idea

Every year, March Madness brings people together at work — bracket rivalries, friendly trash talk, and connections across teams that wouldn't otherwise happen. Football's World Cup, the biggest sporting event on the planet, never had that equivalent in my workplace.

So I built one: a prediction game where anyone could pick match outcomes, compete on a single global leaderboard, form private mini-leagues with their team, and follow it all in real time — with points that escalated as the tournament progressed.

The app was just the tool. The real goal was bringing people together over the game. **7,400+ people showed up.**

---

## 🏗️ Architecture

A fully **serverless, event-driven** system that scaled automatically and required zero manual operation once live.

```
   ┌──────────────────┐
   │  Live Scores API │  Real match results & fixtures
   └────────┬─────────┘
            │ scheduled pull (every ~10 min)
            ▼
   ┌──────────────────┐        ┌──────────────────┐
   │   Match Sync     │        │  User Predictions│
   │   (serverless)   │        │  (saved via API) │
   └────────┬─────────┘        └────────┬─────────┘
            │                           │
            ▼                           ▼
   ┌───────────────────────────────────────────┐
   │              NoSQL Database                 │
   │   (matches · predictions · users · leagues) │
   └────────┬───────────────────────┬────────────┘
            │ match finishes         │
            ▼                        │
   ┌──────────────────┐             │
   │  Scoring Engine  │  Every ~1 min during matches:
   │  (serverless)    │  • detect finished match
   │                  │  • find all predictions for it
   │                  │  • apply team-based cascade scoring
   │                  │  • award escalating points
   │                  │  • snapshot ranks for movement
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │   Leaderboard    │  Live-ranked, computed on demand
   │   (serverless)   │  → scales to 50,000+ users
   └────────┬─────────┘
            │
     ┌──────┴───────┐
     ▼              ▼
 ┌────────┐   ┌──────────────┐
 │  Web   │   │ Daily Digest │  AI-generated banter
 │  App   │   │  to Slack    │  (grounded to facts only)
 └────────┘   └──────────────┘
```

### Tech Stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | **React + TypeScript (Vite)** | Interactive SPA — brackets, leaderboards, live scores |
| Backend | **AWS Lambda (Node.js)** | Scoring, predictions, leaderboard, notifications |
| Database | **Amazon DynamoDB** | Users, predictions, matches, leagues (with GSIs) |
| API | **Amazon API Gateway** | REST routing between frontend and backend |
| Scheduling | **Amazon EventBridge** | Triggers the score poller & data sync |
| Infra as Code | **AWS CDK** | ~187 cloud resources, fully reproducible |
| Secrets | **AWS Secrets Manager** | API keys and webhooks |
| GenAI | **Amazon Bedrock (Claude)** | AI-written daily digest commentary |
| External data | **Live football data + odds APIs** | Real scores, fixtures, and bookmaker odds |

---

## 🧠 The Interesting Engineering

The hard part wasn't the happy path — it was **correctness at scale under real-world messiness.**

### Real-time scoring engine
A scheduled poller detected finished matches, looked up every prediction for that match via a database index, scored them, and rebuilt the ranked leaderboard — within seconds, automatically, for thousands of users.

### Team-based bracket cascade
Knockout scoring works like a real bracket: if your picked team got eliminated upstream, your downstream picks correctly score zero. I implemented this as a **recursive resolution function** that traces each player's bracket, with sensible fallbacks for players who joined late.

### Data-integrity guardrails
Running a competition means people care deeply about fairness. I built:
- **Idempotent scoring** (a match is never double-counted)
- **Race-condition protection** (never score a knockout match before the result is confirmed; never overwrite a real team with a placeholder)
- **Rank snapshots** for up/down movement tracking
- A hard rule: **never modify live player data** without a dry-run showing exactly who's affected

### Scaling from 100 to 7,400 users
As adoption grew, I hit real limits and fixed them: batched database writes, paginated every query to avoid page-size limits, and moved the leaderboard from a fragile precomputed table to an on-demand computation that scales to 50,000+.

---

## 🎮 Features

- **Match Predictions** — pick outcomes for all group-stage matches, with community-pick % shown after lock
- **Knockout Bracket** — March Madness–style waterfall with cascading picks
- **Group Order** — rank teams within each group for bonus points
- **Global Leaderboard** — live rankings, movement arrows, accuracy bars, shareable scorecards, and a fun "prediction personality"
- **Mini Leagues** — private leagues with one-click join links to compete with your own team
- **Awards** — predict Golden Boot, Golden Glove, Dark Horse, and Biggest Flop
- **Analytics** — tournament-wide insights and your personal rank journey
- **Head-to-Head Compare** — compare your picks against any other player
- **Live Scores & Standings** — real-time match tracking and group tables

---

## 🤖 Built with AI — What It Unlocked

I'm a **Business Intelligence Engineer by background** Before this, I'd never shipped a full-stack React app or designed a serverless backend.

Using an AI-powered IDE, I worked at the level of **ideas and decisions** rather than fighting syntax. Things that used to take half a day took ten minutes. The first working version shipped in **two days**.

**What I learned about building with AI:**
- ⚡ It's a phenomenal accelerator — but not an autopilot
- 🎯 It's confident even when it's subtly wrong — you must test what matters
- 🧩 It doesn't hold the whole system in its head — *you* stay the architect
- 🚧 It hallucinates without data — I had to strictly ground the AI commentary to prevent it inventing match events
- 🔒 It's eager to act in bulk — anything touching real user data needs a human gate

The real headline isn't "AI wrote code." It's that AI **collapsed the barrier between having an idea and shipping it.** The bottleneck stopped being *"can I build this?"* and became *"what's worth building?"*

---

## 📈 Outcome

- **7,400+ players** across 25+ countries, entirely organic growth
- **Zero downtime** across the 31-day tournament
- **60+ mini-leagues** created by teams and offices
- Ran fully autonomously — scoring within seconds of each final whistle
- The most common post-tournament feedback: *"When's the next one?"*

The platform is reusable for any tournament — Champions League, Premier League, Women's World Cup, and more are the natural next steps.

---

## 💭 Reflections

What made me happiest wasn't the code. It was watching colleagues across the world — different orgs, countries, and levels — bond over football. Strangers became rivals. People who'd never met were trash-talking in chat over a game.

That's the thing about building: **you no longer need to be an expert in everything to make something real.** You need a clear idea, the willingness to start, and AI as a partner. The tools have changed. The barrier is gone.

The only question left is *what will you build?*

---

*Built solo · Powered by AWS serverless · Accelerated by AI*

