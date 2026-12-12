← [Home](../README.md)

# Roadmap

Agreed at the [2026-12-11 meeting](meetings/2026-12-11-roadmap-and-compute.md).

## Long-term vision
- **Refereeing:** automated line calls and rule decisions, with less subjectivity.
- **Coaching:** real-time tactical insights (team tendencies, weak spots on the court).
- **Biomechanics:** player form analysis.

## Phase 1: court, players and ball detection (current)
- Calibrate the court and its boundaries (court keypoints → top-down homography).
- Detect players and the ball.
- Assign names to players and keep tracking them as they move and rotate.
- Benchmark candidate models on existing footage for **latency, accuracy and resource use** (memory, Codespaces hours).
- Candidates: YOLO variants (including YOLO26), TrackNet for the ball. See [Models](models.md).

## Phase 2: ball trajectory and rule automation
- Track the ball's path: set arc, speed, touches and hits per side.
- Automate specific rules and point attribution, starting with the [first rule](first-rule.md).

## Phase 3: real time and multiple cameras
- What it takes to go from recorded video to near-real-time inference.
- Multi-camera and 3D tracking.

## Compute
- Local: a 16 GB MacBook is too slow for regular model runs.
- Now: GitHub Codespaces (student tier, about 2 hours a day per student).
- Next: compute and cloud credits through the grant proposal (draft due to the dean by end of December 2026).
