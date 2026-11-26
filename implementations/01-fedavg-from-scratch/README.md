# Project 1: FedAvg from Scratch

**Weeks 2-3 · Method source: Karpathy (build it to understand it)**

## Rules
- Use plain PyTorch only. No FL frameworks (no Flower, no NVFlare) and no copied FL repos.
- The only algorithm reference allowed is the pseudocode box in McMahan et al. (2017).
- If you get stuck, log it in the Question_Log and write your guess first. AI is the last resort, and you log it when you use it.

## Spec
1. **Data:** use MNIST, then CIFAR-10. Split the data across *K* simulated clients in two ways:
   - IID (random), and
   - pathological non-IID (each client sees only a few classes; the paper describes one way to do this).
2. **Clients:** each client takes the global weights, trains locally for *E* epochs with batch size *B*, and returns its weights.
3. **Server:** each round it samples a fraction *C* of the clients and aggregates their weights as the algorithm specifies. Work out from the paper *how* they are weighted.
4. **Baseline:** train the same model centrally on all the data. Every FL number gets compared to this.
5. **Experiments:** pick one figure or table from the paper. Before you run anything, write down your prediction of its trend. Reproduce the *qualitative* trend, not necessarily the exact numbers.

## Karpathy's recipe, applied
- First make one client with one round reproduce plain SGD exactly. That's your sanity check.
- Overfit a tiny dataset before you scale up.
- Change one thing at a time.

## Done when
- [ ] Code runs end to end with a single command
- [ ] IID vs non-IID accuracy-per-round plot, with 3 seeds
- [ ] A plot of the effect of *E* (local epochs) on rounds-to-target-accuracy
- [ ] `REPORT.md` written from `templates/reproduction_report.md`
- [ ] Blog post draft in `writing/`: "FedAvg explained to an engineer"
