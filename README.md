
<!--
AMAN AZAD — ENGINEERING STUDIO
Design direction: editorial, minimal, technical.
Inspired by Unslop's design principles:
https://github.com/heydamir/unslop
-->

<table width="100%">
<tr>
<td>

**azad / engineering**

</td>
<td align="right">

`INDIA` · `2026`

</td>
</tr>
</table>

<br/>

<table width="100%">
<tr>
<td width="68%" valign="center">

# Aman Azad.

### Software Engineer & Applied AI Developer

I build production software, reliable backend systems
and intelligent applications that solve real problems.

Currently working across full-stack product engineering,
backend performance and agentic AI.

[Portfolio ↗](https://amanazad.dev) ·
[LinkedIn ↗](https://linkedin.com/in/amanazads) ·
[Email ↗](mailto:azadaman1apl@gmail.com)

<br/>

<img src="https://img.shields.io/badge/Available_for_opportunities-263D29?style=flat-square&logo=statuspage&logoColor=B4D7A0" alt="Available for opportunities"/>

</td>
<td width="32%" align="center">

<img src="https://github.com/amanazads.png?size=400" width="180" alt="Aman Azad"/>

<br/>

<sub>ENGINEER / BUILDER / EXPLORER</sub>

</td>
</tr>
</table>

<img width="100%" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&duration=3500&pause=1800&color=829A78&width=750&height=30&lines=Building+reliable+software.;Exploring+the+frontier+of+applied+AI.;Engineering+systems+that+solve+real+problems." alt="Engineering focus"/>

---

<sub>01 / OVERVIEW</sub>

## Building at the intersection of software and intelligence.

<table width="100%">
<tr>
<td width="60%" valign="top">

#### Currently working

**CKRIPT**

Founding Engineer & Technical Lead

AI-powered product engineering, backend architecture,
performance optimization and intelligent workflows.

<br/>

**Slydr**

Software Engineering Intern · Remote

Full-stack software development and digital gifting
product engineering.

</td>
<td width="40%" valign="top">

#### Engineering focus

- Backend architecture
- Full-stack applications
- Agentic AI
- Distributed systems
- Performance engineering
- AI evaluation and safety

<br/>

**Education**

Computer Science Engineering  
Panjab University · 2023–2027

</td>
</tr>
</table>

<br/>

<table width="100%">
<tr>
<td width="25%" align="center">

# ~60%

<sub>BACKEND RESPONSE<br/>IMPROVEMENT</sub>

</td>
<td width="25%" align="center">

# 1,000

<sub>AI SIMULATION<br/>CASES</sub>

</td>
<td width="25%" align="center">

# 160

<sub>ADVERSARIAL<br/>TEST SCENARIOS</sub>

</td>
<td width="25%" align="center">

# 50+

<sub>CONTRIBUTORS<br/>MENTORED</sub>

</td>
</tr>
</table>

---

<sub>02 / SELECTED WORK</sub>

## From ideas to engineered systems.

A selection of projects across AI infrastructure,
intelligent applications and production software.

<br/>

<table width="100%">
<tr>
<td width="50%" valign="top">

<sub>01 — AI INFRASTRUCTURE</sub>

### AgentPay

**Autonomous AI Commerce Control Plane**

<img width="100%" src="https://github-readme-stats.vercel.app/api/pin/?username=amanazads&repo=AgentPay&theme=transparent&hide_border=true&title_color=829A78" alt="AgentPay repository statistics"/>

An authorization system separating probabilistic
AI reasoning from deterministic financial execution.

**1,000 simulation cases · 13 policy rules**

`FastAPI` `Node.js` `Redis` `PostgreSQL`

[Explore repository ↗](https://github.com/amanazads/AgentPay)

</td>
<td width="50%" valign="top">

<sub>02 — AGENTIC SYSTEMS</sub>

### ResolveAI

**Autonomous Customer Support**

<img width="100%" src="https://github-readme-stats.vercel.app/api/pin/?username=amanazads&repo=Resolve-AI&theme=transparent&hide_border=true&title_color=829A78" alt="ResolveAI repository statistics"/>

An intelligent support system routing requests
between retrieval, business tools and human escalation.

**Agent orchestration · Context-aware retrieval**

`LangGraph` `FastAPI` `FAISS` `Gemini`

[Explore repository ↗](https://github.com/amanazads/Resolve-AI)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>03 — AI RESEARCH</sub>

### IndicGuard

**Multilingual AI Safety Benchmark**

<img width="100%" src="https://github-readme-stats.vercel.app/api/pin/?username=amanazads&repo=IndicGuard&theme=transparent&hide_border=true&title_color=829A78" alt="IndicGuard repository statistics"/>

An adversarial evaluation benchmark for LLM
safety and compliance across four languages.

**160 scenarios · 4 languages**

`Python` `Gemini` `Qwen` `Evaluation`

[Explore repository ↗](https://github.com/amanazads/IndicGuard)

</td>
<td width="50%" valign="top">

<sub>04 — PRODUCT ENGINEERING</sub>

### FlashBites

**Real-Time Food Ordering Platform**

<img width="100%" src="https://github-readme-stats.vercel.app/api/pin/?username=amanazads&repo=flashbites.shop&theme=transparent&hide_border=true&title_color=829A78" alt="FlashBites repository statistics"/>

A cross-platform ordering system connecting
customers, restaurants and delivery workflows.

**Real-time events · Web and Android**

`React` `Node.js` `MongoDB` `Socket.io`

[Repository ↗](https://github.com/amanazads/flashbites.shop) ·
[Live site ↗](https://flashbites.shop)

</td>
</tr>
</table>

<br/>

<details>
<summary><b>AgentPay — Engineering case study</b></summary>

<br/>

**Problem**

LLMs can reason about purchases, but financial execution
requires deterministic authorization, verification and
protection against duplicate transactions.

**Architecture**

```mermaid
flowchart LR
    A[AI Agent] --> B[Policy Engine]
    B --> C{Risk Assessment}
    C -->|Approved| D[Execution]
    C -->|Review| E[Human Approval]
    E --> D
    D --> F[Verification]
    F --> G[Audit Trail]
```

**Implementation**

- Deterministic policy enforcement
- Explainable risk scoring from 0–100
- Prompt-injection protection
- Human approval workflows
- Redis-based idempotency
- Payment verification and audit logging
- 1,000-case simulation harness

</details>

<details>
<summary><b>ResolveAI — Engineering case study</b></summary>

<br/>

**Problem**

Customer support systems need to distinguish between
knowledge retrieval, actionable requests and cases
requiring human assistance.

**Architecture**

```mermaid
flowchart LR
    A[User Query] --> B[Intent Router]
    B --> C[RAG]
    B --> D[Business Tools]
    B --> E[Human Escalation]
    C --> F[Response]
    D --> F
    E --> F
```

**Implementation**

- LangGraph workflow orchestration
- FAISS vector retrieval
- MongoDB conversational memory
- Tool calling and intent routing
- Human escalation
- Evaluation and benchmarking

</details>

<details>
<summary><b>IndicGuard — Research case study</b></summary>

<br/>

**Problem**

LLM safety evaluations focused primarily on English
may overlook failures in multilingual environments.

**Implementation**

- 160 adversarial scenarios
- English, Hindi, Hinglish and Marathi
- Adversarial attack taxonomy
- Automated safety judging
- Cross-model comparison
- Held-out evaluation
- Compliance-focused testing

</details>

<details>
<summary><b>FlashBites — Engineering case study</b></summary>

<br/>

**Problem**

Food ordering systems require reliable communication
between customers, restaurants and delivery workflows.

**Implementation**

- Real-time order tracking
- REST API architecture
- Authentication and authorization
- Socket.io event communication
- Android application using Capacitor
- Production deployment

</details>

<br/>

[Browse all repositories ↗](https://github.com/amanazads?tab=repositories)

---

<sub>03 / ENGINEERING TOOLKIT</sub>

## Tools I work with.

<table width="100%">
<tr>
<td width="25%" valign="top">

**Languages**

</td>
<td>

<img src="https://skillicons.dev/icons?i=python,js,ts,java,cpp&theme=dark" height="42" alt="Programming languages"/>

</td>
</tr>
<tr>
<td valign="top">

**Frontend**

</td>
<td>

<img src="https://skillicons.dev/icons?i=react,redux,tailwind,html,css,vite&theme=dark" height="42" alt="Frontend tools"/>

</td>
</tr>
<tr>
<td valign="top">

**Backend**

</td>
<td>

<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi&theme=dark" height="42" alt="Backend tools"/>

`REST` · `WebSockets` · `JWT` · `Socket.io`

</td>
</tr>
<tr>
<td valign="top">

**Data**

</td>
<td>

<img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis&theme=dark" height="42" alt="Databases"/>

`FAISS` · `ChromaDB`

</td>
</tr>
<tr>
<td valign="top">

**Infrastructure**

</td>
<td>

<img src="https://skillicons.dev/icons?i=aws,gcp,docker,linux,git,github,githubactions,postman&theme=dark" height="42" alt="Infrastructure tools"/>

</td>
</tr>
<tr>
<td valign="top">

**Applied AI**

</td>
<td>

`LangGraph` `LangChain` `Gemini` `RAG`

`Agent Orchestration` `Tool Calling`

`LLM Evaluation` `Conversational Memory`

</td>
</tr>
</table>

---

<sub>04 / ENGINEERING PHILOSOPHY</sub>

## How I think about software.

```mermaid
flowchart LR
    A[Understand] --> B[Design]
    B --> C[Build]
    C --> D[Measure]
    D --> E[Improve]
    E --> A

    classDef node fill:#222822,stroke:#829a78,color:#ffffff
    class A,B,C,D,E node
```

<table width="100%">
<tr>
<td width="50%" valign="top">

**01. Reliability over complexity**

Design for failures, retries, recovery and predictable
system behavior.

**02. Evidence over assumptions**

Measure bottlenecks before optimizing.
Evaluate AI systems before trusting them.

</td>
<td width="50%" valign="top">

**03. Intelligence with boundaries**

Separate AI reasoning from critical execution.
Use explicit policies and human oversight.

**04. Product before technology**

Choose the architecture that solves the actual problem,
not the architecture that looks impressive.

</td>
</tr>
</table>

---

<sub>05 / GITHUB ACTIVITY</sub>

## A continuous work in progress.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=amanazads&bg_color=0d1117&color=a3b89b&line=829a78&point=d5e8cd&area=true&hide_border=true&custom_title=Contribution%20activity"/>
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=amanazads&bg_color=ffffff&color=465a40&line=64835b&point=344a30&area=true&hide_border=true&custom_title=Contribution%20activity"/>
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=amanazads&theme=github-compact&hide_border=true" alt="GitHub contribution activity"/>
</picture>

<table width="100%">
<tr>
<td width="50%" align="center">

<img width="100%" src="https://github-readme-stats.vercel.app/api?username=amanazads&show_icons=true&theme=transparent&hide_border=true&title_color=829A78&icon_color=829A78&hide_rank=true" alt="GitHub statistics"/>

</td>
<td width="50%" align="center">

<img width="100%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=amanazads&layout=compact&theme=transparent&hide_border=true&title_color=829A78&langs_count=6" alt="Repository language distribution"/>

</td>
</tr>
</table>

<details>
<summary><b>Repository activity and additional statistics</b></summary>

<br/>

| Project | Last updated commit | Stars |
|:---|:---|:---|
| [AgentPay](https://github.com/amanazads/AgentPay) | ![](https://img.shields.io/github/last-commit/amanazads/AgentPay?style=flat-square&color=829a78) | ![](https://img.shields.io/github/stars/amanazads/AgentPay?style=flat-square&color=829a78) |
| [ResolveAI](https://github.com/amanazads/Resolve-AI) | ![](https://img.shields.io/github/last-commit/amanazads/Resolve-AI?style=flat-square&color=829a78) | ![](https://img.shields.io/github/stars/amanazads/Resolve-AI?style=flat-square&color=829a78) |
| [IndicGuard](https://github.com/amanazads/IndicGuard) | ![](https://img.shields.io/github/last-commit/amanazads/IndicGuard?style=flat-square&color=829a78) | ![](https://img.shields.io/github/stars/amanazads/IndicGuard?style=flat-square&color=829a78) |
| [FlashBites](https://github.com/amanazads/flashbites.shop) | ![](https://img.shields.io/github/last-commit/amanazads/flashbites.shop?style=flat-square&color=829a78) | ![](https://img.shields.io/github/stars/amanazads/flashbites.shop?style=flat-square&color=829a78) |

<div align="center">

<img width="75%" src="https://streak-stats.demolab.com?user=amanazads&theme=transparent&hide_border=true&ring=829A78&fire=829A78&currStreakLabel=829A78" alt="GitHub contribution streak"/>

</div>

</details>

<sub>Public GitHub data. Automatically updated by the respective providers, subject to caching.</sub>

---

<sub>06 / BEYOND THE CODE</sub>

## Building with the community.

| Organization | Contribution |
|:---|:---|
| GirlScript Summer of Code 2024 | Project Administrator & Mentor |
| Open Source | Mentored 50+ contributors |
| Hacktoberfest 2024 | 10+ merged pull requests |
| Google Developer Groups | Android Lead |
| Zeitgeist — IIT Ropar | Campus Ambassador |
| E-Summit — IIT Indore | Community participation |

---

<sub>07 / CURRENT EXPLORATIONS</sub>

## Things I'm curious about.

```text
01   Production-ready autonomous agents
02   Distributed systems and backend reliability
03   Multilingual AI evaluation
04   Secure and deterministic tool execution
05   Real-time product architecture
06   Developer infrastructure and tooling
```

---

<sub>08 / CONTACT</sub>

## Let's build something meaningful.

I'm open to software engineering opportunities
where I can take ownership, solve challenging
problems and work with strong engineering teams.

**[amanazad.dev ↗](https://amanazad.dev)**

[LinkedIn](https://linkedin.com/in/amanazads) ·
[GitHub](https://github.com/amanazads) ·
[Email](mailto:azadaman1apl@gmail.com)

<br/>

<table width="100%">
<tr>
<td>

<sub>AMAN AZAD — ENGINEERING PORTFOLIO</sub>

</td>
<td align="right">

<sub>CONTINUOUSLY EVOLVING.</sub>

</td>
</tr>
</table>
