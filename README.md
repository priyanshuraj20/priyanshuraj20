# Priyanshu Raj

**B.Tech CSE @ Parul University (2024–2028) · Backend & AI application developer**

I build backend-heavy products where the hard parts matter: concurrent bookings, secure payments, evidence-backed AI, and reliable async workflows. My recent projects are a multi-agent pharmaceutical research platform and a rental marketplace with geospatial discovery and multilingual voice search.

## Selected work

### [MoleculeIQ](https://github.com/priyanshuraj20/MoleculeIq) · [Live app](https://molecule-iq.vercel.app/)
An AI-powered pharmaceutical research platform that turns a drug or molecule query into a research dossier.

- Orchestrates **five LangGraph agents** across clinical trials, scientific literature, market data, patents, and drug repurposing.
- Streams research progress to the React app with **Server-Sent Events**.
- Labels data as real, simulated, or unavailable; the **0–100 opportunity score only uses verified sources**.
- Normalizes drug brand names, caches reports in Redis, and exports PDF and JSON.

**Stack:** Python · FastAPI · LangGraph · React · Redis · Gemini · PostgreSQL

### [Rentora](https://github.com/priyanshuraj20/Rentora) · [Live app](https://rentora-sandy.vercel.app/)
A peer-to-peer rental marketplace for discovering and booking nearby rentals.

- Uses **Elasticsearch** for geolocation-based listing search and **Socket.IO** for real-time messaging.
- Runs booking, email, search-sync, and media-cleanup work asynchronously with **BullMQ and Redis**.
- Adds Hindi, Hinglish, and English voice search with Sarvam AI speech-to-text and text-to-speech.
- Implements JWT, role-based access control, and CSRF protection; fixed payment-replay and booking-cancellation IDOR issues.

**Stack:** Node.js · Express · MongoDB · Redis · BullMQ · Elasticsearch · Socket.IO

### [HealthBridge](https://github.com/priyanshuraj20/HealthBridge-AI-powered-Healthcare-Access-Hospital-Management-Platform) · [Live app](https://hospital-appointment-app-steel.vercel.app/)
A healthcare appointment and payment app built around reliable booking flows.

- Prevents two patients from claiming the same doctor slot with a PostgreSQL partial unique index.
- Verifies Razorpay signatures server-side and makes order creation idempotent.
- Protects appointment changes with role and ownership checks.

**Stack:** React · Node.js · Express · PostgreSQL · Prisma · Razorpay

## What I work with

- **Languages:** Python, JavaScript, Java, SQL
- **Backend:** FastAPI, Node.js, Express, REST APIs, OAuth 2.0, JWT
- **AI:** LangChain, LangGraph, RAG, AI agents, prompt engineering, Gemini, Sarvam AI
- **Data & infrastructure:** PostgreSQL, MongoDB, MySQL, Redis, Elasticsearch, BullMQ
- **Frontend:** React, HTML, CSS
- **Computer science:** DSA, OOP, DBMS, operating systems

## Highlights

- **1,000+** DSA problems solved across LeetCode, GeeksforGeeks, and CodeChef
- **LeetCode peak rating:** 1908 · Top 6.43%
- **CodeChef rating:** 1575
- **Flipkart GRiD 8.0:** National Pre-Finalist
- **B.Tech CSE:** Parul University · CGPA 8.72/10

## Certifications

Python (IBM Developer Skills Network) · Claude Code 101 (Anthropic) · Java Basic (HackerRank) · AI Fundamentals (Cisco)

## Links

[Portfolio](https://personal-portfolio-eight-red-13.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/priyanshuraj2005) · [LeetCode](https://leetcode.com/u/Priyanshuagr2005/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/priyanshuagrwl?tab=activity) · [CodeChef](https://www.codechef.com/users/steam_steel_61) · [All repositories](https://github.com/priyanshuraj20?tab=repositories)
