# Ghost Expert

![Ghost Expert cover: the coach view stopping a skipped safety step](submission/cover.png)

An experienced technician films a job once. Ghost Expert turns the video into checked steps, then watches a trainee through a camera, coaches them out loud, and stops them if they skip a safety step.

Built in October 2026 for the AMD Developer Hackathon: Act III. It runs Gemma 3 vision, SigLIP, Whisper and Kokoro on one AMD Instinct GPU through ROCm.

**Start here:** [ghost-expert/README.md](ghost-expert/README.md) covers how it works, how to run it and what has been measured.

> The accuracy and latency tests on the real GPU were never recorded. The only published numbers are from a simulation of the rule engine ([sim_results.md](ghost-expert/eval/sim_results.md)).

| Folder | What is in it |
|---|---|
| [`ghost-expert/`](ghost-expert/) | The app: FastAPI server, web pages, tests and evaluation scripts |
| [`submission/`](submission/) | Demo video, cover and slides |
| [`videos/ghost-expert-demo/`](videos/ghost-expert-demo/) | Source of the demo film: script, scenes, voice and render |
| [`docs/`](docs/) | Hackathon brief, idea notes and plans. These are working notes, not descriptions of the product |
