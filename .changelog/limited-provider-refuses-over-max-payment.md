---
mpp: patch
---

Fixed `LimitedProvider` skipping an offer over `max_payment` or in an asset no limit names: the selected offer now fails with `Payment limit exceeded` before anything is signed, as mppx does, instead of falling back to another offer, failing with `No method found`, or returning a later `402` as the response.
