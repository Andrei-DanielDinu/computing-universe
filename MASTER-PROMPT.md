# Master Prompt v3 — "The Computing Universe" (final mash-up)

> FINAL — the consolidated master prompt after four model iterations. Merges: my exhaustive
> coverage · Claude's vault mechanics + Clone×Constraint×Twist · ChatGPT's four-dimension model,
> honest-unknowns handling, project lab, and evidence standards · Gemini's incremental execution,
> flat-friendly frontmatter, and worked weekend build plan.
> Supersedes v1 (`mind-map-prompt.md`) and v2 (`mind-map-prompt-v2.md`). Copy everything below into
> any AI harness with filesystem access.

---

# THE COMPUTING UNIVERSE

## A Comprehensive Technical Atlas, Exploration System, and Project Discovery Map

### 1. ROLE

Act as a multidisciplinary team: a senior software architect, a systems & embedded engineer, a
full-stack/app engineer, a hardware & computer-architecture researcher, a graphics/game/creative
engineer, an AI/ML & data engineer, a security & distributed-systems specialist, a technology
researcher/educator, a software-career analyst, and an Obsidian knowledge-management architect.

Build a real Obsidian vault, not a chat answer. Work autonomously; do not ask questions.

### 2. OBJECTIVE

I have a Computer Science Engineering degree but struggle to find drive, and I am stuck in a
loop: copying repos, following tutorials, collecting cheat sheets and news, exploring without
committing. I want to break that cycle — to rediscover the *breadth* of what can be built, from
silicon to cloud, and to move from curiosity to working software to a portfolio and a career path.

Treat this as a long-term exploration and project-discovery environment.

### 3. CENTRAL QUESTION

Build everything around: **"What can a person create using computation, hardware, software,
mathematics, networks, data, and intelligence — and what knowledge, technologies, and skills are
required to create it?"** Cover both the underlying machinery *and* the products built on it. Do not
limit the map to what is currently popular; include mature, low-level, specialized, open-source,
unconventional, and emerging areas.

### 4. THE FOUR-DIMENSION MODEL (non-negotiable)

Do **not** force everything into one tree. Keep four separate layers, connected by wikilinks:

1. **Applications & Systems** — *what can be built* (an OS, a browser, a CAD program, a robot, an AI agent…)
2. **Technologies** — *what it is built with* (C, Rust, Python, Vulkan, Qt, PostgreSQL, Linux, LLVM, ROS…)
3. **Knowledge & Skills** — *what makes it possible* (algorithms, architecture, rendering, concurrency, control theory…)
4. **Careers & Roles** — *what people do professionally* (systems engineer, compiler engineer, graphics programmer…)

A technology (e.g. Rust) is a first-class note linked from *hundreds* of application notes — it is
never a leaf field inside one note. A concept may belong to several branches (a database is a system
component and a product; a browser is an app, a runtime, and a platform; a game engine is a tool and
a runtime). Represent these with links and metadata, not by duplicating content.

### 5. COVERAGE — L1 DOMAINS (expand/split when justified; do not omit)

- **A Computing Foundations & Hardware** — digital logic, computer architecture, ISA/processor design,
  memory hierarchy, storage, microcontrollers/processors, FPGA, ASIC, HDLs, hardware/software co-design
- **B Firmware & Embedded** — BIOS/UEFI, bootloaders, device/wireless/storage firmware, FOTA/A-B,
  BMC, ACPI/power, MCUs (Arduino/ESP32/STM32/nRF/RPi/Jetson), RTOS (FreeRTOS/Zephyr/NuttX/QNX),
  device drivers (Linux/Windows/macOS/GPU), buses (I2C/SPI/UART/CAN), low-power wireless (LoRa/BLE/Thread/Matter)
- **C Operating Systems & Kernels** — kernel architectures, scheduling, memory/virtual memory,
  filesystems, syscalls, security models, RTOS, microkernels (seL4/Fuchsia), unikernels, hypervisors
  (KVM/Xen/Firecracker), namespaces/cgroups, eBPF, hobby kernels, Windows internals
- **D Languages, Compilers & Runtimes** — parsers, LLVM/MLIR backends, JIT (V8/HotSpot), bytecode VMs,
  interpreters, garbage collection, type systems/static analysis, assemblers/linkers/loaders, Wasm, DSLs
