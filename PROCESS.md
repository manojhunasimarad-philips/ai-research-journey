# My Paper-Reading Process

**Version:** v0.3 · **Test case:** new topic *Federated Learning*, starting from the tool name "FLARE"
**How this file works:** we design one step at a time, run it on a real paper, then review it. Each step is written down only after it has been tested. Every change is logged in the changelog at the bottom.

---

## Step 0: Discovery (from a topic or a name to the right papers) · 30-45 min timebox

**Why this step exists:** in real life nobody hands you the PDF. You hear a topic ("federated learning") or a name ("FLARE") and have to find the right sources yourself, and decide *which to read first*. Reading a tool paper before you understand the field is like reading a car manual before you know what driving is.

**Golden rule:** keep a **search log**. Every query, every tool, what came back, and whether it helped. Researchers who write systematic reviews do this. It makes your search repeatable and shows you which tools actually work for you.

### 0.1 Write down your starting point (before any search)
- What do I already believe about the topic? (Even 3 keywords count.)
- What do I know about the name I heard?
- **Purpose:** why do I want this, and what should I be able to do at the end?

### 0.2 Disambiguate the name
Short names collide all the time in ML. Search the bare name first, then the name plus the topic. Record **every** different thing that name refers to. Only then fix on the right one.

### 0.3 Go from the tool to its primary source
For a software tool, the authors' own channels are the most reliable:
**official website / docs → GitHub repo → its README "Citation" or "Publications" section → the paper.**
The paper you find this way is the *canonical* one. A paper about the tool written by someone else is a secondary source.

### 0.4 Map the field before reading the tool paper
Find three kinds of papers about the topic:

| Kind | Why | How to find it |
|---|---|---|
| **Survey** (1-2) | Gives you the map: vocabulary, sub-problems, who's who | Google Scholar: `<topic> survey` or `<topic> open problems`, then look at the "Cited by" counts |
| **Seminal paper** (1) | The paper that started or named the field | Look at what *every* survey cites in its first paragraph. Follow the citations backwards. |
| **Target paper** (the tool) | The thing you actually came for | From 0.3 |

### 0.5 Decide the reading order
Write down which one you'll read first and why. (Hint: read the map before the territory.)

### 0.6 Get the files legally and log them
- Download from arXiv or the authors' pages (open access).
- Name each file `UNVERIFIED_<FirstAuthor>_<ShortTitle>.pdf` until Step 1 verifies its venue.
- Add a row per paper to the Library sheet (Status = To Read).

### Output
`papers/<track>/00_TOPIC_Discovery.md` (from `templates/step0_discovery.md`). Commit: `paper: <topic> step 0 discovery`

### Done when
- [ ] Starting point written *before* searching
- [ ] All meanings of the name listed, and the right one identified with evidence
- [ ] Canonical source for the tool found via its official channel
- [ ] 1-2 surveys, 1 seminal paper and the target paper identified
- [ ] Reading order decided, with a reason
- [ ] Search log filled in, with at least one "this didn't work" entry

---

## Step 1: Reconnaissance (before reading) · 15 min timebox

**Why this step exists:** experienced researchers rarely open a PDF cold. They first spend a few minutes on *context*: is this the right version, who cares about it, what is it next to, and how deeply should I read it? This decides how much time the paper deserves.

**The golden rule:** collect *metadata and context only*. **Do not read anyone else's summary** (Semantic Scholar TLDRs, AI summaries, blog posts) before your own Pass 1. If you do, you'll anchor on their interpretation, and your Pass 1 stops being a test of you.

### 1.1 Identify the paper from zero (the "venue detective")
Assume you know nothing. Collect **evidence**, strongest source last, and record each piece in the recon file's evidence table.

