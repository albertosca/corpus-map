---
"corpus-map": patch
---

`SearchBox` now also shows its `hint` as the input's placeholder, so a sighted reader sees what the empty box is for. The hint still describes the input through `aria-describedby`. Without a `hint`, the input has no placeholder, as before.
