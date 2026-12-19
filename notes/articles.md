← [Home](../README.md)

# Articles

Articles the group collected at an earlier meeting (one Clark missed). The same list is in the **"1-tab Articles"** section of the PLC OneNote notebook.

New to the project? Start with the [reading overview](reading-overview.html): everything on one page. For quizzes and deeper explanations, see the [study guide](study-guide.html).

Summaries written 2026-12-11. Numbers are as the authors report them. **"Read"** says how much of each source was actually read.

## Quick take

- **Best match for our Phase 1:** RacketVision uses the same kind of ball tracking we need (multi-frame TrackNetV3) and has two tricks we can copy: a background-median input and labeling only 20% of frames.
- **Pick detectors from Roboflow's list and trackers from SportsFirst's:** RF-DETR or D-FINE (Apache 2.0) versus YOLO26 (AGPL-3.0), with ByteTrack or BoT-SORT for players.
- **FoulMFNet shows how a referee system should be evaluated:** accuracy per call type, agreement with certified referees (Cohen's kappa), and latency.
- **The two VAR papers are weak evidence**: one has very little data, the other has no public numbers. They're useful for framing, not for methods.
- **Tiling high-resolution frames** (from the Retos VAR paper) is a cheap way to help detect a small ball.

## Sports vision and models

### 1. RacketVision
[RacketVision: A Multiple Racket Sports Benchmark for Unified Ball and Racket Analysis](https://arxiv.org/html/2511.17045v3) (arXiv 2511.17045). **Read:** most of the paper (HTML).

- **What:** a benchmark for table tennis, tennis and badminton: 1,672 clips (435k frames) from 942 professional YouTube broadcasts. Labels: ball position with a visibility flag, racket boxes, and 5 racket keypoints. Only **20% of frames per clip are labeled**.
- **Tasks:** ball tracking (RTMDet, YOLO11, WASB, TrackNetV3), racket pose (RTMPose), and ball trajectory prediction (LSTM and Transformer, with racket information fused in).
- **Results:** the best ball tracker is a multi-scale TrackNetV3 that takes 4 frames plus a **background-median image** as input. It reports mAP@50 of 71.1 / 81.9 / 83.1 and a mean distance error of 3.4 / 2.0 / 1.5 px at 1080p (table tennis / tennis / badminton). Racket keypoint PCK@0.2 is about 82–90%.
- **For us:** it uses the same family of models we plan to try first. The background-median input suits a fixed camera. The sparse labeling cuts the cost of labeling our own clips. Volleyball isn't included. I didn't find a code or license statement.

### 2. Best object detection models (Roboflow)
[Best object detection models](https://roboflow.com/blog/best-object-detection-models) (Roboflow blog, 2026). **Read:** the full page.

Vendor ranking (Roboflow makes RF-DETR). It mixes metrics, and the numbers are mostly the authors' own.

| Model | Reported numbers | License |
|---|---|---|
| RF-DETR | 2XL: 59.9 COCO mAP; Nano: 2.3 ms on a T4 GPU | Apache 2.0 (Nano–Large); XL/2XL under PML 1.0 |
| YOLO26 | Nano: 40.9 mAP at 1.7 ms (T4); XL: 57.5 mAP | AGPL-3.0 |
| YOLOv12 | N/M/X: 40.6 / 52.5 / 55.2 mAP at 1.6 / 4.9 / 11.8 ms | AGPL-3.0 |
| D-FINE | Nano: 42.8 AP at 2.1 ms; X: 55.8 AP at 12.9 ms | Apache 2.0 |
| RTMDet | 52.8 AP at 300+ FPS (RTX 3090) | Apache 2.0 |
| YOLO-World | 35.4 zero-shot LVIS AP at 52 FPS | not stated |
| Grounding DINO | 52.5 zero-shot COCO AP | not stated |
| SAM 3 | 848M parameters, ~30 ms/image on H200 | Meta SAM License |

- **For us:** all of these are general detectors scored on COCO, not small fast balls. They're candidates for **players and the court**. For the ball we still need TrackNet-style models (see RacketVision). Licenses favor RF-DETR, D-FINE or RTMDet over YOLO if we ever build a service.

### 3. Best sports vision AI models for USA sports startups in 2026 (SportsFirst)
[SportsFirst blog post](https://www.sportsfirst.net/post/best-sports-vision-ai-models-for-usa-sports-startups-in-2026) by Nishant Shah. **Read:** the full page. It's a marketing post for SportsFirst's services, but the model overview is sensible.

- **The point:** no single model does sports video. You build a pipeline: detection → tracking → pose / segmentation / action recognition, plus calibration and rules.
- **Models it compares:**

| Role | Models | Main limitation it notes |
|---|---|---|
| Detection | YOLO26 / YOLO11, RT-DETR | Needs sports fine-tuning; test small-ball recall, not just mAP |
| Player tracking | ByteTrack (fast baseline), BoT-SORT (camera-motion compensation, optional re-ID), OC-SORT (abrupt motion) | ByteTrack has no re-ID; identical uniforms still confuse re-ID |
| Point tracking | CoTracker3 | Not player identification |
| Segmentation | SAM 2 | More compute than boxes |
| Pose | RTMPose (MMPose), MediaPipe Pose (single athlete, phones) | Sensitive to occlusion and camera angle; keypoints alone aren't biomechanics |
| Actions / events | VideoMAE, SlowFast, TimeSformer | Need a precise event label set |

- **Advice we can use:**
  - Ball tracking needs its own small-object data, high-resolution crops, motion-aware tracking and trajectory constraints. Score visible and hidden-ball frames separately.
  - Count **identity switches** over full matches, not hand-picked clips.
  - Measure **correction cost**: how long a person spends fixing output, and what share of results is accepted unedited.
- **For us:** this is a direct checklist for Phase 1 (detector + ByteTrack/BoT-SORT + court calibration). Naming players will need jersey-number OCR or re-ID on top of tracking.

### 4. FoulMFNet: football foul recognition
Xue & Gao (2026). A deep learning-based multi-modal fusion framework for football foul recognition and referee decision assistance. *Scientific Reports*. https://doi.org/10.1038/s41598-026-58030-y (open access; this is the article behind the ProQuest link). **Read:** the abstract.

- **What:** FoulMFNet classifies fouls by combining three inputs: appearance, motion, and **skeleton (pose)**. Attention picks out the moment of contact in longer clips, and a calibration module gives reliable confidence scores.
- **Data:** 12,463 incident clips from professional matches, 5 foul categories.
- **Results:** 87.3% accuracy, 4.1–10.4 points above baselines. Agreement with FIFA-certified referees: **Cohen's kappa 0.82**. Median latency 127 ms. Includes visual explanations of each decision.
- **For us:** a model for Phase 2. Score rule calls per category, report kappa against real referees, give calibrated confidence so unsure calls go to a human, and report latency. Volleyball contact calls (net touch, double contact) would need the same pose + motion inputs.

## Referee systems (VAR)

### 5. AI-powered VAR for team sports (Zhekambayeva et al., 2024)
Zhekambayeva, M., Yerekesheva, M., Ramashov, N., Seidakhmetov, Y., & Kulambayev, B. (2024). Designing an artificial intelligence-powered video assistant referee system for team sports using computer vision. *Retos*, 61, 1162–1170. https://doi.org/10.47197/retos.v61.110300 (open access, CC BY-NC-ND 4.0). **Read:** the full paper (PDF).

- **What:** a proposed VAR design: multiple cameras around a football pitch → preprocessing → CNN/RNN event detection → foul and offside decisions. Tested at a local boys' championship in Almaty with 8 teams.
- **A useful detail:** each 4K frame is cut into **three overlapping vertical tiles** (200 px overlap) so players aren't lost when shrinking to a 416×416 input. Boxes are merged with Soft-NMS. Known pitch dimensions filter out detections off the field.
- **Results:** 85 of 100 decisions correct versus 70 of 100 for the traditional system (χ² = 5.62, p = 0.018). Decision time fell from 120–180 s to 90–130 s over 10 matches. Agreement between the two systems: kappa 0.286 ("fair").
- **Caution:** the actual models, training data and labels aren't described. The sample is small. Part of the evaluation is a player questionnaire. Many references are unrelated to sports.
- **For us:** borrow the tiling and off-court filtering ideas. Don't cite it as evidence that AI refereeing works.

### 6. Automated deep-learning VAR in football (Zaken et al., 2025)
Zaken, H. A., Prasanth, A., & Jahjah, M. A. (2025). An automated deep learning-based VAR for enhancing referee decision-making in football. *IDCIoT 2025*, 2247–2252. https://doi.org/10.1109/IDCIOT64235.2025.10914757 (IEEE, paywalled). **Read:** the abstract only.

- **What:** a VAR system built on a **Tube CNN (T-CNN)**, which uses both spatial and temporal features from video to judge offsides, fouls and goal-line incidents.
- **Claims:** higher accuracy, real-time response and less home-team bias than traditional VAR. **The abstract gives no numbers or dataset.**
- **For us:** T-CNN (spatio-temporal "tubes" of video) is one option for event detection in Phase 2. Getting the dataset and numbers needs the full paper through the university library.

## Related computer vision (outside sports)

### 7. Real-time insect tracking (Bjerge et al., 2022)
Bjerge, K., Mann, H. M. R., Høye, T. T., Sankey, T., & Ahumada, J. (2022). Real-time insect tracking and monitoring with computer vision and deep learning. *Remote Sensing in Ecology and Conservation*, 8(3), 315–327. https://doi.org/10.1002/rse2.245 (open access). **Read:** the abstract only; the publisher's site blocked automated access.

- **What:** a field camera built from off-the-shelf parts that detects, classifies and tracks individual insects on flowers on the device itself. Their algorithm (ICT) runs at **0.33 frames per second** and uploads daily summaries.
- **Results:** 2,994 insect tracks over 98 days. 89% average precision for track classification across 8 species, checked against 504 hand-verified tracks.
- **For us:** an example of running detection and tracking on cheap edge hardware, and of checking accuracy at the **track** level rather than per frame. Their frame rate is far too low for a volleyball, so it's a lesson in edge-system design, not in speed.

### 8. AI image enhancement under adverse weather (Mo et al., 2025)
Mo, T., Zheng, S., Chan, W., & Yang, R. (2025). Review of AI image enhancement techniques for in-vehicle vision systems under adverse weather conditions. *World Electric Vehicle Journal*, 16(2), 72. https://doi.org/10.3390/wevj16020072 (open access). **Read:** about a third in full, the rest through a machine summary.

- **What:** a review of deblurring, low-light enhancement, deraining and dehazing for car cameras, grouped by CNN, GAN and Transformer methods (for example DeblurGAN, MPRNet, Stripformer, Zero-DCE, SCI).
- **Datasets listed:** GoPro (blur, 3,214 pairs), RealBlur, LOL and LSRW (low light), SID. Metrics: PSNR, SSIM, runtime. No head-to-head numbers.
- **For us:** **motion blur on the ball** and **dim gyms** are our versions of these problems. Lightweight deblurring (it names Ghost-DeblurGAN as fast enough for real time) could be a preprocessing step if the ball detector fails on blurred frames. This is our idea, not the paper's.
