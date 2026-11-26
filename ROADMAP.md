# Track 01: Federated Learning (12 weeks, 20+ h/week)

**Start:** 2026-11-26 · **Target end:** 2027-02-18 (adjust in the weekly review)
**Goal:** reach the level of a junior industry R&D engineer or scientist in federated learning (FL). That means you can read any FL paper on your own, implement core algorithms from scratch, use a production framework (NVFlare / Flower), and discuss open problems critically.

> **How to use this roadmap.** It tells you *what* to read and build and *in what order*. It deliberately does **not** tell you what the papers say or how to write the code. Finding that out is your job (see [METHODS.md](METHODS.md)).
> Paper links: search the title on arXiv or Google Scholar yourself. Finding a paper's real venue and version is part of the skill.

---

## Phase overview

| Weeks | Phase | Reading | Build | Write |
|---|---|---|---|---|
| 1 | Orientation | NVFlare (P1 pass), 2 surveys (Pass 1 only) | Set up Python, PyTorch, git | Journal W1 |
| 2-3 | Foundations: FedAvg | FedAvg paper (all 3 passes), 1 survey (Pass 2) | **Project 1:** FedAvg from scratch | Post 1: "FedAvg explained to an engineer" |
| 4-5 | Statistical heterogeneity | Non-IID, FedProx, SCAFFOLD, Hsu et al., FedNova, FedOpt | **Project 2:** heterogeneity study | Flashcards |
| 6-7 | Systems and frameworks | NVFlare (Pass 2/3), Bonawitz 2019, Flower, LEAF | **Project 3:** port to the NVFlare simulator | Framework comparison note |
| 8-9 | Privacy and security | DLG, Inverting Gradients, SecAgg, DP-FedAvg, Backdoor FL | **Project 4:** attack and defend | Post 2: privacy-utility trade-off |
| 10-12 | Personalisation, healthcare, LLMs, capstone | FedBN, Ditto, Rieke, Dayan, Sheller, OpenFedLLM | **Capstone** (see below) | Post 3: survey-style post plus a tech report |

---

## Reading list (about 24 papers)

Status key: `[ ]` not started · `[1]` Pass 1 · `[2]` Pass 2 · `[3]` Pass 3 / reproduced

### A. Foundations and surveys
- [ ] McMahan et al. *Communication-Efficient Learning of Deep Networks from Decentralized Data.* AISTATS 2017. **(The FedAvg paper. Read it most carefully of all.)**
- [ ] Kairouz et al. *Advances and Open Problems in Federated Learning.* Foundations & Trends in ML, 2021. **(Long survey: use it as a reference and read chapters on demand.)**
- [ ] Li, Sahu, Talwalkar, Smith. *Federated Learning: Challenges, Methods, and Future Directions.* IEEE Signal Processing Magazine, 2020.
- [1] Roth et al. *NVIDIA FLARE: Federated Learning from Simulation to Real-World.* arXiv 2210.13291, 2022. **(Currently reading.)**

### B. Statistical heterogeneity (non-IID data)
- [ ] Zhao et al. *Federated Learning with Non-IID Data.* arXiv 2018.
- [ ] Hsu, Qi, Brown. *Measuring the Effects of Non-Identical Data Distribution for Federated Visual Classification.* arXiv 2019.
- [ ] Li et al. *Federated Optimization in Heterogeneous Networks* (FedProx). MLSys 2020.
- [ ] Karimireddy et al. *SCAFFOLD: Stochastic Controlled Averaging for Federated Learning.* ICML 2020.
- [ ] Wang et al. *Tackling the Objective Inconsistency Problem in Heterogeneous Federated Optimization* (FedNova). NeurIPS 2020.
- [ ] Reddi et al. *Adaptive Federated Optimization.* ICLR 2021.

### C. Systems and frameworks
- [ ] Bonawitz et al. *Towards Federated Learning at Scale: System Design.* MLSys 2019.
- [ ] Beutel et al. *Flower: A Friendly Federated Learning Research Framework.* arXiv 2020.
- [ ] Caldas et al. *LEAF: A Benchmark for Federated Settings.* arXiv 2018.

### D. Privacy and security
- [ ] Zhu, Liu, Han. *Deep Leakage from Gradients.* NeurIPS 2019.
- [ ] Geiping et al. *Inverting Gradients: How Easy Is It to Break Privacy in Federated Learning?* NeurIPS 2020.
- [ ] Bonawitz et al. *Practical Secure Aggregation for Privacy-Preserving Machine Learning.* ACM CCS 2017.
- [ ] McMahan et al. *Learning Differentially Private Recurrent Language Models.* ICLR 2018.
- [ ] Bagdasaryan et al. *How To Backdoor Federated Learning.* AISTATS 2020.

### E. Personalisation
- [ ] Li et al. *FedBN: Federated Learning on Non-IID Features via Local Batch Normalization.* ICLR 2021.
- [ ] Li, Hu, Beirami, Smith. *Ditto: Fair and Robust Federated Learning Through Personalization.* ICML 2021.

