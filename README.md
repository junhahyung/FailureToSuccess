# Generative Failure-to-Success Bridging for Robot Learning

Junha Hyung\*, Hyojin Jang\*, Jaegul Choo — KAIST  
<sub>\* equal contribution</sub>

Project page (work in progress).

Live: https://junhahyung.github.io/FailureToSuccess/

**Generative Bridging (GB)** converts disconnected failure and success trajectories
from offline robot datasets into synthetic recovery demonstrations:

1. A vision-language model parses task stages and detects failure-induced regressions,
   giving the **prefix** — the first stable state after a consequential failure.
2. A retrieval module proposes semantically valid, locally compatible success
   **suffixes** that restore or surpass the last reliably achieved stage.
3. A pretrained inverse dynamics model generates the missing recovery actions
   (bounded horizon, up to ~96 steps).
4. An action-conditioned world model completes the intermediate observations needed
   for frame–action policy training.

The hypothesis is that carefully filtered synthetic bridges improve downstream
recovery and task success without exact reconstruction of each real-world scene in
a simulator.

Current progress on the page covers step 4: an action-conditioned video world model
(Cosmos3-Nano, fine-tuned on RoboCasa in `forward_dynamics` mode) regenerates a
71-frame recovery window from a single conditioning frame plus actions, generating
three camera views jointly so the output is usable as multi-view training data.

## Layout

```
index.html                 the page
static/videos/             result videos
static/images/             analysis figures
```

## Local preview

```bash
python -m http.server 8000   # then open http://localhost:8000
```
