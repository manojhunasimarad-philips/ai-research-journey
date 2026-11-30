# AI Research Journey

> A public log of how I'm training myself to read, reproduce, and extend AI/ML research, with the goal of joining an industry AI R&D team.

**Current focus:** Federated Learning (Track 01, started 2026-11-26)
**Commitment:** 20+ hours/week
**Rule:** Everything here is written in my own words. AI assistance is tracked, and the goal is to need less of it every month.

---

## Progress

| Track | Topic | Papers read | Reproductions | Writing | Status |
|---|---|---|---|---|---|
| 01 | Federated Learning | 0 / 20 | 0 / 4 | 0 / 3 | In progress |
| 02 | _TBD_ | | | | |

_Update this table every Sunday during the weekly review._

## Independence metric

| Month | Questions logged | Self-resolved % | Papers read without AI |
|---|---|---|---|
| 2026-11 | | | |

_Source: the `Dependency` sheet in my reading tracker (Research_Reading_System.xlsx)._

---

## How this repo is organised

```
ai-research-journey/
├── README.md              <- you are here: progress dashboard
├── PROCESS.md             <- MY reading process, versioned and improved paper by paper
├── AI_TOOLKIT.md           <- which AI features I use, and when I earned them
├── METHODS.md             <- the researcher playbook (Ng, Karpathy, Keshav, Hamming, ...)
├── ROADMAP.md             <- 12-week Federated Learning plan
├── papers/
│   └── federated-learning/  <- one notes file per paper (YEAR_VENUE_Author_Title_Notes.md)
├── implementations/       <- from-scratch reproductions (my code, not copied)
├── writing/               <- blog posts / explainers (learning in public)
├── flashcards/            <- Anki-importable CSV decks
├── journal/               <- weekly logs: YYYY-Www.md
├── templates/             <- paper notes, weekly review, reproduction report
└── docs/                  <- setup notes (how to push to GitHub)
```

## Workflow (one paper)

The current, tested version lives in [PROCESS.md](PROCESS.md). Summary:

0. Step 0 Discovery (30-45 min): topic or name → disambiguate → official source → survey + seminal + target → reading order.
1. Step 1 Recon (15 min): identify the paper from evidence (venue detective), then impact, impact, neighbours, then decide how deep to read.

1. Pass 1 (20 min): triage, then log it in the tracker.
2. Pass 2 (1-2 h): comprehension, then write `papers/<track>/<name>_Notes.md`.
3. Pass 3 / Reproduce: implement the core idea, then put the code in `implementations/`.
4. Teach it: write a post in `writing/` and add flashcards to `flashcards/`.
5. Commit with a message like `paper: FedAvg pass 2 notes`.

See [METHODS.md](METHODS.md) for why each step exists.

## Commit message conventions

| Prefix | Use |
|---|---|
| `paper:` | reading notes |
| `impl:` | implementation code |
| `write:` | blog / explainer |
| `cards:` | flashcards |
| `journal:` | weekly log |
| `meta:` | repo structure, README, roadmap |

---

_Paper PDFs are not stored here (copyright). Each notes file links to the arXiv / venue page._
