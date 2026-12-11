---
"mattpocock-skills": minor
---

Move drift handling after implementation. `implement` and `implement-spec` stay unchanged and do not know about drifts. Tickets gain an `Implementation decisions` section for choices the design did not specify. `drift-review` now discovers drifts from the spec, tickets, implementation decisions and diff before deciding them, in batches of at most 10. `drift-recording` owns discovery and the file format, and records only after the build is finished.
