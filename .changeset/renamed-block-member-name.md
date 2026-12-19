---
'@portabletext/sanity-bridge': patch
---

fix: keep the name of a `block` array member that has its own name

A field with `of: [{type: 'block', name: 'paragraph'}]` now converts to a block member named `paragraph`, the `_type` Sanity Studio stores for those blocks. Before, the name was dropped, so the editor treated the field's text blocks as the root block type and didn't recognise the stored `paragraph` blocks as text.
