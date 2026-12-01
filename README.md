# Serverless-P2P-Workspace

# MESHBOARD // Serverless P2P CRDT Whiteboard & Code Editor

A zero-dependency, single-file multiplayer workspace combining an infinite 2D spatial whiteboard with a collaborative code editor. MESHBOARD runs entirely peer-to-peer over raw WebRTC DataChannels with copy-paste SDP and a built-in QR code encoder, requiring no signalling server, database, or backend infrastructure.

![WebRTC](https://img.shields.io/badge/Transport-Raw%20WebRTC%20P2P-22d3ee?style=flat-square)
![CRDT](https://img.shields.io/badge/Sync-RGA%20%2B%20LWW%20CRDT-818cf8?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Single%20File%20HTML-34d399?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-0f172a?style=flat-square)

> **Live Demo:** `https://chiragpandey14112006-gif.github.io/<your-repo-name>/` *(Rename `collab.html` to `index.html` for a root Pages URL, or append `/collab.html`)*

<!--
Open two browser windows side by side, click "Sync Local Tab", draw on the Quadtree grid,
edit code simultaneously, save a screenshot as `preview.png`, and uncomment below:
![MESHBOARD Live P2P Sync](preview.png)
-->

---

## Key Capabilities

* **RGA Sequence Text CRDT (`TextCRDT`):** Character-level Replicated Growable Array using Lamport `[clock, siteId]` identifiers, deterministic concurrent tie-breaking, tombstone deletions, and a causal pending queue that buffers out-of-order packets until parent operations arrive.
* **LWW-Element Whiteboard CRDT (`BoardCRDT`):** Last-Write-Wins shape state keyed by unique shape IDs with Lamport timestamp conflict resolution across freehand strokes, rectangles, arrows, sticky notes, and tombstoned erasures.
* **Quadtree Spatial Indexing (`Quadtree`):** Partitions a `65,536 x 65,536` infinite world (`[-32768, 32768]`, capacity `6`, max depth `10`) for viewport frustum culling and fast hit-testing during erasure, paired with a toggleable live subdivision overlay.
* **Anti-Entropy Sync Protocol (`SyncPeer`):** Wraps every text and board mutation in `{ origin, seq, op }` envelopes tracked by a packet log and version vector. Peers exchange `hello` key sets on connect and reconcile missing operations via `diffSince()` to guarantee convergence even after dropped or reordered packets.
* **Serverless WebRTC + Built-In QR Encoder (`QRCode`):** Compresses WebRTC Offer/Answer SDP payloads into compact JSON (retaining ICE credentials, DTLS fingerprint, setup role, and up to 4 UDP candidates) and renders scannable ISO/IEC 18004 Byte-Mode QR codes (Versions 1 to 25, ECC-L, GF(256) Reed-Solomon) from scratch on an HTML5 Canvas.
* **Instant Multi-Tab Local Sync:** Built-in `BroadcastChannel` bridge lets you test real-time convergence across multiple tabs on one machine with a single click.

---

## System Architecture

```text
Local User Input (Canvas Tools / Code Textarea)
        │
        ├──► BoardCRDT (LWW-Element Map + Quadtree Spatial Index)
        └──► TextCRDT  (RGA Sequence + Causal Pending Buffer)
                    │
                    ▼
        SyncPeer (Envelope Log + Version Vector + diffSince Anti-Entropy)
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
Raw WebRTC DataChannel    BroadcastChannel
(Compact SDP / QR Code)   (Same-Origin Multi-Tab Demo)
        │                       │
        └───────────┬───────────┘
                    ▼
      Remote Peer Idempotent Merge -> Guaranteed Convergence
```

### Core Engine Modules (`window.COLLAB_CORE`)

The core algorithms live inside an isolated `<script id="collab-core">` block and export directly to `globalThis.COLLAB_CORE`, allowing headless automated testing outside the DOM:

| Module | Data Structure / Algorithm | Responsibility |
| :--- | :--- | :--- |
| **`TextCRDT`** | RGA linked sequence + causal `pending` queue | Convergent text edits under concurrent and out-of-order delivery |
| **`BoardCRDT`** | LWW-Element Map + Lamport clock | Conflict-free vector shape upserts and tombstone deletions |
| **`Quadtree`** | 4-way spatial tree (`capacity=6`, `maxDepth=10`) | Viewport culling, eraser hit queries, and grid visualisation |
| **`SyncPeer`** | Sequence envelopes + `diffSince()` anti-entropy | State reconciliation on reconnect and dropped-packet recovery |
| **`QRCode`** | ISO/IEC 18004 Byte Mode + Reed-Solomon GF(256) | Zero-dependency QR matrix generation (Versions 1 to 25, ECC-L) |
| **`compactSdp` / `expandSdp`** | Minimal SDP JSON serialiser | Shrinks WebRTC offers/answers to fit QR codes and clipboard shares |

---

## Whiteboard & Editor Controls

| Control / Input | Action |
| :--- | :--- |
| **Pen / Rect / Arrow / Note** | Draw vector strokes, shapes, directional arrows, or labelled sticky notes |
| **Pan / Middle-Click Drag** | Pan across the infinite canvas |
| **Scroll Wheel** | Smooth camera zoom (`0.15x` to `6.00x`) |
| **Erase** | Spatial Quadtree hit-query (`24 x 24` box) to tombstone-delete shapes |
| **Quadtree Grid** | Toggle live rendering of Quadtree node boundaries |
| **Reset View** | Recentre camera to `(0, 0)` at `1.00x` zoom |
| **Sync Local Tab** | Activates `BroadcastChannel('meshboard-local-sync')` across open tabs |

---

## Serverless WebRTC Handshake (Device-to-Device)

MESHBOARD uses Google's public STUN server (`stun:stun.l.google.com:19302`) for NAT traversal with manual SDP/QR exchange:

1. **Peer A:** Click **1. Create Offer**, then copy the compact SDP JSON (or let Peer B scan the QR code).
2. **Peer B:** Paste Peer A's Offer into the SDP box and click **2. Paste Offer -> Answer**, then send the generated compact Answer back to Peer A.
3. **Peer A:** Paste Peer B's Answer into the SDP box and click **3. Apply Answer**. Once ICE connects, the `meshboard` DataChannel opens and triggers an automatic anti-entropy sync.

---

## Quick Start

### Run Locally
No build step, npm packages, or server required:

```bash
git clone [https://github.com/chiragpandey14112006-gif/](https://github.com/chiragpandey14112006-gif/)<your-repo-name>.git
cd <your-repo-name>
```

Open `collab.html` in two browser tabs, click **Sync Local Tab** in both tabs, and edit simultaneously to watch the RGA CRDT and Quadtree spatial canvas converge in real time.

### Deploy on GitHub Pages
1. Rename `collab.html` to `index.html` (optional, for a clean root URL).
2. Open repository **Settings > Pages**.
3. Set **Source** to **Deploy from a branch** (`main`, `/root`) and click **Save**.

---

## Roadmap for Next Iterations

* **Automated Chaos Test Harness:** Import `COLLAB_CORE` into a Node.js script to fuzz 5+ simulated peers with 30% packet loss, duplicate delivery, and shuffled timestamps, proving 100% bit-for-bit convergence.
* **Presence & Remote Cursors:** Broadcast ephemeral pointer coordinates and editor caret selections over an unordered WebRTC DataChannel.
* **Persistent Local Storage:** Snapshot the `SyncPeer` packet log to `IndexedDB` so workspaces survive page reloads and resync cleanly upon reconnecting.
* **Camera QR Scanner:** Add `BarcodeDetector` / `getUserMedia` decoding so mobile and desktop peers can complete the Offer/Answer handshake purely via webcam without copy-pasting.
