---
"corpus-map": minor
---

`SearchBox` takes a `placeholder`: a few words shown inside the empty input, so a sighted reader sees what the box is for. The `hint` still only describes the input through `aria-describedby`; it never becomes the placeholder, since a hint can be longer than the box. The browser paints placeholders grey, which can fall below 4.5:1 on a dark page: style `::placeholder` to give it the page's muted ink.
