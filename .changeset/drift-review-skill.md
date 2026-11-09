---
"mattpocock-skills": minor
---

New skill: **`drift-review`** decides the **drifts** an `/implement-spec` run leaves beside the spec. It grills the user through the open drifts a round at a time, then applies everything in one pass: accepted decisions fold back into the spec, rejected ones become a rework list, and deferred ones stay `open`. It writes nothing until the whole plan is confirmed, so the spec absorbs the decisions as one coherent edit.
