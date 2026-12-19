← [Meetings](README.md)

# 2026-12-18 — Framework first, then one rule each

**Attendees:** Clark, Kiran, Jeff, Mohammad, and other faculty for part of the call.
**Prepared agenda:** [Phase 1 kickoff](2026-12-18-phase-1-kickoff.md).
**Source:** summarized from the meeting recording (about 24 minutes), transcribed on Clark's computer. The recording doesn't label speakers, so statements are attributed only where the speaker is clear.

## In one paragraph

Build a **reusable framework first**: video in, pre-processing, a slot where any model plugs in by name, and results back to the code that makes the decision. Then **each person takes one rule**, compares models for it, and the rules get combined later. Each rule can also count as a capstone project. **Ball in or out on landing** was named as the obvious first feature. We stay with volleyball because its rules are simple enough to get a working demo, and a demo is what keeps grant funding coming.

## Discussion

### A reusable framework (Kiran)
- Write code that takes an existing video, does the pre-processing, sends it to whichever model is named, and returns the result, so the same code can be reused for any model or device.
- Its purpose is comparing models: each person analyses which models work for players, the ball and the court boundaries.
- Kiran suggested the comparisons could be done by **end of January**.
- A faculty member who left early (name unclear in the recording) had also asked for a framework with basic video pre-processing and a placeholder for the model, so pre-processing and models can be swapped while everything else stays the same.
- Agreed order: framework, then clean data and sample videos, then features. "Let's start with the basic framework" before choosing between techniques such as transfer learning or edge detection.

### One rule per person
- First: detect the players, the ball and the court boundaries. Then pick one rule and automate it.
- Each person, including capstone students, takes one rule. Three people could give three automated rules.
- Compare models for that rule, including sizes within one family: the largest YOLO may not be needed for every rule.
- Solving one or two rules, with a proper evaluation, is already a good research project.
- Code can live on personal GitHub for now. Later, contributors need GitHub access to one main repo.
- The end goal is a product that makes calls live. That takes time, so baby steps first.

### Reading
- Clark shared the [reading overview](../reading-overview.html) of the articles in the PLC notebook.
- YOLO and TrackNet come up most often. For pre-trained models there are only 2–3 strong options. Models from other sports or other computer vision uses are fair game too.

### Ideas from Jeff
- **Tennis "Cyclops":** an early electronic line-calling system on analog video that only judged the serve on one line. It didn't need high frame rates. It extrapolated the ball's path into and out of the ground and took where those two lines cross the floor as the bounce point. **You need the motion, not high resolution.** This is directly relevant to ball in/out.
- **Compute offer:** Jeff has a powerful desktop (RTX 5090 GPU, 128 GB RAM, 20 cores, 8 TB of SSD) and can run jobs that don't fit in Codespaces if the data is uploaded for him.
- Jeff proposed, as his first step, judging from video **whether the ball lands inside or outside the court**. It was agreed this is the obvious starting feature. Ball-tracking tools for it already exist, so implement it, learn from it, then move on.

### Why volleyball (Mohammad's question)
- Mohammad asked whether the group could choose a different topic and mentioned AI for flying taxis.
- Answer: volleyball was chosen because its rules are simpler than other sports'. A working prototype is needed to secure research funding, and the plan is to extend to other sports later.
- Drones and flying vehicles are heavily regulated in the US (for example by the FAA), so the group avoids them for now. Sports already has customers, and the long-term goal is a viable product.

### Planning and team
- Needed soon: a **central roadmap of features**, with target dates and owners, and parallel tracks of work once the framework is settled.
- Kiran has contacted 17 people, and several accepted. People will be chosen by commitment, level of contribution and interest.
- Between meetings, share progress in the team chat.

## Decisions
- Build the basic reusable framework first; features come after.
- One rule per person, comparing models for that rule. Rules get combined later.
- **First feature: ball in or out on landing.**
- Stay with volleyball.
- Code on personal GitHub for now.

## Action items
- [ ] Everyone: pick one rule, research which models are used for it (YOLO, TrackNet and others), and **show something at the next meeting**.
- [ ] Everyone: model comparisons for players, ball and court, target **end of January 2027**.
- [ ] Jeff: think through what the framework should look like, for a technical discussion; work toward ball in/out.
- [ ] Jeff: offered his GPU desktop for runs that don't fit in Codespaces.
- [ ] Kiran / faculty: a feature roadmap with target dates in one central place, and GitHub access for contributors.
- [ ] Faculty: decide the holiday schedule. The next two Fridays are 25 December and 1 January, so most likely **no meeting for two weeks** unless needed.
- [ ] Faculty: submit the research grant proposal to the university.

## Since the meeting (same day)
- **Framework:** Clark built a first version in a new public repo, [clarkngo/volleyball-cv](https://github.com/clarkngo/volleyball-cv). It takes a video, plugs in any model by name (including different YOLO sizes), maps players onto the court in metres, and runs rules, one file per rule.
- **First test on real video and findings:** [progress page](https://clarkngo.github.io/volleyball-cv/). From a camera behind the end line, 1 pixel covers about 2 cm of floor near the camera but 5.5 cm at the net. So calls near that end line (ball in/out, server foot faults) look feasible, while net-area rules need a side camera.
- The ball in/out rule is a stub there. It needs a ball tracker (TrackNet), and Jeff's Cyclops idea, finding the bounce where the paths in and out of the floor meet, is a natural way to find the landing point.

## Open questions
- Who owns which rule? There's an Owner column in the [code repo's rule table](https://github.com/clarkngo/volleyball-cv#rules-and-owners).
- Does anyone have **side-camera** footage at the net?
- Where does the central roadmap live: the code repo's GitHub Projects, or a page here?
