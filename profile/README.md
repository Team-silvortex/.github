# Team Silvortex

**Open systems for scientific computing, creative software, and human–AI collaboration.**

We build programmable infrastructure that turns ideas into **executable, inspectable, and reproducible work**. Our projects span finite-element research, network debugging, application and game authoring, agent-facing semantic interfaces, collaborative systems, and heterogeneous compilation.

Team Silvortex is a **portfolio of connected projects**, not a finished all-in-one product. Each repository has its own contracts, license, tests, and release lifecycle. We favor working prototypes, reproducible evidence, and explicit limitations over feature claims that outrun implementation.

## Current development snapshot

*Repository source and documentation reviewed on December 3, 2026. Source checkpoints, local installations, pre-releases, and publicly distributed releases are different kinds of evidence.*

| Project | Current recorded line | What that means |
| --- | --- | --- |
| [Kyuubiki](https://github.com/Team-silvortex/kyuubiki) | **daji 3.8.5** [source checkpoint](https://github.com/Team-silvortex/kyuubiki/commit/94b64bfeb7a38c1f7b61a9451668a3abb6d2ba27) | Adds panel boundary-condition authoring and verification examples. The [lab operator card](https://github.com/Team-silvortex/kyuubiki/blob/main/docs/lab-workbench-rc1-card.html) still targets **3.8.4 RC1**; the [stable package baseline](https://github.com/Team-silvortex/kyuubiki/blob/main/releases/index.json) remains **3.7.8**. |
| [Gewyvern](https://github.com/Team-silvortex/gewyvern) + [Leserpent](https://github.com/Team-silvortex/gewyvern/blob/main/LESERPENT.md) | **2.7.x** source line ([2.7.4 checkpoint](https://github.com/Team-silvortex/gewyvern/commit/929a986489bfe39c60a1695c7470fafd6595a55d)) | Updates development packaging and configuration compatibility. [Workspace version metadata](https://github.com/Team-silvortex/gewyvern/blob/main/Cargo.toml) remains **2.7.0**; the latest non-prerelease remains [v2.0.0](https://github.com/Team-silvortex/gewyvern/releases/tag/v2.0.0). |
| [NuisLang](https://github.com/Team-silvortex/nuislang) | **beta-0.19.6** [source checkpoint](https://github.com/Team-silvortex/nuislang/commit/06f729b552e67eee164ca7f6366a7f1397508eaa) | Extends the bounded ns-nova session evidence for frame completion and failure handling. Headless checks do not establish native OS window presentation; compiler self-hosting is still in progress. |
| [LeseLang](https://github.com/Team-silvortex/leselang) | **0.2.5** [source](https://github.com/Team-silvortex/leselang/blob/main/STATUS.md) | Adds a catalog-driven workflow across two explicitly authorized browser tabs and session logs that correlate verification with VM effects. |
| [Viento Studio](https://github.com/Team-silvortex/viento-studio) | **0.3.2** [source](https://github.com/Team-silvortex/viento-studio/blob/main/docs/STATUS.md) | Adds selection of named animation clips during behavior creation and scoped LeseLang authoring proposals. No new installer is documented; the verified Linux installation baseline remains **0.2.0**. |
| [Cyanrex](https://github.com/Team-silvortex/cyanrex-lab) | **0.6.9** [source](https://github.com/Team-silvortex/cyanrex-lab/blob/main/docs/en/project-status.md) | Adds scoped Session body saving to the separate platform host, behind two flags that are off by default. General collaboration and deployed acceptance remain pending. |
| [Suzaku Map](https://github.com/Team-silvortex/Suzaku-map) | **0.10.7** [source checkpoint](https://github.com/Team-silvortex/Suzaku-map/commit/2b927fe4b8709524d4af3e01f110e0cab1b36167); **0.10.6** [Linux Alpha](https://github.com/Team-silvortex/Suzaku-map/releases/tag/v0.10.6) | Adds offline LeseLang and headless tooling in source. The documented Linux download remains the 0.10.6 alpha for Ubuntu/IBus. |

For up-to-date behavior, consult each project's README, status documents, release notes, and validation records. A version-named commit by itself does **not** prove packaging, installation, hardware qualification, or public distribution.

## Our projects

### [Kyuubiki](https://github.com/Team-silvortex/kyuubiki) — programmable scientific work

**A FEM workstation, customizable research workflow system, and distributed execution environment.**

Kyuubiki combines visual modeling and result inspection with an engine, operators, TaskIR-based workflows, an Orchestra control plane, and execution Agents. Researchers can organize their **own** processes rather than being limited to a fixed catalog of official workflows. Rust, Python, and Elixir headless SDK paths support tool and AI-agent integration without requiring GUI automation.

The goal is a **Blender-like environment for FEM research**: interactive where inspection helps, headless where repeatability matters, and extensible through explicit contracts. Current work focuses on bounded research journeys, recovery and provenance, numerical checks, and preparation for real-world validation. A successful model API connection is not evidence of independent scientific correctness.

[Project and documentation](https://github.com/Team-silvortex/kyuubiki) · [Current evidence ledger](https://github.com/Team-silvortex/kyuubiki/blob/main/docs/current-line.md)

### [Gewyvern](https://github.com/Team-silvortex/gewyvern) + [Leserpent](https://github.com/Team-silvortex/gewyvern/blob/main/LESERPENT.md) — network diagnosis and control

**Linux/eBPF-oriented protocol debugging, deterministic reports, and multi-instance management.**

Gewyvern turns bounded network observation into structured flow reconstruction, reason chains, and replayable JSON/HTML reports and runtime APIs. Its registered protocol packages and GewyLang tooling give debugging sessions a programmable surface. Leserpent adds a cross-platform management layer for independent runtime authorities and their instances.

The 2.7.x work continues to improve failure visibility, persistence, interruption handling, and field validation. The live collector, protocol model, remote control path, and host/device acceptance each have distinct boundaries; simulated facts and replay fixtures do not certify arbitrary production traffic.

[Gewyvern](https://github.com/Team-silvortex/gewyvern) · [Leserpent](https://github.com/Team-silvortex/gewyvern/blob/main/LESERPENT.md) · [Field validation](https://github.com/Team-silvortex/gewyvern/blob/main/docs/field-validation.md)

### [NuisLang](https://github.com/Team-silvortex/nuislang) — heterogeneous software production

**An AOT-first systems language and toolchain organized around NIR, YIR, registered Nustar backends, Nsld, and explicit execution contracts.**

Nuis explores a common semantic foundation for CPU, shader, kernel, data, network, and other defined compute domains. Its current application-led development uses **ns-nova image and interactive-session workloads** to expose compiler/runtime gaps, verify bounded hardware-backed paths, and guide staged compiler self-hosting.

The longer-range research agenda has five connected architectural themes:

1. **Contract-based extensibility:** YIR semantics and registered backends rather than a monolithic collection of device-specific rules.
2. **Formal verification:** Vulpoya and a future FVaarch64/FCPU path for properties with explicit specifications and trust assumptions.
3. **Bounded time and failure behavior:** temporal budgets, causality, cancellation, circuit breaking, and controlled degradation.
4. **Space–time compute unification:** a Data Fabric direction spanning heterogeneous calls, data movement, and cross-node state transitions.
5. **Hot-path synchronous folding:** reducing asynchronous state-machine overhead where equivalence and admission constraints permit it.

**These are architectural commitments and research directions, not five universally shipped features.** Nuis remains AOT-first; future JIT and dynamic execution work in yalivia is a separate layer. Native CPU callback coverage, provider-backed rendering, and self-hosting each have explicit acceptance limits.

[Toolchain](https://github.com/Team-silvortex/nuislang) · [Current mainline](https://github.com/Team-silvortex/nuislang/blob/main/docs/current-mainline-map.md) · [Capability snapshot](https://github.com/Team-silvortex/nuislang#capability-snapshot)

### [LeseLang](https://github.com/Team-silvortex/leselang) — semantic interfaces for agents

**An embeddable agent-control language, compiler, and interpreted bytecode VM.**

Instead of guessing GUI coordinates, a host can expose typed operations and task semantics. An agent can inspect the contract, generate a LeseLang program, request authorized effects, and check observed results. The runtime keeps an explicit **poll → authorize → dispatch → accept** boundary, with application authority remaining in the host.

The independent repository includes Rust embedding, JavaScript/TypeScript integration, .NET host examples, and bounded reference GUI hosts. Integration into Nuis-native applications is a direction, not a blanket claim that every GUI framework already implements the protocol.

[Start with LeseLang](https://github.com/Team-silvortex/leselang) · [Current status](https://github.com/Team-silvortex/leselang/blob/main/STATUS.md)

### [Viento Studio](https://github.com/Team-silvortex/viento-studio) — structured creative authoring

**An experimental IDE for original worlds, characters, narratives, and interactive applications.**

Viento currently supports structured project assets, object projections, scene authoring, behavior bindings, media resources, reviewable changes, and exportable backend projects. A Godot 4 path tests 2D composition and execution; a separate limited Bevy headless path checks interface boundaries.

The longer-term direction is a NuisLang/ns-nova/yalivia-native creative environment. Today it is **not** a fully integrated Nuis IDE, finished general-purpose game engine, or standalone game distribution pipeline.

[Studio](https://github.com/Team-silvortex/viento-studio) · [Current capabilities](https://github.com/Team-silvortex/viento-studio/blob/main/docs/STATUS.md)

### [Cyanrex](https://github.com/Team-silvortex/cyanrex-lab) — collaboration and technical education

**A self-hosted teaching environment evolving toward a general task-and-artifact collaboration system.**

The existing browser application supports eBPF learning workflows and teacher-managed execution on trusted Linux environments. Local Task drafts, a separate low-privilege platform host, and scoped content-transfer components form a staged foundation for broader workspaces, artifacts, runs, and reviews.

These paths have different persistence and authorization boundaries. The current release should not be mistaken for a deployed multi-user agent orchestration service.

[Cyanrex](https://github.com/Team-silvortex/cyanrex-lab) · [Project status](https://github.com/Team-silvortex/cyanrex-lab/blob/main/docs/en/project-status.md)

### [Suzaku Map](https://github.com/Team-silvortex/Suzaku-map) — local-first writing

**An IBus input method for drafting, revising, and committing continuous text.**

Suzaku provides word and sentence candidates, Chinese Pinyin, English completion, basic Japanese input fallback, and optional local/cloud model assistance. The published 0.10.6 Alpha targets a specific Linux desktop baseline; broader platform support remains experimental.

[Repository and downloads](https://github.com/Team-silvortex/Suzaku-map) · [Getting started](https://github.com/Team-silvortex/Suzaku-map/blob/main/docs/users/getting-started.md)

## How the ecosystem fits

The division of responsibility is intentional:

- **Kyuubiki** provides scientific research and distributed execution workflows.
- **Gewyvern and Leserpent** support network diagnosis, protocol analysis, and multi-instance control.
- **Viento Studio** structures creative application authoring.
- **NuisLang** develops the compiler, backend, and runtime contracts for heterogeneous applications.
- **LeseLang** provides a typed semantic control surface for humans, tools, and AI agents.
- **Cyanrex** develops shared task/artifact coordination, starting from technical education.
- **Suzaku Map** explores local-first, model-optional text input.

Cross-project integration is incremental. Shared accounts, hosted distribution, and commercial services have separate trust and ownership boundaries; they do not redefine the local capabilities of the open-source projects.

[Sirius](https://github.com/Team-silvortex/sirius), Nuis OS, and spatial/XR systems are **long-term platform goals**, not products that users should assume are available today.

## Engineering principles

- **Science before slogans.** Propose hypotheses, run experiments, measure real workloads, and correct claims when evidence disagrees.
- **Contracts before magic.** Model data, ownership, authorization, resource lifetime, and observable effects explicitly.
- **Inspectable AI collaboration.** A model proposal is neither execution permission nor a proof of correctness.
- **Clear maturity boundaries.** Separate implemented source, bounded tests, installed artifacts, public releases, and future designs.
- **Open participation.** We value reproducible issues, targeted tests, real application workloads, technical review, and documentation.

## Explore and contribute

Choose the repository closest to your task. Its contribution rules, license, security reporting channel, documentation, and current tests are authoritative for that project.

We welcome constructive engineering feedback, reproducible reports, and focused contributions that make these systems more reliable and useful.
