# 🛠️ Contributing to Fitness Explorer

Welcome! This document outlines the core developer standards, hierarchical state management, and compilation guidelines required to maintain the advanced implementation of the Fitness Explorer.

---

## 🏛️ Core Architecture Pillars

1.  **Interactive Anatomical Body Map**:
    *   Renders multi-layered SVG human anatomy diagrams (Muscles, Systems, Organs) as the primary dashboard selection interface.
    *   Ensure all distinct anatomical groups have appropriate hover, scaling, and interactive mouse-event bindings.
2.  **Dynamic Content Routing**:
    *   Clicking a body part hotspot triggers a query via `dc.useQuery` to dynamically discover files matching `GROUPNAME.enigmas..md` conventions inside the vault.
    *   Fails gracefully to a standardized `EmptyView` if no target content file is discovered.
3.  **Anti-Bleed Style Isolation**:
    *   All component styles must be declared using inline CSS tokens or styled scopes to ensure full themes and custom community stylesheets never bleed into active Obsidian views.
4.  **Zero-Dependency Ecosystem**:
    *   Always utilize native React hooks (`useState`, `useMemo`, `useEffect`, `useRef`) provided dynamically by the `dc` host environment to maintain high performance.

---

## 🚀 Local Compilation & Developer Loop

*   **Logic Entry Point**: All component render pipelines reside in `src/index.jsx`.
*   **Hot Reload Trigger**: During development, press the reload button inside the Obsidian UI or flush the view cache via `dc.app.workspace.activeLeaf.rebuildView()`. This automatically flushes the module tree cache and updates your explorer layout instantly without a full system restart.
