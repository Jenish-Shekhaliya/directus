---
'@directus/api': patch
---

Updated the invite acceptance error reason to explain that the email may already be active when an invite token is used.

Added users service tests to cover invalid invite acceptance for active and unknown users.
