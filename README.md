SentinelGraph — Real-Time Financial Fraud & Money-Laundering Ring Detector

 Problem Statement
Digital payment networks and retail banks process massive volumes of peer-to-peer (P2P) and merchant transactions every day. While traditional rule-based fraud systems catch isolated anomalies—such as a single unusually large transfer—they frequently miss coordinated networks acting together to disguise illicit funds through layering, smurfing, and mule chains. **SentinelGraph** solves this by analyzing multi-hop transaction relationships and temporal flow patterns in real time to surface, isolate, and freeze coordinated fraud rings before funds exit the network.

---

features
- **Interactive 60fps Force-Directed Network Graph**:
  - Real-time HTML5 Canvas topology mapping accounts by risk tier (*Clean*, *Watchlist*, *Ring Member* with pulsing crimson alerts, and *Frozen*) alongside animated money-flow particles.
  - Interactive node dragging, pan/zoom viewport controls, and a one-click **Isolate Flagged Rings Only** filter.
- **Multi-Pattern Graph Detection Engine**:
  - **Circular Layering (`A → B → C → A`)**: Depth-First Search (DFS) cycle detection flagging round-trip fund laundering loops.
  - **Fan-In Smurfing (Structuring)**: Detects multiple distinct source accounts funneling sub-threshold deposits into a single aggregator account within a short time window.
  - **Mule Dispersion (Fan-Out)**: Identifies central accounts rapidly splitting lump sums across multiple downstream mule wallets.
  - **Rapid Pass-Through Chains**: Flags accounts forwarding incoming funds within seconds with minimal balance retention.
- **Live Stream & Scenario Injection Controls**:
  - Play/pause real-time transaction simulation with `1x`, `3x`, and `5x` velocity controls.
  - One-click **Inject Ring Pattern** bursts and a **Manual Transfer** form to test custom edges and close loops live.
- **Investigation & Compliance Workflow**:
  - Click any account node or alert card to inspect incoming/outgoing transfers, risk scores, and connected ring peers, freeze compromised accounts, or generate and copy a formatted **Suspicious Activity Report (SAR)**.

---

 Tech Stack
- **Frontend**: HTML5, HTML5 Canvas 2D API, Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS (via CDN) & Custom CSS animations
- **Icons & Typography**: Inline SVG Icons, Inter & JetBrains Mono Google Fonts

---live
https://sentinel-graph-thp5.vercel.app/

## How to Run Locally

1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/kprajanya2007-cloud/sentinel-graph.git](https://github.com/kprajanya2007-cloud/sentinel-graph.git)
   cd sentinel-graph
