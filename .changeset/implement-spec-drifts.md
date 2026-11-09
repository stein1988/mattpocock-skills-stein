---
"mattpocock-skills": minor
---

`implement-spec` now records **drifts** beside the spec: one file per place where the build departed from the design (a **deviation**) or had to decide something the design never did (a **gap**), named after the ticket that produced it and starting at `Status: open` with `Decision: pending`. The run points you at the drifts folder at the end, and its review fix loop leaves recorded departures alone.
