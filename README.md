<!--
  Profile README for priyanshuraj20
  Keep this page evidence-led: link only projects and demos that are live and accurate.
-->

<div align="center">

# Priyanshu Raj

### Software Engineering Student · Backend & Full-Stack Developer

I build beyond the happy path — where concurrency, payments, and failure handling decide whether software actually works. My focus is turning real problems into reliable product workflows.

<a href="https://github.com/priyanshuraj20"><img src="https://img.shields.io/badge/GitHub-priyanshuraj20-181717?style=for-the-badge&logo=github" alt="GitHub"/></a>
<a href="https://www.linkedin.com/in/priyanshuraj2005"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"/></a>
<a href="https://personal-portfolio-eight-red-13.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel" alt="Portfolio"/></a>

<br/>

![Profile views](https://komarev.com/ghpvc/?username=priyanshuraj20&style=flat-square&color=blueviolet)
![Open to learning](https://img.shields.io/badge/Currently-Building%20%26%20Learning-2ea44f?style=flat-square)

</div>

---

## 👋 A little about me

I'm a third-year B.Tech Computer Science student at **Parul University**. I enjoy taking a problem apart, understanding its constraints, and building the backend workflows that make the product reliable.

My interests centre on **backend engineering, full-stack development, problem solving, and practical Generative AI applications**. I care about the engineering decisions behind a feature — not just getting a screen to work.

## 🧰 Technologies & tools

<p align="left">
  <strong>Languages</strong><br/>
  <img src="https://skillicons.dev/icons?i=java,js,python,sql" alt="Java, JavaScript, Python and SQL"/>
</p>

<p align="left">
  <strong>Frontend</strong><br/>
  <img src="https://skillicons.dev/icons?i=react,html,css,tailwind,vite" alt="React, HTML, CSS, Tailwind and Vite"/>
</p>

<p align="left">
  <strong>Backend & APIs</strong><br/>
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi" alt="Node.js, Express and FastAPI"/>
</p>

<p align="left">
  <strong>Data & infrastructure</strong><br/>
  <img src="https://skillicons.dev/icons?i=mongodb,postgres,redis,mysql,elasticsearch,git,github" alt="MongoDB, PostgreSQL, Redis, MySQL, Elasticsearch, Git and GitHub"/>
</p>

<p align="left">
  <strong>AI application development</strong><br/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/LangGraph-Graph%20workflows-6B46C1?style=flat-square" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-4B5563?style=flat-square" alt="RAG"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
</p>

---

## 🚀 What I've built

I like working on products where the engineering decisions solve a real user or system problem.

### 01 · Rentora — Marketplace with reliable booking workflows

<p>
  <a href="https://rentora-sandy.vercel.app/"><img src="https://img.shields.io/badge/Live%20App-Explore%20Rentora-16a34a?style=for-the-badge&logo=vercel&logoColor=white" alt="Explore Rentora"/></a>
  <a href="https://github.com/priyanshuraj20/Rentora"><img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="Rentora source"/></a>
</p>

<a href="https://rentora-sandy.vercel.app/"><img src="https://raw.githubusercontent.com/priyanshuraj20/Rentora/main/frontend/src/assets/hero/bike.jpg" alt="Rentora marketplace product preview" width="760"/></a>

**Problem**  
A marketplace needs more than listing discovery. Users also need dependable booking flows, secure payments, verified handovers, and up-to-date search results.

**Solution**  
Built a peer-to-peer marketplace with location-aware discovery, booking lifecycle management, real-time chat, Razorpay payment flows, and asynchronous background processing.

**Engineering highlights**
- Elasticsearch discovery with MongoDB geospatial fallback.
- BullMQ + Redis workers for email, booking updates, search synchronisation, and media cleanup.
- Socket.IO messaging and JWT authentication with role-based access control and CSRF protection.
- Photo-gated, time-limited handover and return PIN workflow.

**Impact**  
Brings discovery, booking, payment, and handover into one connected workflow, while moving scheduled and slower tasks out of the main API request cycle.

<sub>Stack: Node.js · Express · React · MongoDB · Redis · BullMQ · Elasticsearch · Socket.IO · Razorpay</sub>

<br/>

### 02 · Voxa AI — Real-time multilingual speech translation

<p>
  <a href="https://voxa-ai-two.vercel.app/"><img src="https://img.shields.io/badge/Live%20App-Try%20Voxa%20AI-16a34a?style=for-the-badge&logo=vercel&logoColor=white" alt="Try Voxa AI"/></a>
  <a href="https://github.com/priyanshuraj20/Voxa-ai"><img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="Voxa AI source"/></a>
</p>

<a href="https://voxa-ai-two.vercel.app/"><img src="https://raw.githubusercontent.com/priyanshuraj20/Voxa-ai/main/Frontend/my-app/public/assets/landing_page.png" alt="Voxa AI landing page preview" width="760"/></a>

**Problem**  
Language barriers make live meetings, videos, and other browser audio difficult to follow when the speaker uses a different language.

**Solution**  
Built a speech translation platform that captures microphone or browser-tab audio, transcribes speech, corrects the transcript, translates it, and generates spoken output. It also includes a PDF translation workflow and a Chrome extension for tab-audio capture.

**Engineering highlights**
- FastAPI backend with REST, WebSocket, and Server-Sent Events workflows.
- Streaming audio pipeline with Voice Activity Detection (VAD).
- Speech processing with Whisper, transcript correction through Claude via OpenRouter, Azure translation, and ElevenLabs text-to-speech.
- React, Vite, and TypeScript dashboard with Chrome Manifest V3 extension support.

**Impact**  
Connects transcription, translation, and voice generation in one workflow, helping users follow multilingual audio without manually switching between separate tools.

<sub>Stack: Python · FastAPI · React · TypeScript · WebSockets · SSE · Whisper · Claude · Azure Translator · ElevenLabs · MongoDB</sub>

<br/>

### 03 · HealthBridge — Safer appointment booking & payments

<p>
  <a href="https://hospital-appointment-app-steel.vercel.app/"><img src="https://img.shields.io/badge/Live%20App-Open%20HealthBridge-16a34a?style=for-the-badge&logo=vercel&logoColor=white" alt="Open HealthBridge"/></a>
  <a href="https://github.com/priyanshuraj20/HealthBridge-AI-powered-Healthcare-Access-Hospital-Management-Platform"><img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="HealthBridge source"/></a>
</p>

<a href="https://hospital-appointment-app-steel.vercel.app/"><img src="https://raw.githubusercontent.com/priyanshuraj20/HealthBridge-AI-powered-Healthcare-Access-Hospital-Management-Platform/main/Frontend/public/images/screenshots/doctor_directory.png" alt="HealthBridge doctor directory preview" width="760"/></a>

**Problem**  
Appointment systems must prevent two patients from booking the same doctor slot, verify payments on the server, and ensure users can only modify their own appointments.

**Solution**  
Built a healthcare appointment application with doctor discovery, slot booking, JWT authentication, Razorpay payments, and follow-up management.

**Engineering highlights**
- PostgreSQL partial unique index to protect active appointment slots against concurrent booking.
- Razorpay HMAC-SHA256 signature verification and idempotent order creation.
- Ownership checks on appointment mutations to reduce IDOR risk.
- Prisma transactions for booking workflows.

**Impact**  
Moves critical booking and payment checks to the backend and database, rather than relying on the client to enforce correctness.

<sub>Stack: React · Node.js · Express · PostgreSQL · Prisma · Razorpay</sub>

---

## 📌 Highlights

<div align="center">

| 1,000+ | 1908 | 1575 | Pre-Finalist |
|:---:|:---:|:---:|:---:|
| DSA problems solved | Peak LeetCode rating | CodeChef rating | Flipkart GRiD 8.0 |

**B.Tech CSE · Parul University · CGPA 8.72/10**

</div>

## 🔭 What I'm working on

- Strengthening backend engineering fundamentals and system design.
- Building and refining full-stack products with real workflows.
- Exploring LangChain, LangGraph, RAG, and evidence-grounded AI applications.
- Practising DSA and improving problem-solving consistency.

## 📊 Coding profiles

<p align="center">
  <a href="https://leetcode.com/u/Priyanshuagr2005/"><img src="https://img.shields.io/badge/LeetCode-1908%20peak-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <a href="https://www.codechef.com/users/steam_steel_61"><img src="https://img.shields.io/badge/CodeChef-1575-5B4638?style=for-the-badge&logo=codechef" alt="CodeChef"/></a>
  <a href="https://www.geeksforgeeks.org/profile/priyanshuagrwl?tab=activity"><img src="https://img.shields.io/badge/GeeksforGeeks-Profile-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks"/></a>
</p>

## 🤝 Let's connect

I'm always glad to connect with engineers, developers, and people building useful products.

<p align="center">
  <a href="https://www.linkedin.com/in/priyanshuraj2005">LinkedIn</a> ·
  <a href="https://personal-portfolio-eight-red-13.vercel.app/">Portfolio</a>
</p>

<div align="center">

**Build with intent. Understand the problem. Make the solution count.**

</div>
