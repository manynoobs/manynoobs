<p align="center">
  <img src="./assets/banner.svg" alt="Raymond — Systems, Full-Stack and Open-Data Engineer" width="100%" />
</p>

I build developer infrastructure, desktop systems libraries, and data-intensive web applications in Hong Kong. Most of my open-source work is extracted directly from production tools I ship and run every day.

---

### Systems & Core Libraries

| Repository | Language | What it solves |
| :--- | :--- | :--- |
| [**fsst-ts**](https://github.com/manynoobs/fsst-ts) | TypeScript | Byte-compatible FSST string compression for JavaScript with random-access decoding, property-based tests, and CLI. |
| [**swift-bounded-retry**](https://github.com/manynoobs/swift-bounded-retry) | Swift | Zero-dependency bounded exponential backoff, deadline-aware readiness gates, and storage preflight checks for macOS apps. |
| [**swift-atomic-staging**](https://github.com/manynoobs/swift-atomic-staging) | Swift | Transactional file staging, automatic rollback, and portable snapshot backups for desktop & CLI installers. |

---

### Products & Geospatial Platforms

| Repository | Stack | What it solves |
| :--- | :--- | :--- |
| [**openwhere**](https://github.com/manynoobs/openwhere) | TypeScript · Python | Site-selection map for Hong Kong restaurants combining 10 years of FEHD licence histories, shop lifespans, and competitor density. |
| [**orbit-x-growth**](https://github.com/manynoobs/orbit-x-growth) | Cloudflare Workers · D1 | Cloud-native publishing pipeline with two-stage LLM editorial review and scheduled delivery. |

---

### AI Agent Tooling & Automation

| Repository | Language | What it solves |
| :--- | :--- | :--- |
| [**agent-status-board**](https://github.com/manynoobs/agent-status-board) | Python | Zero-LLM terminal dashboard & JSON aggregator for monitoring concurrent coding-agent sessions with mtime caching. |
| [**agent-memory-recall**](https://github.com/manynoobs/agent-memory-recall) | Python | File-first Markdown frontmatter indexing and fuzzy keyword recall CLI for coding agents without vector-DB overhead. |
| [**prompt-card-eval**](https://github.com/manynoobs/prompt-card-eval) | Python | Blind A/B evaluation harness for measuring whether system-prompt changes actually improve output quality. |
| [**llm-cli-router**](https://github.com/manynoobs/llm-cli-router) | Python | Minimal stdin/stdout multi-provider CLI router with quota-exhaustion fallback (exit code 75) and 7-day token accounting. |
| [**macos-awake-guard**](https://github.com/manynoobs/macos-awake-guard) | Python | Prevents macOS `launchd` background jobs from failing during dark-wake cycles by gating on wake state, network readiness, and `caffeinate`. |
| [**agent-system-map**](https://github.com/manynoobs/agent-system-map) | Python · HTML | Generates an interactive dark-mode architecture map from a declarative registry of local scripts, hooks, and scheduled jobs. |

---

### Hong Kong Open-Data Toolkits

| Repository | Language | What it solves |
| :--- | :--- | :--- |
| [**hk-address-normalizer**](https://github.com/manynoobs/hk-address-normalizer) | Python | Bilingual Hong Kong street, building, floor (`G/F`, `M/F`), and shop-unit address parser and normalizer. |
| [**hk-fehd-licence-kit**](https://github.com/manynoobs/hk-fehd-licence-kit) | Python | Parses Hong Kong FEHD food-business licence snapshots and reconstructs shop survival and lifespan timelines. |
| [**hk-spatial-scraper**](https://github.com/manynoobs/hk-spatial-scraper) | Python | Modular client for Hong Kong public geospatial APIs (CSDI, GeoInfo/iGeoCom, OpenStreetMap) with GeoJSON normalization. |
| [**hk-commercial-rent-index**](https://github.com/manynoobs/hk-commercial-rent-index) | Python | Normalizes Hong Kong retail rental listings and government RVD reference indices into structured JSON/CSV. |

---

### Engineering Focus

- **Languages:** TypeScript, Python, Swift, SQL
- **Infrastructure:** Cloudflare Workers, D1, GitHub Actions, macOS `launchd` / SwiftPM
- **Practices:** Property-based and offline fixture testing, deterministic builds, zero-dependency core utilities
