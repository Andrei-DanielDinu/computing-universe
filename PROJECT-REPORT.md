# Project Report — The Computing Universe

*A technical atlas of everything that can be built with computation, plus the system that turns browsing into building.*

**Status:** design complete · ready to publish · execution (vault generation + first build) not yet started
**Date:** December 2026

---

## 1. The brief

The user holds a Computer Science Engineering degree but is stuck in a creative freeze: copying
repos, running tutorials, collecting cheat sheets, and chasing tech news without ever shipping
something of their own. They asked for:

1. A mind map of **the entire universe of software and applications** — silicon to cloud.
2. Each app kind mapped to **best-fit stack, languages, skills, and relevant job roles** (for a resume).
3. Help **picking projects** and **breaking the tutorial loop**.
4. Eventually, something **publishable and useful for anyone in the same position**.

---

## 2. What was built

**The published repo — [`computing-universe/`](../):**

| File | What it is |
|---|---|
| `README.md` | The landing page: the four-dimension model, Clone×Constraint×Twist, three usage paths |
| `atlas.md` | The **single-file mind map** — ~4,600 lines, ~260 KB, 10 top-level branches |
| `MASTER-PROMPT.md` | The **final consolidated prompt** (13 sections, 20 domains) — paste into any AI harness to build the full vault |
| `examples/` | Two fully-worked vault notes (terminal editor, flight controller) + one **executable weekend build plan** |
| `vault-starter/` | Proof-of-format: index, note template, Roles hub (Dataview), 2 sample notes |
| `docs/index.html` | A GitHub Pages viewer that renders `atlas.md` as an interactive mind map |
| `LICENSE` · `CONTRIBUTING.md` · `.gitignore` | Repo hygiene |

**The working area — [`mindmap/`](../mindmap/):** the 8 raw iterations, the v1/v2 prompt drafts,
and the generation scripts/scratch.

---

## 3. How it was built

### Phase 1 — The atlas (multi-agent fan-out)
The lead agent produced its own "cross-cutting/meta" iteration, then spawned **7 domain subagents in
parallel**, each producing a deep, independent iteration:

| Agent | Domain |
|---|---|
| `sys-low` | Systems & Low-level (BIOS→kernel→drivers→embedded→robotics→IoT) |
| `desktop-native` | Desktop & native (office, editors, CAD/EDA, DAWs, video/VFX) |
| `web-internet` | Web & internet (browsers, frontend/backend, e-commerce, APIs, SaaS) |
| `mobile` | Mobile (iOS/Android/cross-platform, fintech, wearables, AR) |
| `games` | Games & real-time (engines, graphics/GPU, physics, netcode, AI) |
| `data-ai` | Data, AI & ML (data engineering, DBs, ML/DL, LLMs, agents, MLOps) |
| `cloud-emerging` | Cloud, DevOps & emerging (cloud, K8s, security, blockchain, quantum) |
| `lead` (root) | Craft & Meta (dev tools, automation, testing, docs, OSS) + career map + decision lens |

All eight were merged into the single `atlas.md`, with every concrete app kind annotated with
`stack / langs / skills / roles`.

### Phase 2 — The model mash-up (5 external iterations)
The user fed four other models' takes; the lead merged each one's best ideas and rejected its flaws:

| Iteration | Contribution kept | Rejected |
|---|---|---|
| **Me (lead)** | Exhaustive leaf-level coverage; the atlas | — |
| **Claude** | Vault mechanics, Dataview/Canvas, resume bullets, **Clone×Constraint×Twist** | — |
| **ChatGPT** | **Four-dimension separation**, honest unknowns, project lab, evidence standards, phased execution | (none) |
| **Gemini** | Incremental execution + stop rule, **flat-friendly frontmatter**, a code-level weekend build plan | — |
| **Qwen** | First-response contract, wikilink hygiene, physics-first framing | **Fabricated the user's hardware & interests** — replaced with an honest fill-in template |

### Phase 3 — Career research (fact-checked)
Web research confirmed the 2026 market splits into three tiers: **AI/ML + MLOps + platform + security
(surging, scarce)** · **robotics/embedded + edge AI (growing, specialized)** · **general web dev
(saturated, −60%+ postings since 2020)**.

### Phase 4 — GitHub packaging
All artifacts were reorganized into a clean, self-documenting repo with a README landing page,
MIT license, contribution guide, and a CDN-based GitHub Pages viewer.

---

## 4. Key design decisions

1. **Four dimensions, not one tree.** Applications / Technologies / Skills / Careers are separate
   layers connected by wikilinks — a language isn't a leaf field, it's a first-class note.
2. **Clone × Constraint × Twist.** The anti-tutorial method: start from something real, add a forcing
   constraint, and find originality in the twist.
3. **Honest unknowns.** No invented hardware, skills, or "fit" scores; personalization is a
   fill-in-the-blank template, never a guess.
4. **Physics-first, hype-free.** Maturity labels instead of "the latest"; official docs over buzzwords.
5. **Every path ends in a build.** A note isn't complete without a runnable first milestone.
6. **Incremental, bounded execution.** Stop-after-Phase-2 rule and a first-response contract so the
   harness never stalls or produces a shallow summary.

---

## 5. Current state

**Done:** the atlas, the final master prompt, the note format, the worked examples, the weekend build
plan, the career research, and the publishable repo.

**Still open (deliberately):**
- The full Obsidian vault is **not yet generated** (the prompt is ready to do it, one domain at a time).
- The user's **first project is not yet chosen** (three candidates: applied-AI/MLOps · ROS2 + edge AI · the `minied` weekend editor).

---

## 6. Next steps

1. Publish the repo to GitHub and enable Pages from `/docs`.
2. Pick the first project (recommendation: `minied` editor first — fastest loop-breaker at 2 h/day).
3. Generate the vault one domain at a time using `MASTER-PROMPT.md`.
