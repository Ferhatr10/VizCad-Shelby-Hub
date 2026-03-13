# VizCad-Shelby CAD Hub

<div align="center">

![VizCad Banner](https://img.shields.io/badge/VizCad-Shelby%20CAD%20Hub-6C63FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6TTE2IDE3LjVsLTQgMi01LTIuNVY5bDUgMi41IDQtMnY4eiIvPjwvc3ZnPg==)

**Next-gen 3D collaboration and data marketplace — powered by Shelby decentralized hot storage**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-black?style=flat-square&logo=three.js)](https://threejs.org)
[![TanStack](https://img.shields.io/badge/TanStack-Start-FF4154?style=flat-square)](https://tanstack.com/start)
[![tRPC](https://img.shields.io/badge/tRPC-Typesafe-2596BE?style=flat-square)](https://trpc.io)
[![Aptos](https://img.shields.io/badge/Network-Aptos-00BFA5?style=flat-square)](https://aptoslabs.com)
[![Shelby](https://img.shields.io/badge/Storage-Shelby%20Protocol-FF6B35?style=flat-square)](https://shelby.network)
[![OCCT](https://img.shields.io/badge/Geometry-OpenCASCADE-4A90D9?style=flat-square)](https://dev.opencascade.org)
[![Status](https://img.shields.io/badge/Status-Blueprint-yellow?style=flat-square)]()

[Demo](#) · [Docs](#) · [Marketplace](#) · [Discord](#)

</div>

> **⚠️ This project is currently in the blueprint / pre-development stage.** This document describes the intended architecture, design decisions, and technical vision — no code has been shipped yet.

---

## Overview

**VizCad-Shelby CAD Hub** is a next-generation 3D collaboration and data marketplace designed to run terabytes of engineering data on top of **Shelby** — the first real-time decentralized hot-storage protocol in Web3, developed by Aptos Labs and Jump Crypto.

The core idea is straightforward: raw B-Rep engineering files (`.step`, `.iges`) are processed by the **OCCT (Open CASCADE Technology)** geometry engine into optimized polygon meshes and structured scene metadata. Those artifacts are stored on the **Shelby network** and streamed directly into a browser-side **Three.js** scene via the **DoubleZero** fiber-optic backbone — no geographic restrictions, no waiting for downloads, just sub-second streaming.

```
Raw CAD (STEP/IGES)  →  OCCT Processing  →  Shelby Hot Storage  →  Three.js Viewer
```

### Why VizCad-Shelby?

| Problem | Proposed Solution |
|---|---|
| Large CAD assemblies take gigabytes to share and distribute | Chunked and streamed directly from Shelby — no full download required |
| Centralized cloud storage is geographically constrained and expensive | Shelby's Global Namespace eliminates regional bottlenecks |
| DRM and licensing for 3D assets is a manual, error-prone process | Instant on-chain authorization via Aptos smart contracts |
| Real-time collaboration on engineering files lacks trust guarantees | Cryptographic Verifiable Reads on every revision via Shelby |

---

## Planned Features

### 🏎️ High-Performance Viewer
A browser-native render engine built on TanStack Start and Three.js. Rather than forcing users to download an entire assembly, the viewer is designed to stream geometry chunks progressively from Shelby's low-latency RPC nodes — opening massive models in seconds.

- Sub-second reads over the DoubleZero fiber network
- Progressive loading: scene tree first, geometry streamed behind it
- WebGL optimization via LOD (Level of Detail) and instanced rendering
- Native support for `.step` and `.iges` via the OCCT converter pipeline

### 🔗 Token-Gated Link Sharing
Sharing a CAD model should carry the same access controls as the original file. Every share link will be protected by Better Auth and Aptos wallet signatures, with DRM rights resolved in real time against Shelby's on-chain access contracts.

- Automatic access control based on NFT or token ownership
- Time-limited and use-limited link options
- Full on-chain audit log for every access event

### 🤝 Private Collaboration Workspaces
Teams working on the same assembly hierarchy need real-time synchronization with provable revision history. Private workspaces are planned to use tRPC WebSocket connections for live sync, with each revision cryptographically signed on Shelby.

- Real-time revision broadcasting over tRPC WebSocket
- Verifiable Reads: every revision is signed and auditable on-chain
- Live assembly hierarchy updates with automatic conflict resolution

### 🛒 Public Marketplace
A marketplace where engineers and designers can monetize their work — either as one-time viewable assets or full ownership transfers — settled on Aptos with its 600ms transaction finality.

- Pay-per-view: sell single-session access to a design
- Full ownership transfer: NFT-based permanent rights handoff
- Automatic royalty streaming to the original creator on every resale
- Discovery engine with filtering by category, format, and geometry size

---

## Proposed Tech Stack

### Frontend & Rendering

| Layer | Technology | Role |
|---|---|---|
| Framework | [TanStack Start](https://tanstack.com/start) + [Vite](https://vitejs.dev/) | SSR-capable, type-safe full-stack React framework |
| UI | React 18 + Tailwind CSS | Component layer |
| 3D Rendering | [Three.js](https://threejs.org/) + [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber) | WebGL scene management |
| 3D Helpers | [@react-three/drei](https://github.com/pmndrs/drei) | Controls, loaders, environment helpers |
| Data Sync | [tRPC](https://trpc.io/) | End-to-end type-safe RPC and WebSocket |
| Auth | [Better Auth](https://www.better-auth.com/) + Aptos Wallet | Wallet-based authentication |

### Backend & Geometry Processing

| Layer | Technology | Role |
|---|---|---|
| Geometry Engine | [OCCT (OpenCASCADE)](https://dev.opencascade.org/) | Industry-standard B-Rep kernel |
| Converter Service | Node.js / Rust | STEP/IGES → optimized mesh + JSON scene tree |
| Chunking Pipeline | Custom | Data partitioning optimized for Shelby ingestion |
| API Gateway | tRPC router | Type-safe endpoint definitions |

### Storage & Decentralized Infrastructure

| Layer | Technology | Role |
|---|---|---|
| Hot Storage | **Shelby Protocol** | Aptos Labs & Jump Crypto — real-time decentralized object storage |
| Erasure Coding | **Clay Codes** | Data integrity and fault-tolerance across Storage Providers |
| Network Fabric | **DoubleZero** fiber optic | Global low-latency data backbone |
| Coordination | **Aptos Blockchain** | SP auditing, slashing, micropayments |
| Compatibility | S3-compatible API | Standard object storage interface over Shelby |

---

## Architecture & Data Flow

### System Architecture Overview

```mermaid
graph TD
    A[👤 User / Engineer] -->|Upload raw CAD\n.stp / .iges| B(🖥️ Web Interface\nTanStack Start)

    B -->|File transfer| C[⚙️ Converter API]
    C -->|B-Rep parse| D{🔷 OCCT Engine}
    D -->|Optimized mesh| E[📐 Polygon Mesh Chunks]
    D -->|Scene metadata| F[🌲 Scene Tree / JSON]

    E --> G[🔴 Shelby RPC Node Layer]
    F --> G
    G -->|Clay Codes\nErasure Coding| H[(💾 Shelby Storage\nProviders)]
    H -.->|On-Chain Audit\n& Slashing| I{⛓️ Aptos\nCoordination Layer}
    G -.->|Blob Metadata\n& Access Control| I

    G -->|DoubleZero\nFiber Network| J(🔌 tRPC / S3-Compatible API)
    J --> K[🎮 Three.js Viewer\n@react-three/fiber]

    K --> L[🛒 Public Marketplace\nSmart Contracts]
    K --> M[🤝 Private Collaboration\ntRPC WebSocket]
    K --> N[🔗 Token-Gated Share\nBetter Auth + Aptos]

    style D fill:#4A90D9,color:#fff
    style G fill:#FF6B35,color:#fff
    style H fill:#FF6B35,color:#fff
    style I fill:#00BFA5,color:#fff
    style K fill:#1a1a2e,color:#fff
```

### Data Conversion Pipeline

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant W as 🖥️ Web Interface
    participant C as ⚙️ Converter API
    participant O as 🔷 OCCT Engine
    participant S as 🔴 Shelby Protocol
    participant A as ⛓️ Aptos Chain
    participant V as 🎮 Three.js Viewer

    U->>W: Upload STEP / IGES file
    W->>C: Transfer file
    C->>O: B-Rep parse & tessellate
    O-->>C: Optimized mesh + scene tree JSON
    C->>S: Partition into chunks & upload (Clay Codes)
    S->>A: Register blob metadata & access rules
    A-->>S: On-chain confirmation
    S-->>W: Return Blob ID + access token
    W-->>U: Viewer ready

    U->>W: Open CAD file
    W->>S: Request chunks by Blob ID (DoubleZero)
    S-->>V: Stream mesh chunks
    V-->>U: Three.js scene rendered ⚡
```

### Access Control Flow (Token-Gated)

```mermaid
flowchart LR
    A[User] -->|Connect Wallet| B(Better Auth)
    B -->|Aptos Wallet Sign| C{Aptos Smart Contract}
    C -->|Has Token / NFT?| D{Access Decision}
    D -->|✅ Authorized| E[Shelby RPC\nAccess Granted]
    D -->|❌ Unauthorized| F[Marketplace\nPurchase]
    F -->|Payment — 600ms finality| C
    E --> G[Three.js Viewer]
```

## License

[MIT License](LICENSE) — VizCad Contributors © 2025

---

## Acknowledgements

- [Aptos Labs](https://aptoslabs.com) — Shelby Protocol and the Aptos blockchain
- [Jump Crypto](https://jumpcrypto.com) — DoubleZero fiber infrastructure
- [Open CASCADE](https://dev.opencascade.org) — OCCT geometry kernel
- [Poimandres / pmndrs](https://github.com/pmndrs) — @react-three/fiber & drei
- [TanStack](https://tanstack.com) — TanStack Start framework

---

<div align="center">

**VizCad-Shelby** — *Engineering data should know no borders.*

[viz-cad.com](https://viz-cad.com) · [Twitter](#) · [Discord](#)

</div>
