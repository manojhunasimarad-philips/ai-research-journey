# Reading the LLS Federated Architecture Deck, Line by Line

**Source:** `federated_architecture_overview.pptx` (architecture v0.3, internal, kept in a private repo)
**Method:** one sentence at a time → **guess first** → find a primary source → write the verified meaning in my own words.
**Rule:** never fill in "Verified meaning" without a source in the next column.

---

## Slide 1: Title
> "Federated Liver Lesion Segmentation with **NVIDIA FLARE**: Turning **the single-host** **nnU-Net v2** CT pipeline into a cross-hospital federated learning application"

| # | Term / phrase | My guess (before any search) | Confidence (1-5) | Verified meaning (own words) | Source |
|---|---|---|---|---|---|
| 1.1 | NVIDIA FLARE | some framework used to simluate medical images federated leanring more or less like flower | 3 | Application Runtime Environment is a domain-agnostic ,exchanges application-defined results independently controlled sites | https://github.com/NVIDIA/NVFlare and https://github.com/NVIDIA/NVFlare/blob/main/CITATION.cff points to   doi: "https://doi.org/10.48550/arXiv.2210.13291"
  |
| 1.2 | the single-host (pipeline) | one machine will be deploeyed that does work productively accurately | 3 | | |
| 1.3 | nnU-Net v2 | a architecure based on Deep larning Unet where it uses skip connection and all | 4 | | |
| 1.4 | *Whole sentence:* what is this project trying to do? | train liver lesion segamenation on 3 cros hospitals data and use nvidia Flare to optimised the model weights using different techniques | 5 | | |

---

## Backlog: everything I highlighted (my gap list)
_Tick an item off once it's verified. We'll work through them in order. Don't jump ahead._

- **S1:** [ ] NVIDIA FLARE · [ ] single-host · [ ] nnU-Net v2
- **S3:** [ ] NVIDIA FLARE 2.9 · [ ] FL server in AWS · [ ] nnUNetTrainerFL
- **S4:** [ ] CT · [ ] "2 or more" hospitals · [ ] Dice · [ ] OpenVINO · [ ] "change it in a controlled, versioned way" · [ ] same code in simulator / AWS test federation / production · [ ] auditable · [ ] enforceable · [ ] "what leaves" a site
- **S5:** [ ] stock nnU-Net v2.6.0 · [ ] 3d_fullres · [ ] median Dice · [ ] OpenVINO
- **S6:** [ ] skew · [ ] leak-free model selection · [ ] only aggregates may leave a site · [ ] FedAvg-friendly · [ ] privacy officer
- **S7:** [ ] long-lived (server/client) · [ ] distributed provisioning · [ ] gRPC · [ ] mTLS · [ ] sites connect outbound only · [ ] LLSFedController · [ ] FedAvg baseline · [ ] sites enforce their own rules · [ ] Docker
- **S8:** [ ] frozen, signed model contract · [ ] LR horizon R x K / global vs local epoch · [ ] patient-grouped splits · [ ] single fold vs 5-fold

_Slides 9-23 haven't been highlighted yet. Highlight them once we get there._
