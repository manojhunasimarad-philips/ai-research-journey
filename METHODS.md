# The Researcher Playbook

How well-known researchers and educators say they learn, and how each idea becomes a concrete habit in this repo.

> **Note on sources.** These are paraphrases of publicly shared advice, not exact quotes. Go to the originals (listed under each person) and read or watch them yourself. Checking a primary source is itself a research habit. As you find better details, add them to this file in your own words.

---

## 1. S. Keshav: the Three-Pass Method
**Source:** S. Keshav, *"How to Read a Paper,"* ACM SIGCOMM Computer Communication Review, 2007 (2 pages, free online; read it first).

**The idea.** Never read a paper start to finish in one go. Read it in three passes of increasing depth:

| Pass | Time | What you read | You should be able to... |
|---|---|---|---|
| 1 | 5-20 min | Title, abstract, intro, headings, conclusion, glance at the figures | Answer the "5 Cs": Category, Context, Correctness, Contributions, Clarity |
| 2 | ~1 h | The full body, skipping proofs. Study the figures carefully | Summarise the main thrust, with evidence, to someone else |
| 3 | 1-5 h | Everything. "Virtually re-implement" the paper | Rebuild the paper from memory and spot its hidden assumptions and failures |

**In this repo:** the `Pass1_Triage` sheet records the 5 Cs. The notes template has a section for each pass.

---

## 2. Andrew Ng: Read in Volume, Re-derive, Re-implement
**Source:** Stanford CS230 (2019), the lecture on career advice and reading research papers (on YouTube).

**The idea, as he describes it:**
- **Compile a list of papers on a topic and skim many of them in parallel.** Go deep only on the ones that turn out to matter. Don't finish paper 1 before you open paper 2.
- **Volume gives depth.** By his rough estimate, 5-20 papers give a working understanding of an area and 50-100 give a very good one.
- **Several passes:** title, abstract, figures → intro, conclusion, figures, and skim the rest → read it all but skip the maths → read it all, skipping only what still doesn't make sense.
- **Questions to ask of every paper:** What were the authors trying to accomplish? What are the key elements of the approach? What can I use myself? Which references should I follow up?
- **Re-derive the maths from scratch** on blank paper. Re-implement the algorithm. That's what turns reading into understanding.
- **A steady habit beats bursts.** Reading a couple of papers a week, every week, for a long time compounds.

**In this repo:** each track in `ROADMAP.md` has a list of about 20 papers. The notes template includes Ng's four questions. Any equation you couldn't re-derive gets a row in the `Question_Log`.

---

## 3. Andrej Karpathy: Build It from Scratch
**Sources:** the *"Neural Networks: Zero to Hero"* YouTube series. The `micrograd`, `minGPT` and `nanoGPT` repos. The blog post *"A Recipe for Training Neural Networks"* (2019). His widely shared post on how to become an expert at something.

**The idea:**
- **You don't understand it until you've built it.** He writes tiny, readable versions of big ideas (an autograd engine in about 100 lines, a GPT in a few hundred).
- **Go deep on concrete projects and learn on demand.** Pick a project, finish it, and learn whatever it needs as it comes up. Don't study bottom-up and breadth-first "just in case".
- **Teach and summarise everything in your own words.**
- **Compare yourself only to your past self.**
- **The training recipe:** become one with the data, start with a dumb baseline, overfit a single batch, then add complexity one piece at a time and verify each step.

**In this repo:** the `implementations/` folder holds your own code, never copied. Each track ends in a reproduction. The weekly journal compares this week's you with last week's.

---

## 4. Andy Stapleton: Read Strategically, Not Linearly
**Source:** Andy Stapleton's YouTube channel (a former academic who now makes videos on research skills, reading papers, and academic tools).

**Recurring advice on his channel** (watch his paper-reading videos and refine this section yourself):
- **Don't read a paper like a novel.** Read it out of order: abstract, conclusion, figures first, then decide.
- **Read with a question in mind.** Know why you're opening the paper before you open it.
- **Use tools for discovery and organisation.** Reference managers and AI literature-search tools help you find papers, but you still do the thinking.

**In this repo:** the Library sheet has a "Why I'm reading it" column, so you never open a paper without a purpose. AI tools are allowed for *finding* papers. Using AI to *understand* them is logged in the `Question_Log`.

> **Your task:** watch two of his videos on reading papers. Replace these bullets with the specific techniques he gives, in your own words, and note the video titles.

---

## 5. Richard Hamming: Work on Important Problems
**Source:** Richard Hamming, *"You and Your Research"* (1986 talk at Bell Labs; the transcript is free online).

**The idea:**
- **Keep a list of the important problems in your field** and ask yourself regularly why you aren't working on them.
- **Set aside regular "great thoughts" time** to think about big questions instead of urgent tasks.
- **Keep the door open.** People who interact with others work on more relevant problems.
- **Knowledge compounds,** like interest. Small daily differences become huge over years.

**In this repo:** `ROADMAP.md` has an **Open Problems** list for each track. You add to it as you read. The weekly review includes 30 minutes of "Hamming time".

---

## 6. Richard Feynman: Explain It Simply
**The idea:** if you can't explain something in plain language, you don't understand it yet. Explain the concept to an imaginary beginner. Wherever you stumble or reach for jargon, there's a gap. Go back to the source and simplify again.

**In this repo:** each paper's notes include a Feynman box: explain it to a beginner, then to an engineer, then to a university student.

---

## 7. Michael Nielsen: Spaced Repetition for Research
**Source:** Michael Nielsen, *"Augmenting Long-term Memory"* (2018 essay).

**The idea:** Nielsen used Anki (a spaced-repetition flashcard app) to absorb papers in a field that was new to him. He made many small, atomic cards and reviewed them a few minutes a day. Remembering the basics frees your mind to think about the hard parts.

**In this repo:** `flashcards/` holds CSV files you can import into Anki. Write 5-15 cards per paper, each testing one idea.

---

## 8. Lilian Weng and the "Explainer Blog" Tradition
**Source:** Lil'Log (lilianweng.github.io), long-form posts that survey a whole sub-area.

**The idea:** writing a structured survey post forces you to organise a field: who did what, how the ideas connect, and what's still open. It also becomes a public, lasting signal of your expertise.

**In this repo:** `writing/` has at least one survey-style post per track.

---

## 9. Learning in Public
**The idea:** share notes, code and posts openly as you learn. It creates accountability, invites feedback, and builds a portfolio that hiring managers on R&D teams can actually look at.

**In this repo:** this repo itself. Commit at least five days a week.

---

## Synthesis: my weekly operating system (20 h/week)

| Block | Hours | Method source | Output |
|---|---|---|---|
| Skim and triage new papers (Pass 1) | 2 | Keshav, Ng (volume), Stapleton | 4-6 Pass-1 rows in the tracker |
| Deep-read 1-2 papers (Pass 2/3) | 5 | Keshav, Ng (re-derive) | Notes files in `papers/` |
| Build and reproduce | 8 | Karpathy | Commits in `implementations/` |
| Write and teach | 2.5 | Feynman, Weng, learning in public | Post or explainer in `writing/` |
| Flashcard review (daily, ~10 min) | 1 | Nielsen | Anki streak |
| Weekly review and Hamming time | 1.5 | Hamming, Karpathy (past self) | `journal/YYYY-Www.md` |

## Rules I follow
1. Make a prediction before reading, and check it after.
2. Write my guess before I look anything up.
3. Use AI last, not first, and log it every time.
4. No copy-pasting from papers: own words only.
5. Every paper produces something: notes, code, cards, or a post.
