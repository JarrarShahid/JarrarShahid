&#x20;\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=venom&height=230&color=0:0f172a,50:312e81,100:06b6d4&text=JARRAR%20SHAHID&fontColor=ffffff&fontSize=55&fontAlignY=45&animation=fadeIn&stroke=06b6d4&strokeWidth=1](https://capsule-render.vercel.app/api?type=venom\&height=230\&color=0:0f172a,50:312e81,100:06b6d4\&text=JARRAR%20SHAHID\&fontColor=ffffff\&fontSize=55\&fontAlignY=45\&animation=fadeIn\&stroke=06b6d4\&strokeWidth=1)" width="100%" />

\<a href="[https://readme-typing-svg.demolab.com](https://readme-typing-svg.demolab.com)">
\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=750&lines=AI+%26+Backend+Engineer;Building+Systems%2C+Not+Just+Prototypes;Agentic+AI+%7C+LLM+Infrastructure;Multi-Agent+Systems+%7C+Real-Time+AI;Python+%7C+FastAPI+%7C+Cloud+Engineering](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=600\&size=19\&duration=3000\&pause=1000\&color=38BDF8\&center=true\&vCenter=true\&width=750\&lines=AI+%26+Backend+Engineer;Building+Systems%2C+Not+Just+Prototypes;Agentic+AI+%7C+LLM+Infrastructure;Multi-Agent+Systems+%7C+Real-Time+AI;Python+%7C+FastAPI+%7C+Cloud+Engineering)" alt="Typing SVG" />
\</a>

\<br/>

\<a href="[https://github.com/JarrarShahid](https://github.com/JarrarShahid)">
\<img src="[https://komarev.com/ghpvc/?username=JarrarShahid&label=VISITORS&color=0891b2&style=for-the-badge](https://komarev.com/ghpvc/?username=JarrarShahid\&label=VISITORS\&color=0891b2\&style=for-the-badge)" />
\</a>
\<a href="[https://github.com/JarrarShahid?tab=followers](https://github.com/JarrarShahid?tab=followers)">
\<img src="[https://img.shields.io/github/followers/JarrarShahid?label=FOLLOWERS&style=for-the-badge&color=312e81&logo=github](https://img.shields.io/github/followers/JarrarShahid?label=FOLLOWERS\&style=for-the-badge\&color=312e81\&logo=github)" />
\</a>

\<br/>\<br/>

**AI-Focused Backend Engineer · Karachi, Pakistan**