### F. Healthcare (cross-silo FL in practice)
- [ ] Rieke et al. *The Future of Digital Health with Federated Learning.* npj Digital Medicine, 2020.
- [ ] Sheller et al. *Federated Learning in Medicine: Facilitating Multi-Institutional Collaborations without Sharing Patient Data.* Scientific Reports, 2020.
- [ ] Dayan et al. *Federated Learning for Predicting Clinical Outcomes in Patients with COVID-19.* Nature Medicine, 2021.

### G. FL meets foundation models
- [ ] Ye et al. *OpenFedLLM: Training Large Language Models on Decentralized Private Data via Federated Learning.* KDD 2024.
- [ ] _Find two more recent papers yourself (2025-2026) on federated fine-tuning / PEFT and add them here._

> **Ng's rule:** skim (Pass 1) all of a section's papers *before* you deep-read any of them. Then pick 1-2 for Pass 2/3.

---

## Projects (specs only, no solutions)

Each project goes in `implementations/NN-name/` and contains your code, a `README.md` that follows `templates/reproduction_report.md`, and plots.

### Project 1: FedAvg from scratch (Weeks 2-3)
Full spec: [implementations/01-fedavg-from-scratch/README.md](implementations/01-fedavg-from-scratch/README.md)

### Project 2: Heterogeneity study (Weeks 4-5)
- Extend Project 1 with **FedProx** and **SCAFFOLD**. Implement them from the papers' algorithm boxes, not from someone else's repo.
- Simulate heterogeneity with a Dirichlet label split (find out how from Hsu et al.) at several concentration values, from near-IID to highly skewed.
- **Your research question** (write it yourself before you run anything): *Under what conditions does each method beat FedAvg, and by how much?*
- Done when: a results table with ≥3 seeds per setting, error bars, and a one-page interpretation that includes at least one result that surprised you.

### Project 3: Production framework (Weeks 6-7)
- Re-run your Project 1 experiment in the **NVFlare simulator** (and optionally in Flower).
- Map every part of your from-scratch code to NVFlare concepts (Controller, Executor, Filter, Job...). Draw the mapping as a diagram.
- Done when: the numbers match your own implementation within noise, and you've written a short note on what the framework gives you that your code didn't, and what it costs you.
- Stretch goal: open a small, good PR or documentation fix in NVFlare or Flower. That's a strong industry signal.

### Project 4: Attack and defend (Weeks 8-9)
- Reproduce a **gradient inversion** attack (DLG) against a single client update in your FedAvg setup.
- Add a defence: gradient clipping plus Gaussian noise (DP-style). Sweep the noise level.
- Done when: a privacy-utility plot (reconstruction quality vs. model accuracy) and an honest discussion of what the plot does and does not prove.

### Capstone (Weeks 10-12): Cross-silo medical FL
- Use a realistic cross-silo benchmark with natural site splits. Look up **FLamby** (Ogier du Terrail et al., NeurIPS 2022 Datasets & Benchmarks), and check each dataset's licence and access terms before you use it.
- Compare FedAvg, FedProx, and FedBN (or Ditto) with **NVFlare**.
- Deliverables: a 4-6 page tech report in workshop-paper format (`writing/`), a blog post, and a clean, reproducible repo folder.
- Stretch goal: find a real gap during the capstone and turn it into a workshop submission.

---

## Open problems I've noticed (Hamming list)
_Add one every time a paper says "future work", "remains open", or "we leave to future work", or when something bothers you. Note the paper and page._

| # | Problem | Seen in | Why it matters | Could I work on it? |
|---|---|---|---|---|
| 1 | | | | |

---

## Self-test checkpoints (no AI, closed book)

Answer these in `journal/` at the end of each phase. If you can't, go back to the source.

- **After week 3:** Derive the FedAvg update on paper. Explain why local epochs both help and hurt.
- **After week 5:** Explain "client drift" to an engineer in 3 sentences. Say which method addresses it and how.
- **After week 7:** Sketch an NVFlare job from memory: what runs on the server, what runs on the client, and where a privacy filter plugs in.
- **After week 9:** Argue both sides: "Federated learning is private by design."
- **After week 12:** Give a 10-minute whiteboard talk on cross-silo FL in healthcare: problems, methods, open questions.

---

## What industry R&D hiring managers look for (and where this roadmap builds it)

| Signal | Built by |
|---|---|
| Can read and critique papers quickly | Reading list plus notes in `papers/` |
| Can implement methods from a paper, correctly | Projects 1, 2, 4 |
| Knows production tooling, not just notebooks | Project 3 (NVFlare), clean repo, reproducibility |
| Experimental rigour (seeds, baselines, ablations) | Project 2 and Capstone "done when" criteria |
| Communicates clearly | `writing/` posts plus the tech report |
| Has taste: knows which problems matter | Hamming list plus Pass-6 critiques |
| Open-source contribution | Project 3 stretch goal |
