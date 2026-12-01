---
"@ui-sdk/core": patch
---

A command's search field now drops its `aria-controls` once it binds without a list part in the page, instead of pointing at a list that doesn't exist. The server's HTML still names the list, since a field renders before it.