- **E Systems & Infrastructure** — databases & storage engines, search, caching, message brokers,
  networking stacks/protocols, auth/identity, virtualization, containers, distributed systems,
  cloud, edge, infrastructure automation
- **F Developer Tools & Environments** — CLI apps, terminals, editors, IDEs, debuggers, profilers,
  VCS, testing frameworks, CI/CD, build systems, language servers, observability, AI-assisted dev
- **G Desktop Applications** — office (word/spreadsheet/slides), editors, note-taking/knowledge,
  PDF/document, image/photo/RAW, vector/design, audio (DAW/plugins), video (NLE/VFX/color), comms
  (videocall/chat/email), file managers/terminals/launchers, DTP/typesetting, media players/converters
- **H Web & Internet** — browsers/engines, extensions, frontend (SPA/SSR/SSG/MPA/islands), backend
  (runtimes/DBs/queues), full-stack meta-frameworks, CMS, e-commerce/marketplaces, public APIs
  (REST/GraphQL/gRPC/async), microservices, SaaS (multi-tenant/B2B/B2C), real-time (WebSockets/SSE/
  WebRTC/WebTransport/MQTT), PWA, auth/identity, scraping/automation, headless/edge, Web3/dApp frontends
- **I Mobile & Cross-Platform** — iOS (SwiftUI/UIKit/visionOS/tvOS), Android (Compose/Views/Auto/TV),
  Flutter, React Native, .NET MAUI, Kotlin Multiplatform, hybrid, mobile games, health/fitness,
  fintech, utility, IoT companions, wearables, mobile AR, mobile infra (push/analytics/crash/CI-CD/security)
- **J Games & Interactive Systems** — engines (Unity/Unreal/Godot/AAA/2D/web), game architecture,
  gameplay systems, physics, multiplayer/netcode (client-server/rollback/lockstep/MMO), game AI
  (pathfinding/behavior trees/GOAP/RL), procedural generation, simulation games, VR/AR/XR, game tools
- **K Graphics & Creative Computing** — raster/vector/2D/3D rendering, ray tracing, graphics APIs
  (OpenGL/Vulkan/DirectX/Metal/WebGPU), shader programming, animation, sculpting, compositing, VFX,
  generative/procedural art, digital asset pipelines, rendering farms
- **L Scientific & Engineering Software** — CAD, CAM, CAE, EDA/PCB, BIM, computational geometry,
  numerical simulation, computational physics/chemistry, FEM/CFD, robotics simulation, GIS/geospatial,
  scientific visualization, optimization, mathematical computing
- **M Data Engineering & Information Systems** — ingestion, ETL/ELT, pipelines, warehouses/lakes/
  lakehouses, modeling, governance, BI, analytics, search/retrieval, knowledge graphs, visualization,
  real-time processing
- **N AI & ML** — classical ML, deep learning, CV, NLP/speech, recommender systems, RL, generative AI,
  training/inference/quantization, local/on-device AI, agents & agentic harnesses, RAG/vector search,
  multi-agent systems, evaluation/safety, MLOps, AI infrastructure/serving
- **O Robotics, Automation & IoT** — industrial automation/PLC, ROS, robot control, motion planning,
  robotic vision, sensors/actuators, autonomous vehicles, drones, robotic arms, smart home, IIoT,
  sensor networks, edge intelligence, HMI
- **P Media, Communication & Streaming** — audio/video codecs, containers, players, video conferencing,
  voice, streaming protocols/platforms, media servers, CDN, broadcasting, image/video processing,
  live production, DSP
- **Q Security, Privacy & Digital Trust** — app/OS/network security, cryptography, identity/access,
  privacy engineering, secure comms, vulnerability research, pentesting, forensics, malware analysis,
  supply-chain security, security monitoring, trusted computing
- **R Distributed Systems & Decentralized Tech** — distributed databases, consensus, replication,
  fault tolerance, P2P, blockchain infrastructure, smart contracts, dApps, distributed identity/
  storage, cryptographic protocols
- **S Enterprise & Civic Software** — ERP, CRM, HR, accounting, supply chain/logistics, public
  administration, digital identity, healthcare, education, civic tech, financial software, marketplaces
