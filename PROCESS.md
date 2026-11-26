# My Paper-Reading Process

**Version:** v0.2 · **Test paper:** NVFlare (2210.13291)
**How this file works:** we design one step at a time, run it on a real paper, then review it. Each step is written down only after it has been tested. Every change is logged in the changelog at the bottom.

---

## Step 0: Reconnaissance (before reading) · 15 min timebox

**Why this step exists:** experienced researchers rarely open a PDF cold. They first spend a few minutes on *context*: is this the right version, who cares about it, what is it next to, and how deeply should I read it? This decides how much time the paper deserves.

**The golden rule:** collect *metadata and context only*. **Do not read anyone else's summary** (Semantic Scholar TLDRs, AI summaries, blog posts) before your own Pass 1. If you do, you'll anchor on their interpretation, and your Pass 1 stops being a test of you.

### 0.1 Identify the paper from zero (the "venue detective")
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

### 0.2 Context tools: which one answers which question

| Question | Best tool | What to look at |
|---|---|---|
| Is this the right/latest version? Where was it published? | **arXiv abstract page** | Version history (v1→v3: what changed?), the "Comments" field (venue), "Journal ref" |
| How much impact has it had? Who builds on it? | **Google Scholar** | "Cited by N". Open that list and skim the **titles** of about 10 citing papers. What do people cite it *for*? |
| How *meaningful* are the citations? | **Semantic Scholar** | "Highly influential citations" and citation intent (background / method / result). **Skip the TLDR.** |
| What papers are around it? | **Connected Papers** or **ResearchRabbit** | Graph view: prior works (left) and derivative works. Pick 2-3 neighbours. |
| Is there code, and is it alive? | **GitHub** | Stars, last commit, releases, docs. *For a systems paper the code is the real artifact.* |
| What does the literature say about a *question*? | **Consensus / Elicit** (AI) | Best for evidence questions ("does FL hurt accuracy on non-IID data?"). Not useful for understanding one specific paper. Use for discovery only, and log it. |

### Output
Fill in `templates/step0_recon.md` → save as `papers/<track>/<PaperName>_Recon.md` → commit:
`paper: <name> step 0 recon`

### Done when
- [ ] You know the exact version you're reading and its venue
- [ ] You can name 3 papers it builds on and 3 that build on it
- [ ] You've written a reading-depth decision and a time budget
- [ ] You stopped at 15 minutes

---

## Step 1: First Pass (triage)
_To be designed after Step 0 has been tested on NVFlare._

## Step 2: Deep comprehension
_Not yet designed._

## Step 3: Reproduce / reviewer mode
_Not yet designed._

## Step 4: Consolidate (notes, flashcards, writing, commit)
_Not yet designed._

---

## Process changelog
| Version | Date | Change | Why (what I learned from which paper) |
|---|---|---|---|
| v0.1 | 2026-11-26 | Added Step 0: Reconnaissance | Wanted context before reading NVFlare cold |
| v0.2 | 2026-11-26 | Added 0.1 "venue detective" evidence ladder and the UNVERIFIED filename rule | **Found by me:** the NVFlare files had been named with an assumed venue instead of one derived from evidence. The process must work from zero knowledge. |
