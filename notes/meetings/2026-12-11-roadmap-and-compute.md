← [Meetings](README.md)

# 2026-12-11 — Roadmap, compute and team

**Attendees:** Clark, Kiran, Jeff (joined on the call). David participates from around January.

## Updates since last time
- Articles and first model notes are in the **"1-tab Articles"** section of the PLC OneNote notebook (shared Teams channel). The repo copy of the list is [Articles](../articles.md); related notes are in [Models](../models.md) and [Datasets](../datasets.md).

## Discussion

### Why volleyball (recap)
- We moved from cricket to **volleyball**: fewer rules and fewer players on the court, so it's easier to prototype and automate.

### Long-term vision
- **Refereeing:** automate line calls and rule decisions to reduce subjectivity, like line-call systems in other sports.
- **Coaching:** real-time tactical insights, such as offensive and defensive tendencies or weak spots on the court.
- **Biomechanics:** analysis of player form, later.

### Compute and hardware
- Running YOLO and other vision models locally on a 16 GB unified-memory MacBook is **slow**.
- **Google Colab is no longer free.**
- Plan: use **GitHub Codespaces**. The student tier gives about 2 hours a day per student, so each extra member adds capacity.
- Ask for **compute and cloud credits** in a research grant proposal.

### Phased roadmap
Full page: [Roadmap](../roadmap.md)

1. **Phase 1: court, players and ball detection (current priority).** Calibrate the court and its boundaries. Detect players and the ball. Assign names to players and track their positions as they move and rotate. Pick candidate models (YOLO variants, and trackers like TrackNet; YOLO26 was also mentioned) and benchmark **latency, accuracy and resource use** on existing footage, including YouTube volleyball video.
2. **Phase 2: ball trajectory and rule automation.** Track the ball's path (set arc, speed, touches per side) and start automating specific rules and point attribution.
3. **Phase 3: real time and multiple cameras.** Find out what it takes to go from recorded video to near-real-time inference, and to multi-camera / 3D tracking.

## Decisions
- Phase 1 (court, players, ball) is the current priority.
- Codespaces is the default compute for now; the grant proposal asks for more.
- Team: Clark, Kiran, Jeff and David (from around January). Nancy and Vishal are no longer on the team (inactive).
- Goal: about **five committed contributors**, possibly including capstone students.

## Action items
- [ ] Everyone: read the articles and model notes in the PLC OneNote notebook.
- [ ] Everyone: start testing candidate models on volleyball clips (record clips in [`clips/manifest.csv`](../../clips/manifest.csv)).
- [ ] Everyone: reach out to potential teammates and capstone students, toward five committed people.
- [ ] Owner TBD: draft the **grant proposal** for the dean, due **end of December 2026**; the group reviews it before it goes in.

## Open questions
- **YouTube footage:** its terms forbid downloading (see [Datasets](../datasets.md)). How do we benchmark on it within the rules?
- **License:** Ultralytics YOLO (including YOLO26) is AGPL-3.0. Fine for open research; it matters if a hosted service comes later (see [Models](../models.md)).
- **Codespaces limits:** the default machines are CPU-only, so check whether they're fast enough for Phase 1 benchmarks before relying on them.
