---
mpp: patch
---

Fixed `SessionMethod::stream_check` ending every SSE and WebSocket stream on a TIP-20 channel precompile session before its first value, because it read the channel with the legacy escrow's `getChannel(bytes32)`, which the precompile does not have.