| # | Where to look | What it can tell you | How to read it |
|---|---|---|---|
| 1 | **The PDF itself**: page 1 header, footer, left margin, footnotes | arXiv stamp, conference/workshop name, copyright line, the style template | An arXiv stamp in the margin looks like `arXiv:XXXX.XXXXXvN [category] date`. A real venue usually prints its name in the header or footer, or says "Published as a conference paper at...". **No venue printed = no evidence of peer review yet.** |
| 2 | **The arXiv ID** | When it was *first* submitted | `YYMM.NNNNN`: the first 4 digits are year and month. `vN` is the version number. |
| 3 | **arXiv abstract page** (`arxiv.org/abs/<ID>`) | Submission history (all versions and dates), the **Comments** field, the **Journal-ref** field | Authors often write "Accepted at ..." in Comments. An empty Comments field is also information. |
| 4 | **Google Scholar**: search the exact title | The green line under the result (venue, year). "All N versions". "Cite" → BibTeX | In the BibTeX, `@inproceedings{... booktitle=}` = conference/workshop and `@article{... journal=}` = journal. `journal={arXiv preprint}` = not published. |
| 5 | **DBLP** (`dblp.org`): search the title | The authoritative computer-science bibliography | It lists each published version separately, with links. |
| 6 | **The venue's own site / OpenReview / the code repo's "Citation" section** | Final confirmation | A workshop's accepted-papers page, or the BibTeX the authors themselves recommend. |

**Decision rules**
- Two independent sources must agree before a venue counts as verified.
- Workshop ≠ main conference. Mark a workshop with `W` (e.g. `ICMLW`). Workshops are usually lighter peer review.
- If the paper appeared in several places, record all of them and use the most archival one (journal > main conference > workshop > arXiv) in the filename.
- If nothing is found, the venue is `arXiv`. That's a valid answer, and it means *not peer-reviewed*.
- **No final filename until the venue is verified.** Until then, use `UNVERIFIED_<Author>_<Title>`.

### 1.2 Context tools: which one answers which question

| Question | Best tool | What to look at |
|---|---|---|
| Is this the right/latest version? Where was it published? | **arXiv abstract page** | Version history (v1→v3: what changed?), the "Comments" field (venue), "Journal ref" |
| How much impact has it had? Who builds on it? | **Google Scholar** | "Cited by N". Open that list and skim the **titles** of about 10 citing papers. What do people cite it *for*? |
| How *meaningful* are the citations? | **Semantic Scholar** | "Highly influential citations" and citation intent (background / method / result). **Skip the TLDR.** |
| What papers are around it? | **Connected Papers** or **ResearchRabbit** | Graph view: prior works (left) and derivative works. Pick 2-3 neighbours. |
| Is there code, and is it alive? | **GitHub** | Stars, last commit, releases, docs. *For a systems paper the code is the real artifact.* |
| What does the literature say about a *question*? | **Consensus / Elicit** (AI) | Best for evidence questions ("does FL hurt accuracy on non-IID data?"). Not useful for understanding one specific paper. Use for discovery only, and log it. |

### Output
Fill in `templates/step1_recon.md` → save as `papers/<track>/<PaperName>_Recon.md` → commit:
`paper: <name> step 1 recon`

### Done when
- [ ] You know the exact version you're reading and its venue
- [ ] You can name 3 papers it builds on and 3 that build on it
- [ ] You've written a reading-depth decision and a time budget
- [ ] You stopped at 15 minutes

---

## Step 2: First Pass (triage)
_To be designed after Steps 0-1 have been tested._

## Step 3: Deep comprehension
_Not yet designed._

## Step 4: Reproduce / reviewer mode
_Not yet designed._

## Step 5: Consolidate (notes, flashcards, writing, commit)
_Not yet designed._

---

## Process changelog
| Version | Date | Change | Why (what I learned from which paper) |
|---|---|---|---|
| v0.1 | 2026-11-26 | Added Step 0: Reconnaissance | Wanted context before reading NVFlare cold |
| v0.3 | 2026-11-26 | Added **Step 0: Discovery** (topic/name → papers). Old Step 0 renumbered to Step 1 | **Found by me:** the process assumed I already had the PDF. Real research starts from a topic or a name. |
| v0.2 | 2026-11-26 | Added 0.1 "venue detective" evidence ladder and the UNVERIFIED filename rule | **Found by me:** the NVFlare files had been named with an assumed venue instead of one derived from evidence. The process must work from zero knowledge. |
