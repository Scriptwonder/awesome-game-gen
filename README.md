# Awesome Game Generation & Evaluation 
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated reading list of papers tracking the frontier of LLM/agent-driven **game generation** and **game-agent evaluation** — engine-native (Unity / Godot / Unreal), web/GUI, world-models, and benchmarks.

**Last updated:** 2026-06-17 · **Corpus:** 80 papers (Feb-2023 → Jun-2026)

## Why this list

The game-gen space spans many subfields — engine-side codegen, web-game generation, level/PCG generation, world-model "neural engines," and a fast-growing collection of benchmarks for both *building* games and *playing* them. Each paper is tagged on two axes:

- **Layer** — *Generation* (agent **builds** a game), *Evaluation* (agent **plays/judges** a game), *Survey/Methodology*, or hybrid.
- **Surface** — *Engine-native* (Unity/Unreal/Godot), *Web/GUI*, *3D scenes*, *world-model*.

<details>
<summary>Detailed Paper List <i>(click to expand)</i></summary>

- [Foundational Surveys](#foundational-surveys)
- [Engine-native Generation (Unity / Unreal / Godot)](#engine-native-generation)
- [Web / GUI Game Generation](#web--gui-game-generation)
- [Symbolic / Mechanic / Level Generation](#symbolic--mechanic--level-generation)
- [3D World / Scene Generation](#3d-world--scene-generation)
- [Game-Dev Agent Benchmarks (eval the *builder*)](#game-dev-agent-benchmarks-eval-the-builder)
- [Game-Playing Agent Benchmarks (eval the *player*)](#game-playing-agent-benchmarks-eval-the-player)
- [Procedural Content Generation Benchmarks](#procedural-content-generation-benchmarks)
- [Automated Game Testing & Playtesting](#automated-game-testing--playtesting)
- [MCP Benchmarks (sibling protocols)](#mcp-benchmarks-sibling-protocols)
- [World Models as Game Engines](#world-models-as-game-engines)
- [World Model Benchmarks](#world-model-benchmarks)
- [Other References](#other-references)
- [Coverage Map](#coverage-map)
- [Contributing](#contributing)
- [License](#license)

</details>

---

## Foundational Surveys

<details>
<summary>Interactive Video World Modeling — Frontiers, Challenges, Benchmarks & Future Trends (Survey) (06/26) &nbsp; <a href="https://arxiv.org/abs/2606.01164">[Paper]</a></summary>

- **Layer:** Survey · **Surface/Engine:** Interactive (action-conditioned) video world models · (Code: [repo](https://github.com/liujiuming123/Awesome-Interactive-World-Model))
- **TL;DR:** The first dedicated survey of action-conditioned video world modeling, organizing the field by controllability, long-horizon memory, and real-time responsiveness, and benchmarking four application fields — open-world exploration, **game engine**, autonomous driving, and robotics. The natural "where is the interactive world-model line heading" companion to the IGV→GGE anchor.

</details>

<details>
<summary>Generative AI in Game Development — A Qualitative Research Synthesis (Survey) (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.11898">[Paper]</a></summary>

- **Layer:** Survey (HCI / practitioner-adoption) · **Surface:** Game-development practice & pipelines
- **TL;DR:** A PRISMA-S + meta-ethnography (eMERGe / CASP) synthesis of **10 qualitative studies (2020–2025) into 9 cross-cutting themes** on how GenAI reshapes game-development practice, pipelines, and value networks — the governance/impact complement to the technically-focused surveys here. *(Admitted as a practice/impact lens, not a method or eval contribution.)*

</details>

<details>
<summary>Interactive Generative Video → Generative Game Engine (Position + Survey) (04/25) &nbsp; <a href="https://arxiv.org/abs/2503.17359">[Paper v1]</a> <a href="https://arxiv.org/abs/2504.21853">[Paper v2]</a></summary>

- **TL;DR:** Position paper proposes an **L0–L4 maturity ladder** for Interactive Generative Video (IGV) → Generative Game Engine (GGE), framing GameNGen / Genie / GameFactory under one taxonomy. Companion survey decomposes IGV systems into five modules — Generation, Control, Memory, Dynamics, Intelligence — and dedicates a full subdomain to gaming. Together they form the cleanest "where the world-model line is heading" anchor.

</details>

<details>
<summary>GPT for Games: An Updated Scoping Review (2020-2024) (11/24) &nbsp; <a href="https://arxiv.org/abs/2411.00308">[Paper]</a></summary>

- **TL;DR:** Quantitative scoping review of **177 GPT-for-games articles** (122 from 2024 alone) organized into five canonical applications — PCG, mixed-initiative design, mixed-initiative gameplay, playing games, game user research. Complements Gallotta-2024's narrative roadmap with a numbers-driven literature view.

</details>

<details>
<summary>Procedural Content Generation in Games: A Survey with Insights on Emerging LLM Integration (10/24) &nbsp; <a href="https://arxiv.org/abs/2410.15644">[Paper]</a></summary>

- **TL;DR:** Charts PCG history (search-based → ML → LLM) and positions LLMs as a disruption. Useful taxonomy for "what does *content* mean" — levels, rules, narratives, assets.

</details>

<details>
<summary>A Survey on Large Language Model-Based Game Agents (04/24) &nbsp; <a href="https://arxiv.org/abs/2404.02039">[Paper]</a></summary>

- **TL;DR:** Reference architecture for **LLM agents *playing* games** — memory, reasoning, perception/action, multi-agent coordination. Genre-aware taxonomy (action vs sandbox vs strategy) sets requirements per game type.

</details>

<details>
<summary>LLMs and Games: A Survey and Roadmap (02/24) &nbsp; <a href="https://arxiv.org/abs/2402.18659">[Paper]</a></summary>

- **TL;DR:** First broad survey of LLM × games. Maps where LLMs sit in the gameplay loop (NPC dialogue, content gen, game-master, design assistant, player) and outlines the roadmap. The seminal "are we doing this right?" paper.

</details>

## Engine-native Generation

<details>
<summary>SimWorld Studio — Evolving UE5 Coding Agent for Embodied-Agent Learning Environments (05/26) &nbsp; <a href="https://arxiv.org/abs/2605.09423">[Paper]</a></summary>

- **Layer:** Generation · **Engine:** Unreal Engine 5 (engine-level code synthesis) · (Code: [repo](https://github.com/SimWorld-AI/SimWorld-Studio))
- **TL;DR:** A UE5-native coding agent (**SimCoder**) writes and executes engine-level code to build physically-grounded 3D worlds, self-evolving via verifier feedback and co-evolving curricula with the embodied learner — **+18 pts success-rate over fixed-environment learning and +40 pts over an untrained agent**, with transfer to unseen benchmarks.

</details>

<details>
<summary>Cutscene Agent — An LLM Agent Framework for Automated 3D Cutscene Generation (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.25318">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: Unreal Engine 5 (Level Sequencer) · MCP-mediated: ✅
- **TL;DR:** First peer-reviewed paper to put **MCP at the center of agent ↔ game-engine integration**. Embeds an MCP server inside UE5 (character/track, asset, camera template, scene-perception toolkits) with bidirectional state injection — agents see current Sequencer state and rendered frames before each decision. Ships **CutsceneBench** (65 scenarios × 5 complexity tiers, 8 frontier LLMs evaluated, 3-layer scoring). Authors note tool signatures carry no engine-specific assumptions.

</details>

<details>
<summary>AutoUE — Automated Generation of 3D Games in Unreal Engine via Multi-Agent Systems (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.07106">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal
- **TL;DR:** End-to-end Unreal-game pipeline coordinating multi-agent retrieval, scene composition, Blueprint/C++ codegen, and automated play-tests. Uses RAG over engine docs and embedded design patterns to suppress hallucinations.

</details>

<details>
<summary>MCP-Unity — Protocol-Driven Framework for Interactive 3D Authoring (12/25) &nbsp; <a href="https://dl.acm.org/doi/10.1145/3757376.3771417">[Paper]</a></summary>

- Code: [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)
- **Layer:** Generation (authoring) · Engine: Unity · MCP-mediated: ✅
- **TL;DR:** Three-tier protocol-driven framework that *constrains* the LLM to a structured Unity command set rather than emitting runtime code — state-aware interactive dialogue replaces speculative codegen. Preliminary user study with 17 novice teenage learners reports high engagement and emergent concise conversational patterns. *(Maintainer's own work — flagged for transparency.)*

</details>

<details>
<summary>Zero-shot 3D Map Generation with LLM Agents (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.10501">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity (TileWorldCreator plugin)
- **TL;DR:** Training-free **Actor + Critic dual-agent** that drives an existing PCG plugin via documentation-only prompting (no fine-tuning, no RL). Actor proposes parameters, Critic verifies against design intent, system iterates. **+20% task-success vs single-agent baselines.** A different point in the design space than UniGen / AutoUE — *thin LLM over established plugin* rather than full code synthesis.

</details>

<details>
<summary>UniGen — 90% Faster, 100% Code-Free: MLLM-Driven Zero-Code 3D Game Development (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.26161">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity (with Unreal hooks)
- **TL;DR:** End-to-end **multi-agent zero-code** 3D game dev: Planning → Generation (C# scripts) → Automation (component binding, scene construction) → Debugging. Reports **91.4%** faster vs manual.

</details>

<details>
<summary>UnrealLLM — Towards Highly Controllable and Interactable 3D Scene Generation by LLM-powered PCG (09/25) &nbsp; <a href="https://aclanthology.org/2025.findings-acl.994/">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal (UE5 PCG)
- **TL;DR:** Multi-agent NL→Unreal-PCG pipeline that grounds generation in **engine-native PCG blueprints** with a spline-based geometric control mechanism. Achieves GAS=7.71 in evaluation.

</details>

<details>
<summary>Automated Unity Game Template Generation from GDDs via NLP and Multi-Modal LLMs (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.08847">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity
- **TL;DR:** GDD → Unity prototype. Fine-tuned LLaMA-3 + custom integration package; 4.8/5 on compile, GDD adherence, modularity.

</details>

<details>
<summary>DreamGarden — A Designer Assistant for Growing Games from a Single Prompt (10/24) &nbsp; <a href="https://arxiv.org/abs/2410.01791">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal
- **TL;DR:** **Single-prompt → game-environment** designer assistant. LLM planner decomposes the prompt into a hierarchical action plan distributed across submodules; the user sees a "garden" of plans they can prune or seed.

</details>

## Web / GUI Game Generation

<details>
<summary>OpenGame — Open Agentic Coding for Games (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.18394">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: Web (HTML/Canvas/JS)
- **TL;DR:** End-to-end agentic web-game coder pairing *Template Skill* and *Debug Skill* with **GameCoder-27B** (continual pretraining + execution-grounded RL). Ships **OpenGame-Bench** (150 prompts, headless-browser exec + VLM judge).

</details>

<details>
<summary>PlayCoder — Making LLM-Generated GUI Code Playable (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.19742">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: GUI / Web
- **TL;DR:** **PlayEval** (43 GUI apps) + **Play@k** metric: does the code run *without logical errors*? **PlayTester** is an LLM that *plays* the GUI to find logic bugs traditional tests miss.

</details>

## Symbolic / Mechanic / Level Generation

<details>
<summary>Distilling Game-Code World Models into Lightweight LLMs (05/26) &nbsp; <a href="https://arxiv.org/abs/2605.24375">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Symbolic / code (executable Game Code World Models)
- **TL;DR:** Distills frontier-model game-environment code generation into a **3B** model via SFT + RLVR with tiered verifiable rewards (syntax / dynamics / semantics / info), lifting overall verification score from **47.3% → 53.2%** (GPT-4o reference 66.7%) and enabling small-LM synthesis of executable game environments with no inference-time refinement loop.

</details>

<details>
<summary>CreativeGame — Toward Mechanic-Aware Creative Game Generation (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.19926">[Paper]</a></summary>

- **Layer:** Generation (iterative) · Engine: Pygame
- **TL;DR:** Multi-agent system treating **mechanics as first-class planning objects** with programmatic rewards (no LLM-as-judge), lineage memory, and runtime validation. Version-to-version diffs make creative evolution inspectable.

</details>

<details>
<summary>RPGAgent — Coherent Story-to-Play Generation via LLM Multi-Agent System (04/26) &nbsp; <a href="https://doi.org/10.1145/3772318.3790326">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Engine-native / symbolic (narrative + scene layout + mechanics + code → playable RPG prototype) · DOI: [10.1145/3772318.3790326](https://doi.org/10.1145/3772318.3790326)
- **TL;DR:** An LLM multi-agent system that turns a short story outline into a playable RPG prototype, using the **Elemental Tetrad** (Story / Aesthetics / Mechanics / Technology) to keep narrative, scene, and mechanics coherent; a within-subjects study (n=18) beats a GPT-assisted baseline on UX and creative satisfaction. Peer-reviewed at **CHI 2026**.

</details>

<details>
<summary>RuleSmith — Multi-Agent LLMs for Automated Game Balancing (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.06232">[Paper]</a></summary>

- **Layer:** Generation (mechanic / rule-space) · **Surface:** Symbolic / tunable rule parameters · (Code: [repo](https://github.com/Adonis-galaxy/RuleSmith))
- **TL;DR:** First framework to automate game balancing by coupling multi-agent LLM self-play with Bayesian optimization over a tunable rule space, driving the **asymmetric-faction win-rate gap on CivMini to ~0% (50%±5%)** with interpretable rule configurations.

</details>

<details>
<summary>Narrative-to-Scene Generation: An LLM-Driven Pipeline for 2D Game Environments (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.04481">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** 2D tile scenes
- **TL;DR:** Story → keyframe → object-relation triples → asset-retrieved 2D scenes. Plug-in for Unity/Godot tile editors. Demonstrates *narrative coherence* as a generation target.

</details>

<details>
<summary>ScriptDoctor — Automatic PuzzleScript Game Generation via LLMs + Tree Search (06/25) &nbsp; <a href="https://arxiv.org/abs/2506.06524">[Paper]</a></summary>

- **Layer:** Generation (rule + level co-generation) · **Surface:** PuzzleScript DSL
- **TL;DR:** An LLM + tree-search loop that autonomously authors *and* play-tests complete PuzzleScript games, grounded by human examples, PuzzleScript compiler errors, and search-based agent playtesting — a proof-of-concept open-ended workflow producing functional, novel games. IEEE CoG 2025 (Togelius lab).

</details>

<details>
<summary>Grammar-based Game Description Generation using LLMs (07/24) &nbsp; <a href="https://arxiv.org/abs/2407.17404">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Game Description Language (GDL) rule generation · (Code: [repo](https://github.com/tsunehiko/ggdg))
- **TL;DR:** A two-stage LLM framework that first induces a minimal GDL grammar, then does grammar-guided iterative refinement (a parser proposes valid subsequences / candidate symbols), yielding grammatically correct game rules and significantly outperforming direct-LLM-output baselines. IEEE TG 2024 — the generation-side complement to the level-focused VGDL work.

</details>

<details>
<summary>Game Generation via Large Language Models (04/24) &nbsp; <a href="https://arxiv.org/abs/2404.08706">[Paper]</a></summary>

- **Layer:** Generation · Format: Video Game Description Language (VGDL)
- **TL;DR:** Earliest framework to generate **rules + levels jointly** (vs. just levels for an existing game). Influences the prompt-context choices visible in later work like CreativeGame.

</details>

<details>
<summary>MarioGPT — Open-Ended Text2Level Generation Through Large Language Models (02/23) &nbsp; <a href="https://arxiv.org/abs/2302.05981">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Mario-like 2D levels
- **TL;DR:** Fine-tunes GPT-2 on Mario tilemaps for **text-conditioned, novelty-driven level generation**. Widely cited as the canonical "LLM-for-PCG" work — every later paper benchmarks against or extends it.

</details>

## 3D World / Scene Generation

<details>
<summary>WorldGen — From Text to Traversable and Interactive 3D Worlds (11/25) &nbsp; <a href="https://arxiv.org/abs/2511.16825">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** 3D / game engine (engine-ready scenes)
- **TL;DR:** Meta Reality Labs' text-to-3D-world pipeline combines LLM layout reasoning, procedural generation, and diffusion-based 3D gen to output **traversable, fully-textured environments that are real-time renderable and immediately explorable/editable inside standard game engines** (paper body reports a ~5-minute prompt-to-engine-ready pipeline).

</details>

<details>
<summary>3Dify — A Framework for Procedural 3D-CG Generation Assisted by LLMs Using **MCP** and RAG (10/25) &nbsp; <a href="https://arxiv.org/abs/2510.04536">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** 3D-CG via DCC tools (Blender, Unreal, Unity)
- **TL;DR:** Driver of DCC tools via MCP — bridges the engine and DCC space: enumerates Blender + **Unreal** + **Unity** MCP servers. Falls back to **Computer-Using Agent (CUA)** when MCP isn't available. RAG over tool manuals fights hallucinations. Built on the Dify platform.

</details>

<details>
<summary>Holodeck 2.0 — Vision-Language-Guided 3D World Generation with Editing (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.05899">[Paper]</a></summary>

- **Layer:** Generation (assets/layout, no gameplay) · **Surface:** 3D scenes
- **TL;DR:** VLM-driven text-to-3D world: object extraction → asset synthesis → constraint layout, across realistic / cartoon / anime / cyberpunk styles, with edit-by-feedback.

</details>

## Game-Dev Agent Benchmarks (eval the builder)

<details>
<summary>GameCraft-Bench — Can Agents Build Playable Games End-to-End in a Real Engine? (06/26) &nbsp; <a href="https://arxiv.org/abs/2606.17861">[Paper]</a></summary>

- **Layer:** Evaluation (eval the builder) · **Engine:** Godot 4 (coding agents generating complete playable games) · (Code: [project](https://tongxuluo.github.io/gamecraft-bench-website))
- **TL;DR:** First benchmark to evaluate coding agents on **end-to-end generation of complete, playable games inside a real engine** (Godot 4) via replayed-demonstration + rubric-guided multimodal judging across Mechanics / Depth / Visuals / Art — **140 tasks over 15 game families**, where the strongest agent (Claude Code, Opus-4.7 high) scores only **41.46%** and Codex (GPT-5.5 high) 39.49%, with most agents below 40%. Distinct from the same-named GameCraft world-model line.

</details>

<details>
<summary>GBQA — A Game Benchmark for Evaluating LLMs as Quality Assurance Engineers (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.02648">[Paper]</a></summary>

- **Layer:** Evaluation (autonomous QA agent) · **Surface:** 30 games / 124 human-verified bugs / 3 difficulty tiers
- **TL;DR:** Pipeline that **autonomously develops games and injects bugs at scale** with human-in-the-loop verification. Best agent — Claude-4.6-Opus in thinking mode — finds only **48.39%** of verified bugs. Distinct from TITAN (production MMORPG, narrow) by being public, reproducible, and difficulty-stratified.

</details>

<details>
<summary>GameDevBench — Evaluating Agentic Capabilities Through Game Development (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.11103">[Paper]</a></summary>

- **Layer:** Evaluation (of generation agents) · Engine: Godot tutorial codebases
- **TL;DR:** 132 tasks from Godot tutorials in dense codebases; agents edit shaders, sprites, animations. Solutions average **3× the code volume** of prior code benchmarks. Best agent solves only **54.5%** (drops to **31.6%** on 2D-graphics work). Image+video feedback raises Sonnet 4.5 from 33.3% → 47.7%.

</details>

<details>
<summary>ProxyWar — Dynamic Assessment of LLM Code Generation in Game Arenas (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.04296">[Paper]</a></summary>

- **Layer:** Evaluation (codegen via game arenas) · **Surface:** Symbolic / code agents · (Code: [repo](https://github.com/xinke-wang/ProxyWar))
- **TL;DR:** Evaluates LLM code generation by having models write game-playing agents that are then TrueSkill-ranked in competitive tournaments (18 LLMs, 9 games), exposing that static pass@k correlates poorly with dynamic skill — **Qwen2.5-Coder and DeepSeek-R1 tie on static benchmarks but show a ~3× tournament win-rate gap (13.4% vs 39.6%); Spearman ρ=0.23** between Pass@1 and competitive ranking. ICSE 2026.

</details>

<details>
<summary>OpenGameEval — Benchmarking Agentic AI Assistants for Roblox Studio (12/25) &nbsp; <a href="https://github.com/Roblox/open-game-eval">[Benchmark]</a></summary>

- **Layer:** Evaluation (eval the builder) · **Engine:** Roblox Studio (engine-native, Luau) · (Code: [repo](https://github.com/Roblox/open-game-eval))
- **TL;DR:** First open, human-verified benchmark (**47 cases**, pass@k / cons@k / all@k) that runs agentic AI assistants inside live Roblox Studio edit/play sessions, exposing the gap between near-perfect atomic edits (particle emitters, jump power) and failure on multi-step, stateful-world coordination. Industry release (Roblox), live leaderboard; no arXiv id.

</details>

<details>
<summary>V-GameGym — Visual Game Generation for Code LLMs (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.20136">[Paper]</a></summary>

- **Layer:** Evaluation (eval the builder) · **Surface:** Web/GUI (visual game code) · (Code: [repo](https://github.com/alibaba/SKYLENAGE-GameCodeGym))
- **TL;DR:** A **2,219-sample** benchmark across **100 thematic clusters** mined from real repos that scores LLM-generated visual game code on playability, visual aesthetics, and engagement via an automated LLM-driven multimodal pipeline using complete UI sandbox environments. Shanghai AI Lab / Tsinghua / Alibaba.

</details>

<details>
<summary>From Code to Play — Benchmarking Program Search for Games Using LLMs (12/24) &nbsp; <a href="https://arxiv.org/abs/2412.04057">[Paper]</a></summary>

- **Layer:** Evaluation (program synthesis) · **Surface:** Symbolic / code (Python + Java game programs)
- **TL;DR:** A **29-task** program-search benchmark (Atari minis, Baba Is You, Asteroids, maze gen, 12 TAG tabletop games) using LLM-guided evolutionary hill-climbing across **20 models**, finding task matters more than model size and that larger models yield *more-executable* but not *better* programs. IEEE TG 2025 (IGGI/QMUL).

</details>

## Game-Playing Agent Benchmarks (eval the player)

<details>
<summary>OmniGameArena — Unified UE5 Benchmark for VLM Game Agents with Improvement Dynamics (06/26) &nbsp; <a href="https://arxiv.org/abs/2606.09826">[Paper]</a></summary>

- **Layer:** Evaluation · **Engine:** Unreal Engine 5 (real-time, vision-grounded) · (Code: [repo](https://github.com/mxlin043/OmniGameArena))
- **TL;DR:** A unified real-time UE5 benchmark of **12 newly-built games (7 Solo / 3 PvP / 2 Coop)** with one action interface for heterogeneous VLM and game-policy agents, adding the **Improvement Dynamics Curve (IDC)** to measure self-reflective improvement and held-out-variant transfer beyond single-shot scores. HKU (Xiaojuan Qi) + Tencent LIGHTSPEED.

</details>

<details>
<summary>GameWorld — Standardized & Verifiable Evaluation of Multimodal Game Agents (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.07429">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 34 games / 170 tasks
- **TL;DR:** Multimodal-agent gameplay benchmark with **state-verifiable metrics** (not heuristic judges). Compares **computer-use** (raw mouse/kbd) vs **generalist** (semantic action) interfaces.

</details>

<details>
<summary>PokeGym — Visually-Driven Long-Horizon Benchmark for VLMs (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.08340">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Commercial 3D RPG (Pokémon Legends: Z-A), raw RGB pixels only
- **TL;DR:** A pixels-only long-horizon VLM-agent benchmark in a commercial 3D RPG — **30 tasks of 30-220 steps** across navigation / interaction / mixed scenarios at three instruction granularities — with code-level state isolation and automated memory-scan verification, surfacing **physical deadlock recovery (not high-level planning) as the dominant failure mode** (deadlocks strongly negatively correlate with success).

</details>

<details>
<summary>GameVerse — Can VLMs Learn from Video-based Reflection? (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.06656">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Multimodal video games (vision-grounded, dual semantic + GUI control)
- **TL;DR:** A vision-grounded benchmark with a **training-free reflect-and-retry loop** over a cognitive hierarchical taxonomy spanning **15 globally popular games**, showing VLMs improve most by combining failure trajectories *and* expert tutorials — a training-free analogue to RL + SFT.

</details>

<details>
<summary>AI Gamestore — Open-Ended Evaluation of Machine General Intelligence with Human Games (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.17594">[Paper]</a></summary>

- **Layer:** Evaluation (eval the player) · **Surface:** Human games (App Store + Steam top charts), LLM+human-in-the-loop synthesis, VLM gameplay · (Code: [project](https://aigamestore.org))
- **TL;DR:** An LLM+human-in-the-loop platform synthesizing representative "human games" (100 generated from App Store / Steam top charts) as a scalable, open-ended benchmark of machine general intelligence — **frontier VLMs score under 10% of the human average on most games**, struggling most on world-model learning, memory, and planning. MIT / Princeton / Harvard (Tenenbaum, Isola, Gershman, Hernández-Orallo).

</details>

<details>
<summary>BotzoneBench — Scalable LLM Evaluation via Graded AI Anchors (01/26) &nbsp; <a href="https://arxiv.org/abs/2602.13214">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Symbolic / board + card games (PKU Botzone platform) · (Code: [repo](https://github.com/AMysteriousBying/BotzoneBench))
- **TL;DR:** Anchors LLM strategic-reasoning evaluation to fixed hierarchies of skill-calibrated game AIs (rather than LLM-vs-LLM tournaments), giving linear-time *absolute* skill measurement across **8 board/card games via 177,047 state-action pairs from 5 flagship models** — with top performers reaching proficiency comparable to **mid-to-high-tier specialized game AI** in multiple domains. (Submitted 22 Jan 2026.)

</details>

<details>
<summary>EMemBench — Interactive Benchmarking of Episodic Memory for VLM Agents (01/26) &nbsp; <a href="https://arxiv.org/abs/2601.16690">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Interactive text + visual game environments (15 text games, multiple visual seeds)
- **TL;DR:** A programmatic benchmark that generates verifiable episodic-memory questions from each agent's *own* trajectory across text and visual games, isolating recall / induction / temporal / spatial / logical memory — and finding **induction and spatial reasoning are persistent bottlenecks, worst in the visual setting** (results far from saturated).

</details>

<details>
<summary>SIMA 2 — A Generalist Embodied Agent for Virtual Worlds (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.04797">[Paper]</a></summary>

- **Layer:** Evaluation (agent capability) · **Surface:** Diverse 3D virtual worlds
- **TL;DR:** Gemini-grounded **generalist embodied agent** with self-improvement loops. Generalizes to **unseen** virtual worlds and substantially closes the human-performance gap. The most capable game-playing baseline as of late 2025.

</details>

<details>
<summary>StarBench — Turn-Based RPG Benchmark for Multimodal Decision-Making & Information-Seeking (10/25) &nbsp; <a href="https://arxiv.org/abs/2510.18483">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Real game client (Honkai: Star Rail) — screenshot → keyboard/mouse, turn-based RPG combat
- **TL;DR:** First VLM-agent benchmark on a real turn-based RPG client pairing pixel-to-low-level-action control with an **ask-or-act information-seeking diagnostic** across **eight combat tasks** in two regimes (direct screenshot→primitives vs tool-assisted) — exposing sizable perception-to-control gaps in the direct regime while judicious information-seeking correlates with success.

</details>

<details>
<summary>GVGAI-LLM — Evaluating LLM Agents with Infinite Games (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.08501">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** ASCII/arcade games via VGDL
- **TL;DR:** Builds on GVGAI to *generate* fresh games and levels endlessly, side-stepping contamination. Reveals **persistent spatial-reasoning and planning gaps** in LLMs.

</details>

<details>
<summary>PuzzleJAX — A Benchmark for Reasoning and Learning (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.16821">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Symbolic / DSL (PuzzleScript grid puzzles)
- **TL;DR:** A GPU-accelerated JAX reimplementation of the PuzzleScript DSL that dynamically compiles human-designed games into a unified environment for benchmarking tree-search, RL, and LLM agents — validating several hundred of the thousands of community PuzzleScript games, which are tractable for humans and tree search yet **often substantially challenge LLM and RL player agents**. NYU PCG group.

</details>

<details>
<summary>TextQuests — How Good are LLMs at Text-Based Video Games? (07/25) &nbsp; <a href="https://arxiv.org/abs/2507.23701">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Infocom interactive fiction (Zork-style) — games requiring 30+ hours and hundreds of precise actions
- **TL;DR:** Pure intrinsic long-context reasoning — **no external tools or walkthroughs** allowed. Tests sustained exploration and trial-and-error in massive text worlds.

</details>

<details>
<summary>Orak — A Foundational Benchmark for Training and Evaluating LLM Agents on Diverse Video Games (06/25) &nbsp; <a href="https://arxiv.org/abs/2506.03610">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 12 commercial-style games across all major genres (FPS, RPG, MOBA, racing, fighting…)
- **TL;DR:** First benchmark to bundle a **plug-and-play MCP-based interface** with a fine-tuning dataset of expert LLM trajectories, plus leaderboard / battle-arena / ablation modes. Genre breadth + MCP-native interface.

</details>

<details>
<summary>VS-Bench — Evaluating VLMs for Strategic Abilities in Multi-Agent Environments (06/25) &nbsp; <a href="https://arxiv.org/abs/2506.02387">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 10 vision-grounded multi-agent environments (cooperative / competitive / mixed-motive)
- **TL;DR:** Three-axis VLM evaluation: **perception** (element recognition), **strategic reasoning** (next-action prediction accuracy), **decision-making** (normalized episode return). Best model: 46.6% next-action prediction / 31.4% normalized return.

</details>

<details>
<summary>lmgame-Bench — How Good are LLMs at Playing Games? (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.15146">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Platformer / puzzle / narrative
- **TL;DR:** Identifies **brittle vision, prompt sensitivity, contamination** as the three blockers. Provides Gym-style API + perception + memory scaffolds. Shows RL on one game transfers to unseen games and *external* planning tasks.

</details>

<details>
<summary>gg-bench — Measuring General Intelligence with Generated Games (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.07215">[Paper]</a></summary>

- **Layer:** Evaluation (and meta: a *data-generating process*) · **Surface:** LLM-generated 2-player turn-based strategy games (Gym-style)
- **TL;DR:** Strong contamination defense by construction — an LLM writes new games + Gym implementations; RL self-play trains opponents; candidate LLMs are scored by win-rate. Frontier chat models score 7–9%; reasoning models reach 31–36% — vast headroom on a benchmark that *cannot* be memorized because the games didn't exist before evaluation.

</details>

<details>
<summary>TALES — Text Adventure Learning Environment Suite (04/25) &nbsp; <a href="https://arxiv.org/abs/2504.14128">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Unifies Jericho / ALFWorld / ScienceWorld / TextWorld / TextWorldExpress
- **TL;DR:** First **unified** benchmark across the canonical text-adventure environments, with a four-skill taxonomy (spatial / deductive / inductive / grounded). Best models <15% on human-targeted games. Engine-graded state verification.

</details>

<details>
<summary>GameArena — Evaluating LLM Reasoning through Live Computer Games (12/24) &nbsp; <a href="https://arxiv.org/abs/2412.06394">[Paper]</a></summary>

- **Layer:** Evaluation (live-human variant) · **Surface:** Akinator / Taboo / Bluffing
- **TL;DR:** Dynamic benchmark using interactive games to capture **step-by-step reasoning traces** with humans-in-the-loop. 2,000+ sessions; resists data contamination and saturation that plague static benchmarks.

</details>

<details>
<summary>BALROG — Benchmarking Agentic LLM and VLM Reasoning On Games (11/24) &nbsp; <a href="https://arxiv.org/abs/2411.13543">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Mixed RL environments incl. **NetHack**
- **TL;DR:** Cross-environment agentic-reasoning benchmark spanning easy human tasks to extremely-hard NetHack-class challenges. Surprising finding: **adding visuals *hurts* most current models** — points to vision–reasoning integration as the bottleneck.

</details>

<details>
<summary>GameBench — Evaluating Strategic Reasoning Abilities of LLM Agents (06/24) &nbsp; <a href="https://arxiv.org/abs/2406.06613">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 9 strategy game environments
- **TL;DR:** Cross-domain strategic-reasoning benchmark with CoT and Reasoning-via-Planning scaffolds. Shows neither GPT-3 nor GPT-4 approach human play.

</details>

## Procedural Content Generation Benchmarks

<details>
<summary>The Procedural Content Generation Benchmark (03/25) &nbsp; <a href="https://arxiv.org/abs/2503.21474">[Paper]</a></summary>

- **Layer:** Evaluation (of generators) · **Surface:** 12 PCG tasks with multiple variants
- **TL;DR:** Open-source testbed standardizing **quality / diversity / controllability** metrics across PCG problems. Establishes baselines (random, ES, GA) — what an LLM-generator must beat.

</details>

## Automated Game Testing & Playtesting

<details>
<summary>GameGen-Verifier — Parallel Keypoint-Based Verification for LLM-Generated Games (05/26) &nbsp; <a href="https://arxiv.org/abs/2605.07442">[Paper]</a></summary>

- **Layer:** Evaluation / Verification (QA of LLM-generated games) · **Surface:** Code / runtime (engine-agnostic, via runtime state injection)
- **TL;DR:** Decomposes a game spec into sparse "keypoints," patches the runtime into concrete target states, and runs bounded parallel short-horizon checks — turning unreliable open-ended playtesting into self-contained verification units. On its **VeriGame** benchmark (100 games / 7 genres) it hits **92.2% accuracy vs human judgments (vs 58.8% for an Agent-as-a-Verifier baseline) and is up to 16.6× faster**, plus the GGV-Harness.

</details>

<details>
<summary>SMART — Coverage-Aware Game Playtesting with LLM-Guided RL (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.12706">[Paper]</a></summary>

- Year: 2025
- **Layer:** Evaluation (playtesting) · **Surface:** Overcooked + Minecraft
- **TL;DR:** First framework to fuse **structural code-coverage rewards** (from AST diffs of game updates) with **LLM-derived semantic-intent rewards** in a single hybrid RL signal. **94% branch coverage of modified code (~2× baseline RL) + 98% task completion.**

</details>

<details>
<summary>TITAN — Leveraging LLM Agents for Automated Video Game Testing (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.22170">[Paper]</a></summary>

- **Layer:** Evaluation (QA of *running* games) · **Surface:** MMORPGs (PC + mobile)
- **TL;DR:** State abstraction + action prioritization + reflective long-horizon reasoning + LLM bug-oracle. **95% task completion** on commercial MMORPGs; deployed in 8 real QA pipelines; found 4 bugs traditional methods missed.

</details>

<details>
<summary>VideoGameQA-Bench — Evaluating VLMs for Video Game Quality Assurance (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.15952">[Paper]</a></summary>

- **Layer:** Evaluation (visual QA) · **Surface:** 9 tasks, 4,786 questions, 800+ games (image + video)
- **TL;DR:** Industry-grade **VLM** benchmark for visual unit testing, visual regression, needle-in-haystack, **glitch detection**, and bug-report generation. GPT-4o 82.8% on image-glitch detection; Gemini-2.5-Pro 78.1% on video-glitch.

</details>

## MCP Benchmarks (sibling protocols)

> Benchmarks that evaluate agents against MCP servers in *non-game* domains. They establish methodology and provide structural baselines for cross-domain MCP evaluation.

<details>
<summary>MCP-Universe — Benchmarking LLMs with Real-World MCP Servers (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.14704">[Paper]</a></summary>

- **Layer:** Evaluation (MCP tool-use) · **Surface:** 11 servers, 6 domains (Location Navigation, Repository Management, Financial Analysis, **3D Design**, Browser Automation, Web Searching), 231 tasks
- **TL;DR:** Leading general-purpose MCP benchmark; explicitly includes a **3D Design** domain. Headline: GPT-5 43.7%, Claude 4 Sonnet 29.4%. Provides a useful ceiling baseline for "what's currently feasible on MCP tool-use."

</details>

---

## World Models as Game Engines

> Batched separately because the world-model line answers "do you even need an engine?" — a structurally different question from the engine-mediated work above.

<details>
<summary>DreamX-World 1.0 — A General-Purpose Interactive World Model (06/26) &nbsp; <a href="https://arxiv.org/abs/2606.16993">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Interactive text/image-to-video world simulation (real-time autoregressive) · (Code: [repo](https://github.com/AMAP-ML/DreamX-World))
- **TL;DR:** An interactive text/image-to-video world model with camera navigation, scene-memory persistence, and promptable events across photorealistic / game / stylized domains, distilled to a few-step autoregressive model streaming up to **16 FPS on 8× RTX 5090** — and scoring **84.76 overall (73.75 camera-control)** vs HY-WorldPlay 1.5 (80.79) and LingBot-World (80.45). Alibaba Amap / AMAP-ML.

</details>

<details>
<summary>Gamma-World — Generative Multi-Agent World Modeling Beyond Two Players (05/26) &nbsp; <a href="https://arxiv.org/abs/2605.28816">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Interactive video / neural game engine (multi-agent) · (Code: [repo](https://github.com/nv-tlabs/Gamma-World))
- **TL;DR:** First action-conditioned generative world model for true multi-agent (>2-player) shared environments, using parameter-free Simplex Rotary Agent Encoding + linear-cost Sparse Hub Attention for **real-time 24 FPS rollouts and zero-shot 2→4-player generalization without additional training**. NVIDIA Toronto AI Lab.

</details>

<details>
<summary>Matrix-Game (v1 / v2 / v3) — Open-Source Streaming World Models (04/26) &nbsp; <a href="https://arxiv.org/abs/2506.18701">[Paper v1]</a> <a href="https://arxiv.org/abs/2508.13009">[Paper v2]</a> <a href="https://arxiv.org/abs/2604.08995">[Paper v3]</a></summary>

- **Layer:** Generation · **Surface:** Minecraft-foundational; Matrix-Game-MC dataset (2700h unlabeled + 1000h labeled)
- **TL;DR:** Cleanest open-source line of evidence that world models can sustain real-time **and** long-horizon together. v1: 17B foundation. v2: few-step autoregressive streaming diffusion. v3: memory-augmented 720p real-time longform.

</details>

<details>
<summary>ActionParty — Multi-Subject Action Binding in Generative Video Games (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.02330">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Generative video game (autoregressive video-diffusion world model, multi-agent) · (Code: [project](https://action-party.github.io))
- **TL;DR:** First action-controllable multi-subject video world model: per-subject "state tokens" with spatial biasing bind distinct actions to **up to 7 simultaneous players across 46 Melting Pot environments** without action-swapping or identity drift. Snap / Oxford / Toronto.

</details>

<details>
<summary>WorldCam — Autoregressive 3D Gaming Worlds with Camera Pose as Unifying Representation (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.16871">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Interactive 3D gaming world model; keyboard/mouse control; WorldCam-50h dataset (3,000 min human gameplay with camera trajectories + text)
- **TL;DR:** Uses **camera pose as a unifying geometric representation** that jointly grounds action control *and* long-horizon 3D consistency in an autoregressive gaming world model, substantially outperforming SOTA interactive gaming world models on action controllability, long-horizon visual quality, and 3D spatial consistency. Adobe Research / KAIST.

</details>

<details>
<summary>Solaris — Building a Multiplayer Video World Model in Minecraft (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.22208">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Minecraft multiplayer (12.64M synchronized multi-player frames / 9,240 episodes; open-sourced data system + models) · (Code: [project](https://solaris-wm.github.io))
- **TL;DR:** First multiplayer (multi-agent, multi-view-consistent) action-conditioned video world model, with an automated multiplayer Minecraft data system and a staged single→multiplayer training pipeline introducing **Checkpointed Self Forcing**. NYU VisionX (Saining Xie).

</details>

<details>
<summary>Infinite-World — Scaling Interactive World Models to 1000-Frame Horizons via Pose-Free Hierarchical Memory (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.02393">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Real-world interactive world model; pose-free, memory-augmented; 1000+ frame horizons · (Code: [repo](https://github.com/MeiGen-AI/Infinite-World))
- **TL;DR:** A pose-free hierarchical-memory compressor lets an interactive world model sustain coherent, controllable generation over **1000+ frames** in complex real-world scenes without explicit geometric/pose priors — topping ELO at **1719** with the best Memory (1.92) and Fidelity (1.67) scores vs Hunyuan-GameCraft / Matrix-Game 2.0 / Yume 1.5. ICML 2026 (Nankai VCIP + MeiGen-AI; MIT-licensed code+weights).

</details>

<details>
<summary>LingBot-World — Advancing Open-Source Interactive World Models (01/26) &nbsp; <a href="https://arxiv.org/abs/2601.20540">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Open-source interactive world simulator (real footage + game-engine + Unreal synthetic; 480P/720P Base-Cam/Base-Act/Fast variants) · (Code: [repo](https://github.com/robbyant/lingbot-world))
- **TL;DR:** A fully open-source (Apache-2.0 code + weights) interactive world model pairing **sub-1s latency at 16 FPS** real-time generation with **minute-level long-horizon consistency**, via a three-stage foundation → knowledge-injection → interaction-readiness recipe (VBench Dynamic Degree 0.8857 vs Yume-1.5 0.7612 / HY-World 1.5 0.7217). Robbyant Team.

</details>

<details>
<summary>WorldPlay (HY-World 1.5) — Long-Term Geometric Consistency for Real-Time Interactive World Modeling (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.14614">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Real-time playable video world (keyboard/mouse-controlled streaming diffusion) · (Code: [repo](https://github.com/Tencent-Hunyuan/HY-WorldPlay))
- **TL;DR:** A real-time interactive world model targeting long-horizon **geometric** consistency via Reconstituted Context Memory and Context Forcing distillation, generating long-horizon streaming **720p video at 24 FPS** with superior consistency. Tencent Hunyuan / HKUST / Beihang — distinct from the Hunyuan-GameCraft line.

</details>

<details>
<summary>Hunyuan-GameCraft (v1 + v2) — Cross-Game Interactive World Models with NL Instructions (11/25) &nbsp; <a href="https://arxiv.org/abs/2506.17201">[Paper v1]</a> <a href="https://arxiv.org/abs/2511.23429">[Paper v2]</a></summary>

- **Layer:** Generation · **Surface:** **100+ AAA games**, 1M+ gameplay recordings
- **TL;DR:** Largest cross-game industrial-scale world-model dataset to date. v1 unifies keyboard/mouse into shared camera space + distillation for real-time. v2 adds **free-form NL instruction control** — instruction-following interactive worlds.

</details>

<details>
<summary>WHAM / Muse — World and Human Action Models towards Gameplay Ideation (02/25) &nbsp; <a href="https://www.nature.com/articles/s41586-025-08600-3">[Paper]</a></summary>

- Follow-up: [WHAMM real-time Quake II](https://www.microsoft.com/en-us/research/articles/whamm-real-time-world-modelling-of-interactive-environments/)
- **Layer:** Generation (frame + action) · **Surface:** Bleeding Edge gameplay (1B image/action pairs, 7+ years)
- **TL;DR:** First **Nature-published** world model that *jointly* models environment dynamics and human controller actions. WHAMM follow-up reaches ~10 FPS on Quake II and ships via **Copilot Labs** — the only world-model in the corpus with consumer-facing deployment. Treats *human action* as a first-class output.

</details>

<details>
<summary>GameFactory — Creating New Games with Generative Interactive Videos (01/25) &nbsp; <a href="https://arxiv.org/abs/2501.08325">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** GF-Minecraft dataset; multi-phase training with domain adapter
- **TL;DR:** Tackles **scene-generalizable** action control. Domain adapter decouples game-style learning from action control so action-conditioned generation transfers to *new* scenes via open-domain video-diffusion priors.

</details>

<details>
<summary>GameNGen — Diffusion Models Are Real-Time Game Engines (08/24) &nbsp; <a href="https://arxiv.org/abs/2408.14837">[Paper]</a></summary>

- **Layer:** Generation (frame-by-frame, no engine) · **Surface:** Diffusion model trained on DOOM
- **TL;DR:** First neural game engine: a diffusion model predicts next frames from prior frames + actions.

</details>

<details>
<summary>Genie — Generative Interactive Environments (02/24) &nbsp; <a href="https://arxiv.org/abs/2402.15391">[Paper]</a></summary>

- **Layer:** Generation (foundation model) · **Surface:** 11B foundation world model
- **TL;DR:** First **action-controllable** generative interactive environment trained unsupervised on 200k+ hours of internet gameplay video. Latent-action space transfers — enables generalist agents trained on imitation.

</details>

---

## World Model Benchmarks

> Split out from the systems above: these *evaluate* interactive video world models rather than build them. They overlap heavily in subject models (Genie 3, HY-World, Matrix-Game, Oasis) and arrived in a ~3-month burst in 2026.

<details>
<summary>WBench — Multi-turn Benchmark for Interactive Video World Model Evaluation (05/26) &nbsp; <a href="https://arxiv.org/abs/2605.25874">[Paper]</a></summary>

- **Layer:** Evaluation (world-model benchmark) · **Surface:** Interactive video world models · (Code: [repo](https://github.com/meituan-longcat/WBench))
- **TL;DR:** First multi-turn interactive video world-model benchmark unifying text, 6-DoF pose, and discrete-action control across **289 cases / 1,058 interaction turns**, scoring **20 SOTA models** with **22 human-validated automatic sub-metrics** along five dimensions (video quality, setting adherence, interaction adherence, consistency, physics compliance). Meituan LongCat / Fudan.

</details>

<details>
<summary>WorldMark — Unified Benchmark Suite for Interactive Video World Models (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.21686">[Paper]</a></summary>

- **Layer:** Evaluation (world-model benchmark) · **Surface:** Interactive video world models (I2V) · (Code: [project](https://alaya-studio.github.io/WorldMark))
- **TL;DR:** First unified cross-model benchmark for interactive video world models: a shared WASD action-mapping layer + **500 standardized cases** (first/third-person, photorealistic/stylized, three difficulty tiers spanning 20-60s) for apples-to-apples comparison of **six I2V world models** (Genie 3, YUME 1.5, HY-World, HY-Game, MatrixGame 2.0, Oasis) on Visual Quality / Control Alignment / World Consistency, with a public "World Model Arena" leaderboard. Shanghai AI Lab.

</details>

<details>
<summary>Omni-WorldBench — Interaction-Centric Evaluation for World Models (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.22212">[Paper]</a></summary>

- **Layer:** Evaluation (world-model benchmark) · **Surface:** Interactive 4D / video world models · (Code: [repo](https://github.com/AMAP-ML/Omni-WorldBench))
- **TL;DR:** An interaction-centric benchmark (Omni-WorldSuite prompts + agent-based Omni-Metrics) that scores world models by the *causal impact of actions* on outcomes and state-evolution trajectories rather than raw fidelity, evaluating **18 representative world models across paradigms**. AMAP-ML.

</details>

<details>
<summary>WildWorld — Large-Scale Dataset for Dynamic World Modeling toward Generative ARPG (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.23497">[Paper]</a></summary>

- **Layer:** Generation (dataset + benchmark) · **Surface:** Action-conditioned interactive world model (AAA ARPG; Monster Hunter: Wilds) · (Code: [project](https://shandaai.github.io/wildworld-project))
- **TL;DR:** First large-scale (**108M+ frames, 450+ actions**) action-conditioned ARPG world-modeling dataset with explicit per-frame state annotations (skeletons, world state, camera, depth), plus the **WildBench** benchmark (200 curated samples) scoring Action Following and State Alignment. Shanda AI Research (dataset/benchmark release pending).

</details>

---

## Other References

**Eval-the-player benchmarks (game-playing)**
- [arXiv:2310.01557](https://arxiv.org/abs/2310.01557) — *SmartPlay* (Wu et al. 2023): LLMs as intelligent agents
- [arXiv:2308.10032](https://arxiv.org/abs/2308.10032) — *GameEval* (Qiao et al. 2023): conversational-game evaluation
- [arXiv:2502.18431](https://arxiv.org/abs/2502.18431) — *TextGames* (Hudi et al. 2025): self-play text puzzles
- [arXiv:2503.09617](https://arxiv.org/abs/2503.09617) — *Factorio Learning Environment* (Hopkins et al. 2025)
- *GameTraversalBenchmark* (Nasir et al., NeurIPS D&B 2024) — 2D game maps for planning eval
- *WhoDunitBench* (Xie et al., NeurIPS D&B 2024) — murder-mystery agent eval

- [arXiv:2602.02760](https://arxiv.org/abs/2602.02760) — *Robust Real-World Adaptation* (Feb 2026): 5 LLM agents stress-tested in a solvable grid game under 4 deployment perturbations — rankings flip vs. nominal task-solving

**Eval-the-player benchmarks (strategy / Pokémon / chess)**
- [arXiv:2503.04094](https://arxiv.org/abs/2503.04094) — *PokéChamp* expert-level minimax language agent
- *PokeAgent Challenge* (NeurIPS Competition Track 2025)
- [arXiv:2509.16610](https://arxiv.org/abs/2509.16610) — *LLMsPark*: strategic-gaming benchmark
- [arXiv:2508.03368](https://arxiv.org/abs/2508.03368) — *Game Reasoning Arena* (board-game framework)

- [arXiv:2605.29653](https://arxiv.org/abs/2605.29653) — *PTCG-Bench* (May 2026): Pokémon Trading Card Game agent benchmark with self-evolution; 617-pt Glicko-2 spread
- [arXiv:2605.29512](https://arxiv.org/abs/2605.29512) — *MINDGAMES* (May 2026): live TrueSkill social/strategic-reasoning arena, 29,571 multi-agent games
- [arXiv:2605.23238](https://arxiv.org/abs/2605.23238) — *GENSTRAT* (May 2026): procedural, contamination-resistant zero-sum card-game tournament (36k+ matches)
- [arXiv:2605.14537](https://arxiv.org/abs/2605.14537) — *Cattle Trade* (May 2026): Kuhhandel bluff/bid/bargain multi-agent benchmark
- [arXiv:2604.05681](https://arxiv.org/abs/2604.05681) — *LudoBench* (Apr 2026): 480 "spot" scenarios isolating 12 decision types in stochastic Ludo
- [arXiv:2512.18564](https://arxiv.org/abs/2512.18564) — *Vox Deorum* (Dec 2025): hybrid LLM 4X / grand-strategy AI, validated over 2,327 Civ V games
- [arXiv:2512.09187](https://arxiv.org/abs/2512.09187) — *WOLF* (Dec 2025): Werewolf benchmark separating deception *production* vs. *detection*

**Generation / world-models / agents**
- [arXiv:2411.00769](https://arxiv.org/abs/2411.00769) — *GameGen-X*: open-world game video generation
- [arXiv:2507.08892](https://arxiv.org/abs/2507.08892) — *Multi-Actor Generative AI as a Game Engine* (DeepMind)
- *Voyager* (Wang et al. 2024) — Minecraft open-ended embodied agent
- *Lumine* (Tan et al. 2025) — generalist agents in 3D open worlds
- [arXiv:2603.14724](https://arxiv.org/abs/2603.14724) — *GameUIAgent* (UI-design pipeline → Figma)

- [arXiv:2604.10383](https://arxiv.org/abs/2604.10383) — *Agentic Video Generation / GEST* (Apr 2026): text → executable event graphs rendered deterministically in a 3D engine
- [arXiv:2602.11706](https://arxiv.org/abs/2602.11706) — *LLM-Driven 3D Agricultural Sim* (Feb 2026): multi-LLM Unreal-API 3D scene generation

**Other PCG / level generation**
- [arXiv:2406.11875](https://arxiv.org/abs/2406.11875) — *ChatPCG* (LLM-driven reward design for PCG)
- [arXiv:2502.10906](https://arxiv.org/abs/2502.10906) — *PCGRLLM* (RL reward design via LLMs)
- [arXiv:1702.00539](https://arxiv.org/abs/1702.00539) — *PCGML* (Summerville et al. 2018) — foundational
- [arXiv:2302.05817](https://arxiv.org/abs/2302.05817) — *Level Generation Through LLMs* (Todd et al. 2023)
- *Gavel* (Todd et al. 2024) — generating games via evolution + LM
- *Sketch2Scene* (Xu et al. 2024) — sketch → 3D game scene
- *PANGeA* (Buongiorno et al. 2024) — narrative for turn-based RPG

- [arXiv:2604.25482](https://arxiv.org/abs/2604.25482) — *World-Gen → Quest-Line* (Apr 2026): dependency-driven prompt pipeline for coherent RPG content
- [arXiv:2508.02132](https://arxiv.org/abs/2508.02132) — *All Stories Are One Story* (Aug 2025): emotional-arc-guided procedural level generation
- [arXiv:2512.20550](https://arxiv.org/abs/2512.20550) — *Agent-Based Narrative Authoring* (Dec 2025): scene-description → executable agent behaviors
- [arXiv:2604.23947](https://arxiv.org/abs/2604.23947) — *GamED.AI* (Apr 2026): hierarchical multi-agent educational-game generation
- [arXiv:2503.12358](https://arxiv.org/abs/2503.12358) — *IPCGRL* (CoG 2025): language-instructed RL for procedural level generation

**Testing / playtesting**
- [arXiv:2511.02534](https://arxiv.org/abs/2511.02534) — *KLPEG* (knowledge-graph-enhanced playtesting)
- [arXiv:2503.20036](https://arxiv.org/abs/2503.20036) — *BugCraft* (Minecraft crash-bug reproduction)
- [arXiv:2410.02829](https://arxiv.org/abs/2410.02829) — *LLMs as game-difficulty testers*
- [arXiv:2507.09490](https://arxiv.org/abs/2507.09490) — *Lap* (Match-3 mobile playtest)
- [arXiv:2512.00560](https://arxiv.org/abs/2512.00560) — *SAGE* (semantic gray-box regression testing)
- *DeepMind Diplomacy* (FAIR 2022, Science 378) — strategic dialogue with humans

- [arXiv:2603.22706](https://arxiv.org/abs/2603.22706) — *How Far Can VLMs Go for Visual Bug Detection?* (Mar 2026): 19,738-keyframe study (single-prompt baseline prec. 0.50)
- [arXiv:2605.21443](https://arxiv.org/abs/2605.21443) — *TempGlitch* (May 2026): temporal-glitch VLM benchmark — 12 models stay near chance
- [arXiv:2604.11082](https://arxiv.org/abs/2604.11082) — *RESP* (Apr 2026): reference-guided sequential prompting for visual glitch detection
- [arXiv:2508.04895](https://arxiv.org/abs/2508.04895) — *Bug Frame Retrieval* (Aug 2025): VLM keyframe retrieval from bug-report videos (F1 0.79 top-1)
- [arXiv:2408.08396](https://arxiv.org/abs/2408.08396) — *Level Up Your Tutorials* (ECCV 2024 W): VLM game-tutorial quality assessment

**Engine-native gen / verification**
- *Verifying Game Logic in UE5 Blueprint via Model Checking* (Wayama et al. 2022)
- [arXiv:2601.23206](https://arxiv.org/abs/2601.23206) — small-LM dynamic content generation
- [arXiv:2603.07101](https://arxiv.org/abs/2603.07101) — *Goal-Playable-Patterns probe* (Mar 2026): open code LLMs hit pass@k=0.0 synthesizing compilable Unity goal-pattern code

---

## Coverage Map

| Engine | Generation | Evaluation |
|---|---|---|
| Unreal | AutoUE, DreamGarden, UnrealLLM, Cutscene Agent (MCP), SimWorld Studio | OmniGameArena (UE5 player bench) |
| Unity | AutoGDD-Unity, UniGen, MCP-Unity (MCP), ZeroShot 3D Map | — |
| Godot | GameCraft-Bench (end-to-end build) | GameDevBench (tutorial-style), GameCraft-Bench |
| Web / GUI | OpenGame, PlayCoder | OpenGame-Bench, PlayEval, V-GameGym, ProxyWar |
| Roblox | — | OpenGameEval (47 cases, Luau) |

---

## Contributing

Contributions are welcome, feel free to post an issue or submit a PR!

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

The curation in this list (selection, ordering, summaries, tables, timeline) is licensed under the MIT License — see [LICENSE](./LICENSE). Linked papers retain their original copyright.
