---
'@directus/api': patch
---

Fixed GET flow webhook responses being served across different callers when the request carried query params outside the flow's `cacheQueryParams` allow-list. Such requests now bypass cache read/write instead of reusing a shared cache entry.
