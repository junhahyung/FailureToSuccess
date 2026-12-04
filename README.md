# CutStitch: Offline Generative Trajectory Stitching for Robot Learning

Junha Hyung\*, Hyojin Jang\*, Jaegul Choo, KAIST  
<sub>\* equal contribution</sub>

Project page (work in progress).

Live: https://junhahyung.github.io/FailureToSuccess/

CutStitch joins two recorded trajectories of the same environment by generating the span
between them. A Goal-Conditioned World Model generates the frames, an inverse dynamics model
infers the actions, and a verifier keeps the spans that reach the successful state. Applied to
a policy's own failed and successful rollouts, it turns discarded failures into on-policy
training data.

## Layout

```
index.html                 the page
static/images/             figures from the paper
```

## Local preview

```bash
python -m http.server 8000   # then open http://localhost:8000
```
