← [Meetings](README.md)

# 2026-12-18 — Phase 1 kickoff

**When:** Friday 2026-12-18, around 2:00 PM Seattle time.
**Attendees:**
**One-page version:** [2026-12-18-phase-1-kickoff.html](2026-12-18-phase-1-kickoff.html)
**Prepared ahead.** What actually happened: [meeting summary](2026-12-18-framework-and-first-rule.md).

## Agenda (about 45 minutes)

| # | Topic | Time |
|---|---|---|
| 1 | Check last week's action items | 5 min |
| 2 | Article takeaways | 10 min |
| 3 | Compute: what Codespaces can and can't do | 10 min |
| 4 | **Grant proposal: owner and outline** (due end of December) | 10 min |
| 5 | Phase 1: first experiment and owners | 10 min |

## 1. Last week's action items

From [2026-12-11](2026-12-11-roadmap-and-compute.md):

| Item | Status |
|---|---|
| Read the articles in the PLC OneNote notebook | Done (Clark): summaries in [Articles](../articles.md) |
| Test candidate models on volleyball clips | **Not started.** No clips in [`clips/manifest.csv`](../../clips/manifest.csv) and no notebooks yet |
| Recruit teammates and capstone students | Ask each person |
| Grant proposal draft | **No owner yet.** Due end of December |

Notes:

## 2. Article takeaways

Full summaries: [Articles](../articles.md)

1. **[RacketVision](https://arxiv.org/abs/2511.17045)** fits Phase 1 best. Its best ball tracker is TrackNetV3 with 4 frames plus a background-median image, and it labeled only 20% of frames. Both ideas should transfer to a fixed volleyball camera.
2. **Detectors:** RF-DETR and D-FINE (Apache 2.0) versus YOLO26 (AGPL-3.0). These are for players and the court. The ball needs a TrackNet-style tracker.
3. **How to evaluate rule calls** ([FoulMFNet](https://doi.org/10.1038/s41598-026-58030-y)): accuracy per call type, agreement with real referees (Cohen's kappa), confidence scores, and latency.
4. **The two VAR papers are weak evidence.** Use them for background, not methods.

Notes:

## 3. Compute: what Codespaces can and can't do

- **Allowance:** verified students get **180 core-hours a month** ([GitHub Education](https://docs.github.com/en/education/about-github-education/github-education-for-students/about-github-education-for-students)). Core-hours = hours × cores ([billing docs](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)):
  - 2-core machine: 90 hours a month, about **3 hours a day**
  - 4-core machine: 45 hours a month, about **1.5 hours a day**
- **No GPUs:** the Codespaces machine list is CPU only (2 to 32 cores). That's fine for court calibration, small detectors and short clips. It's too slow for training or fine-tuning TrackNet or RF-DETR.
- **Credit programs to look at for the grant** (all need checking for current terms):
  - [Google Cloud research credits](https://edu.google.com/intl/en/programs/credits/research/): proposals for up to $5,000
  - [Nebius research grants](https://nebius.com/nebius-research-grants): GPU credits; postgraduate students eligible; 2026–27 round
  - [Runpod research credits](https://www.runpod.io/research-credits)
  - AWS has had student research awards of up to $5,000 ([Illinois summary](https://answers.illinois.edu/122558)); I couldn't find a 2026 page.
- **Proposal:** use Codespaces (CPU) for Phase 1 inference benchmarks. Ask the grant for GPU credits for fine-tuning and labeling tools.

Notes:

## 4. Grant proposal: owner and outline

Due to the dean by **end of December**, about 2 weeks away. Draft outline to agree on today:

1. **Problem:** volleyball officiating and coaching rely on human judgment. No open, single-camera system with measured accuracy exists (see [Models](../models.md)).
2. **Aim:** Phase 1 (court, players, ball) → Phase 2 (trajectory and rules) → Phase 3 (real time, multiple cameras). See [Roadmap](../roadmap.md).
3. **Method:** a pipeline of existing open models, benchmarked on public datasets (VNL-STES, WASB-SBDT) and our own filmed matches.
4. **Deliverables:** an open benchmark, labeled volleyball clips, and a paper (CVPR CVsports workshop is a natural venue).
5. **Team:** Clark, Kiran, Jeff, David (from January), plus recruits, toward 5 students.
6. **Budget:** GPU cloud credits, storage, possibly cameras and tripods to film our own matches.
7. **Ethics:** consent for filming players, and how we handle YouTube footage.

Questions: Who writes it? What format and length does the dean want? Is there a budget cap?

Notes:

## 5. Phase 1: first experiment

Proposal: **one clip, three steps,** small enough for Codespaces.

| Step | What | Done when |
|---|---|---|
| 1. Footage | Pick 3–5 clips from a fixed camera: our own footage, VNL-STES or WASB-SBDT; log them in `clips/manifest.csv` | Clips logged with license |
| 2. Court | Mark 4 court corners and compute a homography to a top-down court | Players' feet plotted on a top-down court |
| 3. Detect and track | Players: RF-DETR or YOLO26 + ByteTrack. Ball: beach TrackNetV3 | Speed (frames per second), missed ball frames, identity switches recorded in a notebook |

**Naming players** (an assignment from last week) needs more than tracking: jersey numbers or re-identification. **[SportsJumpMotion](https://github.com/yinmayoo185/SportsJumpMotion)** (CVPR 2025) has volleyball clips with jersey-based player identities and jump labels. Jumps are exactly where trackers lose players. Check its license and format.

Notes:

## Decisions

-

## Action items (agreed)

- [ ] Owner: task