[Portfolio](https://jarrarshahid.netlify.app) · [LinkedIn](https://www.linkedin.com/in/jarrar-shahid-873503307/) · [Email](mailto\:jarrarshahid@gmail.com)

\</div>

---

## 👋 Hey, I'm Jarrar!

I build AI-powered systems that have to work outside a notebook.

My work revolves around **LLM infrastructure, agentic architectures, backend engineering, and real-time AI systems**. From optimizing self-hosted inference to building multi-agent platforms that investigate infrastructure failures, I enjoy taking complicated engineering problems and turning them into working systems.

I'm particularly interested in the engineering behind AI products: how models are served, how agents coordinate, how information flows, and what happens when things inevitably go wrong.

**Here's a look at what I've been building.**

---

## 🚀 Things I've been building

### 🔭 Watchman — Making infrastructure investigate itself

What if monitoring didn't stop at telling you something broke, but actually investigated why?

That's the idea behind Watchman, a multi-agent infrastructure monitoring and root-cause analysis platform.

I designed its core architecture around specialized agents:

- **Watchman Agent:** Collects infrastructure telemetry and identifies suspicious conditions.
- **Investigation Agent:** Gathers supporting evidence and explores potential causes.
- **Root Cause Analysis Agent:** Evaluates candidate explanations and potential fixes.
- **Orchestrator:** Maintains global system state and coordinates the investigation lifecycle.

The interesting part isn't simply having multiple agents. It's building a system where telemetry, evidence, investigation and validated findings become part of a continuous learning loop.

**Some engineering results:**

| Metric                    | Result                             |
| :------------------------ | :--------------------------------- |
| Host outage notification  | \~40 seconds                       |
| Alert delivery p95        | \~44 seconds                       |
| Test coverage             | 12 test-stack runs                 |
| False-positive protection | Two-look server-clock confirmation |

Also implemented clock-jump protection, delivery-stall suppression, and read-time outage correlation without introducing persistent state mutations.

**Built with:** Python · Multi-Agent Systems · LLMs · Infrastructure Monitoring · Cloud Engineering

---

### 🎮 Emersys — Giving AI a sense of timing

Generating commentary is one problem. Knowing *when not to speak* is another.

Emersys is a real-time AI commentary system that interprets live game-state events and turns them into contextual commentary and synthesized audio.

I designed its priority-driven director engine to make three decisions:

- **Speak:** Deliver an event immediately.
- **Defer:** Hold an event while something more important is happening.
- **Stay silent:** Suppress events that don't deserve commentary.

The system has to handle incoming event bursts, interruptions and competing priorities without producing chaotic commentary.

**Engineering highlights:**

- Tested sustained event processing at approximately **20 events/second**.
- Completed a **6-hour live-pilot test** in a client facility.
- Tested Nemotron-based processing on an 8-core CPU and NVIDIA RTX 5090 (32 GB).
- Integrated real-time player statistics and in-game data feeds.

**Built with:** Python · Nemotron · LLMs · Real-Time Event Processing · Audio Synthesis

---

### 🔊 Offline Speech Intelligence — AI without the cloud

Not every AI system can depend on an external API.

I worked on an air-gapped speech-intelligence platform designed for a secured environment, where data must remain inside the deployment infrastructure.

The system brings together:

- Local Whisper large-v3 transcription.
- Speech translation and speaker diarization.
- Historical call retrieval through a RAG pipeline.
- Suspicious-word detection and automated analysis.
- Local inference without external API dependencies.

The engineering challenge here was bringing multiple AI capabilities together while respecting the constraints of an offline environment.

**Built with:** Python · Whisper · RAG · Chroma · PostgreSQL · Local Inference

---

### 📄 Document Intelligence & AI Automation

I also build systems that turn unstructured information into useful outputs.

Some of the backend automation systems I've worked on include:

- **Document Intelligence:** Extracting structured information from printed and handwritten documents using fine-tuned models.
- **Outbound Calling:** Automating calls and extracting actionable information after conversations.
- **Presentation Generation:** Turning uploaded files or live data sources into complete slide decks.

The common theme is connecting AI capabilities to actual business workflows rather than leaving them as isolated model demonstrations.

**Built with:** Python · FastAPI · Vision Models · LLMs · Automation

---

### ⚡ RAG Engineering — From retrieval to relevance

During my time at Codesy Consulting, I worked on candidate discovery and resume-matching systems.

A particularly interesting challenge was improving retrieval performance without sacrificing relevance.

Some results:

- Reduced query latency from **40 seconds to 15 seconds (62% improvement)** through vector database migration and custom SQL optimization.
- Processed **1,000+ candidate profiles** through resume parsing and matching workflows.
- Introduced five structured filtering criteria into retrieval.
- Achieved **95% reported matching accuracy**, based on client feedback and manual spot checks.

**Built with:** Python · RAG · Vector Databases · SQL · PostgreSQL

---

## 🧰 My engineering toolkit

I don't try to use every tool in existence. I prefer understanding the systems I'm building and choosing the right technology for the job.

**Languages**

\<p>
\<img src="[https://skillicons.dev/icons?i=python,js,ts,java,php,dart&theme=dark](https://skillicons.dev/icons?i=python,js,ts,java,php,dart\&theme=dark)" />
\</p>

**Backend & APIs**

\<p>
\<img src="[https://skillicons.dev/icons?i=fastapi,nodejs,nestjs,express,laravel&theme=dark](https://skillicons.dev/icons?i=fastapi,nodejs,nestjs,express,laravel\&theme=dark)" />
\</p>

**AI & LLM Engineering**

\<p> \<img src="[https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge\&logo=openai\&logoColor=white)"/> \<img src="[https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge\&logo=langchain\&logoColor=white)"/> \<img src="[https://img.shields.io/badge/LangGraph-2563EB?style=for-the-badge&logo=langgraph&logoColor=white](https://img.shields.io/badge/LangGraph-2563EB?style=for-the-badge\&logo=langgraph\&logoColor=white)"/> \<img src="[https://img.shields.io/badge/RAG-0891B2?style=for-the-badge](https://img.shields.io/badge/RAG-0891B2?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/Whisper-74AA9C?style=for-the-badge&logo=openai&logoColor=white](https://img.shields.io/badge/Whisper-74AA9C?style=for-the-badge\&logo=openai\&logoColor=white)"/> \<img src="[https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white](https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge\&logo=elevenlabs\&logoColor=white)"/> \</p>

**Databases & Infrastructure**

\<p> \<img src="[https://skillicons.dev/icons?i=postgres,mysql,redis,sqlite,supabase&theme=dark](https://skillicons.dev/icons?i=postgres,mysql,redis,sqlite,supabase\&theme=dark)"/> \<img src="[https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge\&logo=clickhouse\&logoColor=black)"/> \<img src="[https://img.shields.io/badge/ChromaDB-5B21B6?style=for-the-badge](https://img.shields.io/badge/ChromaDB-5B21B6?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/pgvector-336791?style=for-the-badge](https://img.shields.io/badge/pgvector-336791?style=for-the-badge)"/> \</p>

**Cloud & Developer Tools**

\<p>
\<img src="[https://skillicons.dev/icons?i=aws,gcp,linux,docker,git,github,postman&theme=dark](https://skillicons.dev/icons?i=aws,gcp,linux,docker,git,github,postman\&theme=dark)"/>
\</p>

---

## 💼 Where I've worked

| Role                               | Organization      | Period              |
| :--------------------------------- | :---------------- | :------------------ |
| AI & Backend Developer             | Virtuosoft        | Dec 2025 – Present  |
| AI Engineer (Part-Time / Contract) | Emersys           | Aug 2026 – Present  |
| Trainee Software Engineer          | Codesy Consulting | Aug 2025 – Oct 2025 |
| Software Engineering Intern        | Codesy Consulting | May 2025 – Jul 2025 |

---

## 🎓 A little about my background

Currently pursuing a **Bachelor of Software Engineering at the University of Karachi (UBIT)**, expected December 2027.

**Certifications**

- Python Developer — DataCamp
- Associate Python Developer — DataCamp

---

## 📈 My GitHub activity

I like building things, experimenting with new ideas, and occasionally going down engineering rabbit holes.

\<div align="center">

\<picture>
&#x20; \<source media="(prefers-color-scheme: dark)" srcset="[https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake-dark.svg](https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake-dark.svg)" />
&#x20; \<source media="(prefers-color-scheme: light)" srcset="[https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake.svg](https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake.svg)" />
&#x20; \<img alt="GitHub contribution snake animation" src="[https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake.svg](https://raw.githubusercontent.com/JarrarShahid/JarrarShahid/output/github-contribution-grid-snake.svg)" width="100%" />
\</picture>

\<br/>

\<a href="[https://github.com/JarrarShahid?tab=repositories](https://github.com/JarrarShahid?tab=repositories)">
\<img src="[https://img.shields.io/badge/EXPLORE_MY_REPOSITORIES-312e81?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/EXPLORE_MY_REPOSITORIES-312e81?style=for-the-badge\&logo=github\&logoColor=white)"/>
\</a>

\</div>

---

## 🤝 Let's talk engineering!

Have an interesting AI problem, a backend architecture challenge, or an idea that needs to be turned into an actual product?

I'd love to hear about it.

\<div align="center">

\<a href="mailto\:jarrarshahid\@gmail.com"> \<img src="[https://img.shields.io/badge/EMAIL_ME-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/EMAIL_ME-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)"/> \</a> \<a href="[https://www.linkedin.com/in/jarrar-shahid-873503307/](https://www.linkedin.com/in/jarrar-shahid-873503307/)"> \<img src="[https://img.shields.io/badge/CONNECT_ON_LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/CONNECT_ON_LINKEDIN-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)"/> \</a> \<a href="[https://jarrarshahid.netlify.app](https://jarrarshahid.netlify.app)"> \<img src="[https://img.shields.io/badge/EXPLORE_MY_PORTFOLIO-06B6D4?style=for-the-badge&logo=googlechrome&logoColor=white](https://img.shields.io/badge/EXPLORE_MY_PORTFOLIO-06B6D4?style=for-the-badge\&logo=googlechrome\&logoColor=white)"/> \</a>

\<br/>\<br/>

**Thanks for stopping by!**

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:312e81,100:06b6d4&height=120&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:0f172a,50:312e81,100:06b6d4\&height=120\&section=footer)" width="100%"/>

\</div>
