<h1 align="center">Hi, I'm Miracle Okolo 👋</h1>

<p align="center">
  <b>Software Engineer · Applied AI, Full-Stack &amp; Mobile</b><br/>
  LLM agents · RAG · MCP · Python · TypeScript · Flutter · London, UK
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/miracle-okolo-bb2133183"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:okolomiracle101000@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="#open-source-flutter-packages"><img src="https://img.shields.io/badge/pub.dev-6%20packages-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="pub.dev packages"/></a>
</p>

---

## About me

AI and full-stack engineer who builds LLM agents with real evaluation behind them, and the production apps that put them in front of users. 7 years of Flutter experience (4 commercial), now shipping agent systems in Python and TypeScript.

- Currently **Software Engineer at [Colnect](https://colnect.com)**, across 12+ live iOS and Android apps, and **Principal Software Engineer (Mobile) at DIFY** (part-time).
- Built **[finance-agent](https://github.com/miracle101000/finance-agent)**, a local LangGraph compliance agent over 5.7M UK company records with an MCP server and a LangSmith eval harness.
- Built **NkowaAI**, a Claude agent that turns plain-English KYC/KYB requests into verification workflows across 71 tools in 7 African countries (private repo).
- Built **[Fendo](https://fendomoney.com)**, a payments platform that processed live transactions: double-entry ledger, 173 row-level security policies, idempotent payments.
- **MSc in Data Science with Distinction** from the University of Greenwich.
- Open to applied-AI, full-stack and mobile roles: hybrid or on-site in London, or remote.

## Applied AI

| Project | What it does | Stack |
| --- | --- | --- |
| **[finance-agent](https://github.com/miracle101000/finance-agent)** | Local-first compliance analyst over a 5.7M-row Companies House warehouse plus regulatory PDFs. Hybrid retrieval in Qdrant (dense + BM25, rank fusion), MCP server, FastAPI + SSE, per-user memory, LangSmith evals (21/21 tool selection, LLM faithfulness judge), read-only SQL guard, quarantined uploads, Docker | Python · LangGraph · Ollama · DuckDB · Qdrant |
| **NkowaAI** *(private)* | Claude agent chaining 71 verification tools across 7 African countries, streamed live to React. MCP server over stdio + HTTP with bearer auth, allowlist and audit log; CI-gated eval harness (41/41); prompt caching on a ~13.7k-token prefix; per-request cost/latency tracking; AES-256-GCM keys; HMAC-verified payment webhooks | TypeScript · Claude API · React · Firebase |
| **On-device ML @ Colnect** | Customised YOLO Nano running live inference on iOS and Android through a cross-platform plugin; company SDK wrapping inference; Flutter FFI bindings into Rust + OpenCV for live image processing | Flutter · Swift · Kotlin · Rust · TFLite |

## Highlights

- **Evaluation-first AI:** CI-gated eval harnesses that score tool choice, extracted identifiers and faithfulness — 41/41 on NkowaAI's latest run, 21/21 tool selection on the finance agent — with failures blocking releases.
- Cut weekly release time **from 2 hours to 20 minutes** by automating release pipelines across 12 iOS and Android apps (Fastlane, Bitbucket Pipelines, Xcode Cloud, Jira REST API).
- Built a cross-platform plugin running an **on-device YOLO object-detection** model — first live inference on Android — then the company SDK around it.
- Designed a **120-table PostgreSQL schema** with a double-entry ledger, 173 row-level security policies and idempotent payment processing for Fendo.
- Refactored a legacy FinTech app to MVVM, **cutting crashes by 25%**; KYC and biometric flows passed a third-party security audit with zero findings.
- Shipped **HeartifyNovel** to 50,000+ users with 65% 30-day retention.

## Open-source Flutter packages

~6k combined monthly downloads on pub.dev.

| Package | What it does | pub.dev |
| --- | --- | --- |
| [flutter_native_ml](https://github.com/miracle101000/flutter_native_ml) | Runs on-device ML through the native runtimes: Core ML on iOS and LiteRT / TensorFlow Lite on Android | [![pub](https://img.shields.io/pub/v/flutter_native_ml.svg)](https://pub.dev/packages/flutter_native_ml) |
| [advanced_haptics](https://github.com/miracle101000/advanced_haptics) | Plays custom haptic patterns, including Apple Core Haptics `.ahap` files, through one API for Android and iOS. 1.4k+ monthly downloads | [![pub](https://img.shields.io/pub/v/advanced_haptics.svg)](https://pub.dev/packages/advanced_haptics) |
| [motion_core](https://github.com/miracle101000/motion_core) | Gives one fast stream of fused device-motion data from the native sensor APIs | [![pub](https://img.shields.io/pub/v/motion_core.svg)](https://pub.dev/packages/motion_core) |
| [flutter_geo_hash](https://github.com/miracle101000/GeoHash) | Encodes geohashes and runs radius queries for Firestore, matching Firebase's geofire-common. 4k+ monthly downloads | [![pub](https://img.shields.io/pub/v/flutter_geo_hash.svg)](https://pub.dev/packages/flutter_geo_hash) |
| [magic_map](https://github.com/miracle101000/magic_map) | Reads and writes nested Dart maps and lists by path with type checks, like lodash `get`/`set` for Dart | [![pub](https://img.shields.io/pub/v/magic_map.svg)](https://pub.dev/packages/magic_map) |
| [drawing_animation_plus](https://github.com/miracle101000/drawing_animation_plus) | Animates SVGs and `Path`s as if they were being drawn; a maintained fork of drawing_animation | [![pub](https://img.shields.io/pub/v/drawing_animation_plus.svg)](https://pub.dev/packages/drawing_animation_plus) |

Also: **[flap](https://github.com/miracle101000/flap)**, a Rust tool that generates Dart/Flutter API clients from OpenAPI specs, and **[FlutterSwiftUI](https://github.com/miracle101000/FlutterSwiftUI)**, SwiftUI components with a Flutter-style API.

## Experience

| Role | Company | When | Highlight |
| --- | --- | --- | --- |
| Principal Software Engineer (Mobile, part-time) | DIFY | Dec&nbsp;2026&nbsp;⁠–⁠&nbsp;present | Driving-lesson booking platform: Stripe payments, Google Maps, Firebase |
| Software Engineer — Mobile, AI &amp; Release Systems | [Colnect](https://colnect.com) | Jul&nbsp;2025&nbsp;⁠–⁠&nbsp;present | On-device YOLO detection plugin + company inference SDK; release automation cut weekly releases 83% (2h → 20min) across 12+ apps |
| Mobile Developer (contract) | eTranzact PLC | Apr&nbsp;2025&nbsp;⁠–⁠&nbsp;Sep&nbsp;2025 | ~25% fewer crashes after an MVVM refactor; security audit passed with zero findings |
| Flutter Engineer (part-time) | LePal.ai | Jul&nbsp;2024&nbsp;⁠–⁠&nbsp;Nov&nbsp;2024 | Design-led UI and 60 fps animations for a mental-health app |
| Freelance Flutter Engineer | Self-employed | Dec&nbsp;2022&nbsp;⁠–⁠&nbsp;Mar&nbsp;2025 | HeartifyNovel on Google Play: 50,000+ users, 65% 30-day retention |
| Mobile Cross-Platform Developer | Uniccon Group | Mar&nbsp;2023&nbsp;⁠–⁠&nbsp;Feb&nbsp;2024 | KYC, biometrics and wallets in FinTech apps; Most Innovative Staff of the Year 2023 |

## Skills

- **AI:** LLM agents and tool calling, Claude API, LangGraph, LangSmith, RAG and hybrid retrieval, MCP servers, Ollama, Qdrant, prompt caching
- **Full-stack & data:** TypeScript, Python, FastAPI, PostgreSQL, Supabase (RLS, edge functions, pg_cron), DuckDB, REST, Firebase / Firestore
- **Mobile:** Flutter, Dart, Swift / SwiftUI, Kotlin, Objective-C
- **On-device AI:** Core ML, LiteRT / TensorFlow Lite, YOLO, Core Haptics, CoreMotion
- **Delivery:** Docker, Fastlane CI/CD, Bitbucket Pipelines, Xcode Cloud, App Store & Google Play releases
- **Also:** Rust, gRPC

## Education

<table>
  <tr>
    <td align="center" width="80"><img src="assets/university-of-greenwich.jpeg" height="56" alt="University of Greenwich logo"/></td>
    <td><b>MSc Data Science, Distinction</b><br/>University of Greenwich, London</td>
    <td>Aug&nbsp;2025&nbsp;⁠–⁠&nbsp;Sep&nbsp;2026</td>
  </tr>
  <tr>
    <td align="center" width="80"><img src="assets/nanjing-university-of-science-and-technology.png" height="56" alt="Nanjing University of Science and Technology logo"/></td>
    <td><b>BSc Computer Software Engineering</b><br/>Nanjing University of Science and Technology, China</td>
    <td>Sep&nbsp;2018&nbsp;⁠–⁠&nbsp;Jun&nbsp;2022</td>
  </tr>
</table>
