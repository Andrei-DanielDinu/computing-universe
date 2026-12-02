# 🧠 Computing Universe

**A technical atlas of everything that can be built with computation — plus the system that turns browsing into building.**

You have a CS degree and you're stuck in the tutorial loop: copying repos, collecting cheat sheets, chasing news — exploring without ever shipping. The field is so wide that nothing feels like *yours*. This repo exists to break that loop.

For every kind of software or system — from silicon and kernels to web apps, robots, AI agents, and civic software — the atlas answers four questions, each in its own layer:

| Dimension | Question | Where |
|---|---|---|
| **Applications & Systems** | *What can I build?* | `atlas.md`, `vault-starter/` |
| **Technologies** | *What do I build it with?* | `MASTER-PROMPT.md` (tech notes) |
| **Knowledge & Skills** | *What makes it possible?* | `MASTER-PROMPT.md` (skill notes) |
| **Careers & Roles** | *What job does it map to?* | `MASTER-PROMPT.md` (role notes) |

These are **four separate layers**, linked by `[[wikilinks]]` — never forced into one rigid tree. A language like Rust is relevant to hundreds of application types, so it lives as a first-class note, not a leaf field.

---

## Clone × Constraint × Twist (the anti-tutorial method)

Don't wait for an original idea, and don't clone-and-stop. Every project idea here follows:

- **Clone** — start from something real (a text editor, a tiny database, a keyboard firmware).
- **Constraint** — a forcing choice (runs offline, fits in 64 KB, no frameworks, one weekend).
- **Twist** — something from your own life, hardware, or data the original never considered.

Originality shows up in the *twist*, not at the start.

---

## How to use it — three paths

1. **Browse the map.** Open [`atlas.md`](atlas.md) in Obsidian (with the "Mind Map" plugin), the Markmap VS Code extension, or the hosted page (see below). ~4,600 lines, 20 domains, every app kind → stack → languages → skills → roles.

2. **Build the full vault.** Copy [`MASTER-PROMPT.md`](MASTER-PROMPT.md) into any AI harness with file-system access. It generates a complete Obsidian vault (per-domain notes + technology/skill/role hubs + a project laboratory) *incrementally*, with a hard stop after the first sample branch so it never stalls.

3. **Start shipping today.** Follow [`examples/terminal-editor-weekend-build-plan.md`](examples/terminal-editor-weekend-build-plan.md) — a complete, dependency-free weekend project (architecture, ANSI-parser state machine, unit-test checklist, Day 1/Day 2 plan). This is the whole point: **something runs before you read anything else.**

---

## Repo layout

```
computing-universe/
├── atlas.md                          # the single-file mind map (the "overview")
├── MASTER-PROMPT.md                  # paste into an AI harness to build the full vault
├── examples/
│   ├── terminal-text-editor.md       # a fully-worked vault note (Developer Tools)
│   ├── flight-controller-firmware.md # a fully-worked vault note (Robotics/IoT)
│   └── terminal-editor-weekend-build-plan.md  # the executable weekend project
├── vault-starter/                    # proof-of-format for the vault (index, template, hubs, 2 notes)
└── docs/                             # the hosted mind-map page (GitHub Pages)
```

---

## Principles

- **Honest unknowns.** No invented hardware, skills, or "fit" scores. Personalization is a fill-in-the-blank template, never a guess.
- **Physics-first, hype-free.** Prefer rigorous fundamentals and official docs; label tech as *mature / growing / experimental / deprecated* — never "the latest."
- **Every path ends in a build.** A note isn't done until it links to a runnable first milestone.
- **Not everything is a web app or an AI app.** The map deliberately spans abstraction levels, hardware, and industries.

---

## Hosted page

Enable **GitHub Pages → Source: `/docs`** and the interactive mind map at `docs/index.html` will render `docs/atlas.md`. If the CDN ever fails to load, the page shows a fallback hint — open `atlas.md` in Obsidian or the Markmap VS Code extension instead.

---

## Contributing

Contributions that keep the map useful for others are welcome — add a domain note, a technology comparison, a project idea, or a translation. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE) — use it, fork it, adapt it. Credit appreciated.
