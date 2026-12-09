# Target platform architecture

This evolving architecture treats core infrastructure and reusable low-code capabilities as the primary development focus. Financial engines and configured solutions are potential extensions.

```mermaid
flowchart BT
    L1["Layer 1 — Core Infrastructure"]
    L2["Layer 2 — Low-Code Platform Foundation"]
    L3["Layer 3 — Reusable Financial Business Engines"]
    L4["Layer 4 — Configurable Financial Business Solutions"]
    L1 --> L2
    L2 --> L3
    L2 --> L4
    L3 --> L4
```

Arrows show capabilities supplied to the next layer. A Layer 4 solution can use Layer 2 directly when generic configuration suffices.
