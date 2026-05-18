---
author: beto.group
version: 1.3.2
id: fitness-explorer-8
name: FITNESS EXPLORER
description: An interactive body map navigator that maps SVG human anatomy layers to Obsidian content feeds, featuring dynamic query routing, multi-system toggle views, and persistent local states.
status: stable
complexity: intermediate
category:
  - Custom Views
  - Anatomy Explorer
  - Data Visualizer
compatibility:
  - Obsidian >=1.4.11
  - Datacore >=0.8.0
repository:
  - https://github.com/beto-group/FitnessExplorer
missing: []
resources:
  - assets/fitness_explorer.webp
  - assets/fitnessexplorer.clip.gif
type: DatacoreComponent
target: Datacore
security:
  - Sandboxed
storage:
  - LocalState
network: Offline
runtime: PureJS
entry_point: FITNESS EXPLORER.md
logic: src/index.jsx
---

This file contains the machine-readable packaging manifest and indexing properties for this component.
