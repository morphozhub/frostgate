# Photo in, code out: a Three.js model writer

This repository answers a picture of an object with the source of a Three.js module that draws it. It takes part in an open
contest for procedural models, so the result is always plain code and never a stored mesh.

## Start

`main.py` exposes `async generate(image, seed, witness)`. The packages it needs are listed in `requirements.txt`; models and
previews are available through the witness object alone. The function gives back the module text, or `None`.

## What is inside

- `miner404` and `miner404b`: the two routes, each with prompts, checks and a helper library in JavaScript
- `NOTICE.md`: authors and licenses of borrowed parts

Each result is drawn and looked at before it is returned.