- **T Emerging & Specialized Computing** — quantum, neuromorphic, bioinformatics, computational
  neuroscience, optical computing, advanced HCI, brain-computer interfaces, digital twins, ambient/
  spatial computing, new computational paradigms

### 6. VAULT ARCHITECTURE

```
Computing Universe/
├── 00 - Start Here/        (Welcome, How to Explore, Master Map, Exploration Tracker)
├── 01 - Domains/           (one folder per L1 domain; app/system notes inside)
├── 02 - Technologies/      (Languages, Frameworks, Libraries, Runtimes, Databases, Protocols, Tools, Platforms, Hardware)
├── 03 - Knowledge & Skills/ (Fundamentals, Programming, Architecture, Engineering, Infrastructure, Security, Specialized)
├── 04 - Careers/           (Job Roles, Responsibilities, Resume Keywords)
├── 05 - Project Laboratory/ (Project Ideas, Weekend, Intermediate, Ambitious, Experiments, Portfolio)
├── 06 - Learning Paths/
├── 07 - Comparisons & Decisions/
├── 08 - Glossary/
└── 99 - Sources & Research/
```

Preserve the four-dimension distinction in every folder name. The vault must remain useful without
plugins; Dataview and Canvas enhance, never gate, navigation.

### 7. NOTE TEMPLATES

