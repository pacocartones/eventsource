---
'eventsource': patch
---

Report a custom `fetch` that throws instead of returning a rejected promise as a failed request. It used to escape the constructor, or the reconnect timer, which left the connection stuck in `CONNECTING`.
