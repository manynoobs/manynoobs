<p align="center">
  <img src="./assets/banner.svg" alt="Raymond — Systems, Full-Stack and Open-Data Engineer" width="100%" />
</p>

Systems, desktop, and full-stack engineer in Hong Kong. I build low-overhead developer tools, Swift macOS utilities, compression libraries, and geospatial data pipelines — most of my open-source work is extracted directly from production systems I ship and run daily.

---

### Featured Projects

| Project | Stack | Problem & Engineering |
| :--- | :--- | :--- |
| [**codex-model-guard**](https://github.com/manynoobs/codex-model-guard) | SwiftUI · TypeScript · Bun | Detects silent Codex model downgrades (`Astra 6.3` vs cheaper models) via JSON-RPC trace parsing and statistical number-bias fingerprinting. Ships a native macOS floating gadget, 5-OS GitHub Actions release binaries, and one-click session recovery without touching existing chats. |
| [**fsst-ts**](https://github.com/manynoobs/fsst-ts) | TypeScript | Byte-compatible implementation of FSST string compression for JavaScript/TypeScript with random-access decoding, property-based testing, and a CLI. |
| [**openwhere**](https://github.com/manynoobs/openwhere) | TypeScript · Python | Site-selection map for Hong Kong restaurants combining 10 years of FEHD licence records, reconstructed shop lifespans, and competitor density. |
| [**swift-atomic-staging**](https://github.com/manynoobs/swift-atomic-staging) | Swift | Transactional file staging, atomic directory publication, automatic rollback, and encrypted snapshot backups for macOS apps and CLI installers. |

---

### AI Agent & Developer Tooling

| Repository | Language | What it solves |
| :--- | :--- | :--- |
| [**agent-status-board**](https://github.com/manynoobs/agent-status-board) | Python | Zero-LLM local terminal dashboard and JSON aggregator for monitoring concurrent coding-agent sessions with `mtime` caching. |
| [**agent-memory-recall**](https://github.com/manynoobs/agent-memory-recall) | Python | File-first Markdown frontmatter indexing and fuzzy keyword recall CLI for coding agents without vector-DB overhead. |
| [**macos-awake-guard**](https://github.com/manynoobs/macos-awake-guard) | Python | Prevents macOS `launchd` background jobs from failing during dark-wake cycles by gating on wake state, network readiness, and `caffeinate`. |
| [**orbit-x-growth**](https://github.com/manynoobs/orbit-x-growth) | Cloudflare Workers · D1 | Cloud-native publishing pipeline with two-stage LLM editorial review and scheduled delivery. |

---

### Systems & Hong Kong Open-Data Libraries

| Repository | Language | What it solves |
| :--- | :--- | :--- |
| [**swift-bounded-retry**](https://github.com/manynoobs/swift-bounded-retry) | Swift | Zero-dependency bounded exponential backoff, deadline-aware readiness gates, and storage preflight checks for macOS apps. |
| [**hk-address-normalizer**](https://github.com/manynoobs/hk-address-normalizer) | Python | Zero-dependency bilingual Hong Kong street, building, floor (`G/F`, `M/F`), and shop-unit address parser and normalizer. |
| [**hk-fehd-licence-kit**](https://github.com/manynoobs/hk-fehd-licence-kit) | Python | Parses Hong Kong FEHD food-business licence snapshots and reconstructs shop survival and lifespan timelines. |
| [**hk-spatial-scraper**](https://github.com/manynoobs/hk-spatial-scraper) | Python | Modular client for Hong Kong public geospatial APIs (CSDI, GeoInfo/iGeoCom, OpenStreetMap) with GeoJSON normalization. |

---

### Core Stack & Practices

- **Languages:** TypeScript, Swift, Python, SQL
- **Platforms & Infra:** macOS (AppKit / SwiftUI / `launchd`), Cloudflare Workers & D1, GitHub Actions multi-OS CI/CD
- **Testing & Delivery:** Property-based and offline mock-server integration tests, deterministic single-file cross-platform builds, zero-dependency core libraries