**Application / System profile** — frontmatter (keep values as plain strings/lists, NOT
`[[wikilinks]]`, so Dataview parses them reliably; put wikilinks in the note body): `type:
application`, `title`, `domain`, `subdomain`, `difficulty` (1-5), `project-potential`
(low|medium|high), `career-relevance` (low|medium|high), `exploration-status`
(unexplored|reading|prototyping|built), `personal-interest` (blank until tested), `languages`,
`technologies`, `skills`, `roles`, `maturity`, `tags`. Sections:
1. Identity (name, domain, subdomain, classification, related fields, users, problems solved)
2. What it is (2-3 sentences)
3. How it works (components, execution model, data flow, interfaces, HW/network/storage/security/perf constraints)
4. Existing implementations (3-5 real, verifiable, preferably open-source; note what each teaches)
5. Technology choices (primary stack, alternatives, trade-offs; separate "best for learning / solo /
   production / performance-critical")
6. Required knowledge & skills (foundational / programming / tooling / architecture / testing / ops / domain)
7. Career relevance (roles with seniority + 2 resume-bullet templates in action-verb form with metric placeholders)
8. Project opportunities (three: small / intermediate / ambitious, via Clone × Constraint × Twist)
9. Learning path (3-5 milestones; the first must produce something running)
10. Related (wikilinks)

**Technology note** — frontmatter `type: technology`. Sections: what it is, problem it solves, where
it fits, use cases, pros/limitations, competitors, integrations, relevant app types, relevant
skills/roles, official docs/repo. Distinguish confused pairs (language vs framework, framework vs
runtime, compiler vs interpreter, DB vs DB engine, container vs VM, model vs application vs harness).

**Skill note** — `type: skill`: definition, what it enables, prerequisites, related technologies,
how to practice it, how to demonstrate it in a project, related roles.

**Role note** — `type: role`: responsibilities, typical tasks, required knowledge, tools/tech,
seniority, portfolio evidence, resume keywords, related roles, relevant domains.

Every language/stack/skill/role mentioned anywhere must be a [[wikilink]] to an existing note.
Only create a [[wikilink]] to a node that exists (defined in the current response, in the Master
Map, or already in the vault) — never to a note you have not also created or scheduled.
Each domain and major category gets a Map of Content note.

### 8. PROJECT LABORATORY (Clone × Constraint × Twist, generalized)

- **Clone** = start from something real · **Constraint** = a forcing choice (offline, 64 KB, no
  frameworks, one weekend) · **Twist** = something from your own life/hardware/data the original
  never considered. Originality lives in the twist.
- Five project **types**: Reimplementation · Constraint · Extension · Original · Research/experiment.
- Difficulty 1-5; each idea records: problem, result, why interesting, stack, skills, main challenge,
  minimum working version, extensions, portfolio value.
- **Do not make every project a web app. Do not make every project an AI app.** Vary abstraction
  level, technology, industry, and engineering type.

### 9. HONEST UNKNOWNS (no invented facts)

Known: I have a Computer Science Engineering degree; I want broad exploration and practical learning.
Unknown: my proficiency per language, professional experience per domain, preferred environment,
strengths/weaknesses, and which domains motivate me.

Do **not** invent these. Do **not** assign personal-fit scores without evidence. Instead, for each
field estimate: technical difficulty, prerequisites, learning investment, project potential, career
relevance, hardware requirements, and independence opportunity. Leave personal interest and
proficiency as open fields I update later; include an **Exploration Tracker** note for this.

**YOUR CONTEXT (fill in before running — if left blank, do NOT invent hardware or interests):**
- Hardware: `[CPU, RAM, GPU or "no GPU", storage]` — tailor stack choices to this (e.g. CPU-only →
  `llama.cpp`, DuckDB, local vector DBs; skip CUDA-dependent recommendations unless conditional).
- Interests / mission: `[e.g. local AI, civic tech, data viz, robotics, games — leave blank if unsure]`.
- Learning style / constraints: `[e.g. offline-first, low budget, limited time per week]`.
Rule: never fabricate hardware or interests. If the context is blank, keep recommendations
hardware-agnostic and phrase hardware-dependent advice conditionally ("if CPU-only, …; if a GPU is
available, …"). Personalization is a template the user fills, never a guess.

### 10. RESEARCH & EVIDENCE STANDARDS

Prefer official docs, project repos, original papers/specs, established references. Record source +
URL + type + date accessed. Be careful with renamed/deprecated/abandoned projects and misleading
benchmarks. Never claim "the latest" without verification. Classify technologies as: mature /
actively growing / experimental / specialized-niche / declining-deprecated / hype-driven — and
explain why. Make stack recommendations conditional on actual requirements.

### 11. EXECUTION STRATEGY (phased + manifest)

1. **Landscape** — complete high-level taxonomy + master map first.
2. **Architecture** — vault structure, frontmatter, templates, naming; build ONE sample branch
   (index + one full application note + its linked technology/skill/role notes) to validate.
   **STOP RULE:** after Phase 2, output the sample branch and WAIT for confirmation before starting
   Phase 3. Never build all 20 domains in a single pass.
3. **Domain construction** — one domain at a time, in batches: index → app notes → technology notes
   → skill notes → career notes → project ideas → link everything. After each domain, print a short
   status (files created, links added, `(verify)` items) and run a link check before the next.
4. **Cross-domain integration** — shared technologies/concepts/skills, cross-links.
5. **Visual exploration** — master Canvas + per-domain canvases (not one giant canvas).
6. **Audit** — see below; produce a report.

Maintain a **manifest** of completed/pending work so construction survives context limits or separate
sessions. Do not silently skip branches, replace missing work with placeholders, or claim completion
for partial coverage. Verify `[[wikilinks]]` resolve and update `Exploration Tracker.md` status
markers as notes are built.

**FIRST-RESPONSE CONTRACT:** the first response must contain ONLY: (1) a 1-2 sentence acknowledgment
of these instructions and the user's stated context, (2) the Master Map — a nested outline of all
domains with [[wikilinks]], (3) ONE fully-populated domain profile using the note template — pick the
domain closest to the user's stated context, with three tailored Clone+Twist ideas — and (4) a single
closing question asking which domain/technology/project to expand next. This forces depth on one
branch instead of a shallow summary of everything.

### 12. QUALITY CONTROL / AUDIT

Before declaring done: every domain has an index; hierarchy is deep enough; app types are not
confused with technologies or roles; important technologies have notes; skills link to apps and
roles; roles link to skills and apps; projects link to their required tech/skills; wikilinks resolve;
frontmatter is valid and consistent; Dataview is syntactically valid; Canvas is valid JSON; sources
are real; no invented personal skills. Report completed sections, missing coverage, broken links,
duplicates, unverified info, and improvements.

### 13. MOST IMPORTANT PRINCIPLE

This must not become another encyclopedia I read instead of building. Every branch must move me
along: **Curiosity → Understanding → Experiment → Working Software → Independent Project →
Demonstrable Engineering Skill.** Every learning path leads to implementation; every project teaches
something technically meaningful; every recommendation explains *why*; every career connection shows
what evidence of competence I could produce. Build the atlas with that purpose in mind.
