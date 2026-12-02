# RehabAI: CoRehab app with an AI rep grader

The patient and PT apps, backend and detection code from the team's CoRehab repo
([KritAGus/CoRehab](https://github.com/KritAGus/CoRehab), commit `23d29a6`, 2026-11-26),
with one change: **reps are graded by a trained model instead of hand-written rules.**
The model is trained on the team's PT-approved reps with augmented data, and how much people
differ comes from 27 real people in a public dataset (UCOPhyRehab++).

This continues `v2/` of [shanexf1/Rehabinated](https://github.com/shanexf1/Rehabinated) (v2.1).
With GitHub Pages turned on for this repo, the apps are at:

- Patient app: https://shanexf1.github.io/RehabAI/frontend/patient.html
- App chooser: https://shanexf1.github.io/RehabAI/frontend/

On GitHub Pages there is no backend, so the apps run as the prototype with demo data; the
camera, rep counting and grading work. For the full system run the backend
(`python backend/test_server.py`, see `frontend/README.md` and `docs/API.md`).

## What changed from CoRehab

| | CoRehab | This version |
|---|---|---|
| Pose tracking | MediaPipe Pose (Full) | same |
| Rep counting, form checks, live guide, voice | rule engine | same |
| **1 to 5 grade per rep** | deduction rules (`score.js`) | **trained good-rep model (`ai-grade.js`, `ai-model.js`)** |
| Correction text | from the rule checks | from the rule checks, or the model's most deviating feature |

New files: `frontend/detection/ai-grade.js`, `frontend/detection/ai-model.js`, `detection/ai/`,
`detection/tests/ai.test.mjs`. Changed: `frontend/detection-live.js` (grader call, a line on
the summary card saying which grader was used), `detection/package.json` (test list).
Everything else is CoRehab's, unchanged.

Add `?grader=rules` to the patient app's address to grade with the original rules.

## How good is the AI grader

Read [`detection/ai/README.md`](detection/ai/README.md) before relying on it. The model is
trained on the one PT-labelled session (140 reps, 2 people), augmented with virtual people
(the approved reps as another body might do them) and synthetic wrong reps (a good rep with
one of the team's errors injected). On real reps:

| | No augmentation | With augmentation (v2.1) |
|---|---|---|
| Approved reps graded 5, by a model that never saw them | 127 of 136 | 136 of 136 |
| Of the 4 reps the PT marked wrong (never trained on), marked down | 2 | 3 |
| A new person's good reps graded 5 | 22 of 39 | 36 of 39 |

Over 4 random seeds the augmented figures are 134 to 136 of 136 and 30 to 36 of 39; the wrong
reps are 3 of 4 every time. The synthetic wrong reps come from the team's own error limits,
so for those errors the model mostly re-learns the rules. It is a prototype for the course
project, not a clinical score.

### Retrained with 27 real people (this repo, 2026-12-02)

How much people differ in tempo and range now comes from 27 people in the public UCOPhyRehab++
recordings, not from the team's two. On people the model never saw, good reps graded 5 went
from 81 to 88% to 93 to 94% (534 reps, 27 people); the team's own tests are unchanged
(135 of 136, 3 of 4, 35 to 36 of 39). It is slightly more lenient. Details and limits:
[`detection/ai/uco/README.md`](detection/ai/uco/README.md).

## Tests

```
cd detection && npm test     # 163 tests: CoRehab's own, plus the AI grader
```

The patient app was also run in headless Chrome with a stand-in pose model: normal reps
grade 5, rushed reps are marked down with "Slide more slowly", and `?grader=rules` works.

## Credits and AI use

App, backend, detection engine, PT reference data and tools: the CoRehab team. CoRehab has
no licence file, so ask the team before reusing this outside the project.

The AI grader (model, training script, browser grader, tests) and this README were built
with Claude (Anthropic).
