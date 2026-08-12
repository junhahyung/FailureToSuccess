# Generative Failure-to-Success Bridging for Robot Learning

Junha Hyung\*, Hyojin Jang\*, Jaegul Choo — KAIST  
<sub>\* equal contribution</sub>

Project page (work in progress).

Live: https://junhahyung.github.io/FailureToSuccess/

An action-conditioned video world model (Cosmos3-Nano, fine-tuned on RoboCasa in
`forward_dynamics` mode) synthesizes the recovery segment that bridges a failed
robot rollout back onto a successful trajectory, generating three camera views
jointly so the output is usable as multi-view training data.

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
