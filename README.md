# Awesome Game Generation & Evaluation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated reading list of papers tracking the frontier of LLM/agent-driven **game generation** and **game-agent evaluation** — engine-native (Unity / Godot / Unreal), web/GUI, world-models, and benchmarks.

**Last updated:** 2026-05-04 · **Corpus:** 45 papers (Feb-2023 → Apr-2026)

## Why this list

The space spans many subfields — engine-side codegen, web-game generation, level/PCG generation, world-model "neural engines," and a fast-growing collection of benchmarks for both *building* games and *playing* them. Each paper is tagged on two axes:

- **Layer** — *Generation* (agent **builds** a game), *Evaluation* (agent **plays/judges** a game), *Survey/Methodology*, or hybrid.
- **Surface** — *Engine-native* (Unity/Unreal/Godot), *Web/GUI*, *3D scenes*, *world-model*.

<details>
<summary><b>Detailed Paper List</b> <i>(click to expand)</i></summary>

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
- [Other References](#other-references)
- [Coverage Map](#coverage-map)
- [Contributing](#contributing)
- [License](#license)

</details>

---

## Foundational Surveys

<details>
<summary><b>Interactive Generative Video → Generative Game Engine (Position + Survey)</b> (04/25) &nbsp; <a href="https://arxiv.org/abs/2503.17359">[Paper v1]</a> <a href="https://arxiv.org/abs/2504.21853">[Paper v2]</a></summary>

- **TL;DR:** Position paper proposes an **L0–L4 maturity ladder** for Interactive Generative Video (IGV) → Generative Game Engine (GGE), framing GameNGen / Genie / GameFactory under one taxonomy. Companion survey decomposes IGV systems into five modules — Generation, Control, Memory, Dynamics, Intelligence — and dedicates a full subdomain to gaming. Together they form the cleanest "where the world-model line is heading" anchor.

</details>

<details>
<summary><b>GPT for Games: An Updated Scoping Review (2020-2024)</b> (11/24) &nbsp; <a href="https://arxiv.org/abs/2411.00308">[Paper]</a></summary>

- **TL;DR:** Quantitative scoping review of **177 GPT-for-games articles** (122 from 2024 alone) organized into five canonical applications — PCG, mixed-initiative design, mixed-initiative gameplay, playing games, game user research. Complements Gallotta-2024's narrative roadmap with a numbers-driven literature view.

</details>

<details>
<summary><b>Procedural Content Generation in Games: A Survey with Insights on Emerging LLM Integration</b> (10/24) &nbsp; <a href="https://arxiv.org/abs/2410.15644">[Paper]</a></summary>

- **TL;DR:** Charts PCG history (search-based → ML → LLM) and positions LLMs as a disruption. Useful taxonomy for "what does *content* mean" — levels, rules, narratives, assets.

</details>

<details>
<summary><b>A Survey on Large Language Model-Based Game Agents</b> (04/24) &nbsp; <a href="https://arxiv.org/abs/2404.02039">[Paper]</a></summary>

- **TL;DR:** Reference architecture for **LLM agents *playing* games** — memory, reasoning, perception/action, multi-agent coordination. Genre-aware taxonomy (action vs sandbox vs strategy) sets requirements per game type.

</details>

<details>
<summary><b>LLMs and Games: A Survey and Roadmap</b> (02/24) &nbsp; <a href="https://arxiv.org/abs/2402.18659">[Paper]</a></summary>

- **TL;DR:** First broad survey of LLM × games. Maps where LLMs sit in the gameplay loop (NPC dialogue, content gen, game-master, design assistant, player) and outlines the roadmap. The seminal "are we doing this right?" paper.

</details>

## Engine-native Generation

<details>
<summary><b>Cutscene Agent — An LLM Agent Framework for Automated 3D Cutscene Generation</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.25318">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: Unreal Engine 5 (Level Sequencer) · MCP-mediated: ✅
- **TL;DR:** First peer-reviewed paper to put **MCP at the center of agent ↔ game-engine integration**. Embeds an MCP server inside UE5 (character/track, asset, camera template, scene-perception toolkits) with bidirectional state injection — agents see current Sequencer state and rendered frames before each decision. Ships **CutsceneBench** (65 scenarios × 5 complexity tiers, 8 frontier LLMs evaluated, 3-layer scoring). Authors note tool signatures carry no engine-specific assumptions.

</details>

<details>
<summary><b>AutoUE — Automated Generation of 3D Games in Unreal Engine via Multi-Agent Systems</b> (03/26) &nbsp; <a href="https://arxiv.org/abs/2603.07106">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal
- **TL;DR:** End-to-end Unreal-game pipeline coordinating multi-agent retrieval, scene composition, Blueprint/C++ codegen, and automated play-tests. Uses RAG over engine docs and embedded design patterns to suppress hallucinations.

</details>

<details>
<summary><b>MCP-Unity — Protocol-Driven Framework for Interactive 3D Authoring</b> (12/25) &nbsp; <a href="https://dl.acm.org/doi/10.1145/3757376.3771417">[Paper]</a></summary>

- Code: [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)
- **Layer:** Generation (authoring) · Engine: Unity · MCP-mediated: ✅
- **TL;DR:** Three-tier protocol-driven framework that *constrains* the LLM to a structured Unity command set rather than emitting runtime code — state-aware interactive dialogue replaces speculative codegen. Preliminary user study with 17 novice teenage learners reports high engagement and emergent concise conversational patterns. *(Maintainer's own work — flagged for transparency.)*

</details>

<details>
<summary><b>Zero-shot 3D Map Generation with LLM Agents</b> (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.10501">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity (TileWorldCreator plugin)
- **TL;DR:** Training-free **Actor + Critic dual-agent** that drives an existing PCG plugin via documentation-only prompting (no fine-tuning, no RL). Actor proposes parameters, Critic verifies against design intent, system iterates. **+20% task-success vs single-agent baselines.** A different point in the design space than UniGen / AutoUE — *thin LLM over established plugin* rather than full code synthesis.

</details>

<details>
<summary><b>UniGen — 90% Faster, 100% Code-Free: MLLM-Driven Zero-Code 3D Game Development</b> (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.26161">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity (with Unreal hooks)
- **TL;DR:** End-to-end **multi-agent zero-code** 3D game dev: Planning → Generation (C# scripts) → Automation (component binding, scene construction) → Debugging. Reports **91.4%** faster vs manual.

</details>

<details>
<summary><b>UnrealLLM — Towards Highly Controllable and Interactable 3D Scene Generation by LLM-powered PCG</b> (09/25) &nbsp; <a href="https://aclanthology.org/2025.findings-acl.994/">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal (UE5 PCG)
- **TL;DR:** Multi-agent NL→Unreal-PCG pipeline that grounds generation in **engine-native PCG blueprints** with a spline-based geometric control mechanism. Achieves GAS=7.71 in evaluation.

</details>

<details>
<summary><b>Automated Unity Game Template Generation from GDDs via NLP and Multi-Modal LLMs</b> (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.08847">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unity
- **TL;DR:** GDD → Unity prototype. Fine-tuned LLaMA-3 + custom integration package; 4.8/5 on compile, GDD adherence, modularity.

</details>

<details>
<summary><b>DreamGarden — A Designer Assistant for Growing Games from a Single Prompt</b> (10/24) &nbsp; <a href="https://arxiv.org/abs/2410.01791">[Paper]</a></summary>

- **Layer:** Generation · Engine: Unreal
- **TL;DR:** **Single-prompt → game-environment** designer assistant. LLM planner decomposes the prompt into a hierarchical action plan distributed across submodules; the user sees a "garden" of plans they can prune or seed.

</details>


## Web / GUI Game Generation

<details>
<summary><b>OpenGame — Open Agentic Coding for Games</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.18394">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: Web (HTML/Canvas/JS)
- **TL;DR:** End-to-end agentic web-game coder pairing *Template Skill* and *Debug Skill* with **GameCoder-27B** (continual pretraining + execution-grounded RL). Ships **OpenGame-Bench** (150 prompts, headless-browser exec + VLM judge).

</details>

<details>
<summary><b>PlayCoder — Making LLM-Generated GUI Code Playable</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.19742">[Paper]</a></summary>

- **Layer:** Generation + Eval · Engine: GUI / Web
- **TL;DR:** **PlayEval** (43 GUI apps) + **Play@k** metric: does the code run *without logical errors*? **PlayTester** is an LLM that *plays* the GUI to find logic bugs traditional tests miss.

</details>

## Symbolic / Mechanic / Level Generation

<details>
<summary><b>CreativeGame — Toward Mechanic-Aware Creative Game Generation</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.19926">[Paper]</a></summary>

- **Layer:** Generation (iterative) · Engine: Pygame
- **TL;DR:** Multi-agent system treating **mechanics as first-class planning objects** with programmatic rewards (no LLM-as-judge), lineage memory, and runtime validation. Version-to-version diffs make creative evolution inspectable.

</details>

<details>
<summary><b>Narrative-to-Scene Generation: An LLM-Driven Pipeline for 2D Game Environments</b> (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.04481">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** 2D tile scenes
- **TL;DR:** Story → keyframe → object-relation triples → asset-retrieved 2D scenes. Plug-in for Unity/Godot tile editors. Demonstrates *narrative coherence* as a generation target.

</details>

<details>
<summary><b>Game Generation via Large Language Models</b> (04/24) &nbsp; <a href="https://arxiv.org/abs/2404.08706">[Paper]</a></summary>

- **Layer:** Generation · Format: Video Game Description Language (VGDL)
- **TL;DR:** Earliest framework to generate **rules + levels jointly** (vs. just levels for an existing game). Influences the prompt-context choices visible in later work like CreativeGame.

</details>

<details>
<summary><b>MarioGPT — Open-Ended Text2Level Generation Through Large Language Models</b> (02/23) &nbsp; <a href="https://arxiv.org/abs/2302.05981">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** Mario-like 2D levels
- **TL;DR:** Fine-tunes GPT-2 on Mario tilemaps for **text-conditioned, novelty-driven level generation**. Widely cited as the canonical "LLM-for-PCG" work — every later paper benchmarks against or extends it.

</details>

## 3D World / Scene Generation

<details>
<summary><b>3Dify — A Framework for Procedural 3D-CG Generation Assisted by LLMs Using **MCP** and RAG</b> (10/25) &nbsp; <a href="https://arxiv.org/abs/2510.04536">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** 3D-CG via DCC tools (Blender, Unreal, Unity)
- **TL;DR:** Driver of DCC tools via MCP — bridges the engine and DCC space: enumerates Blender + **Unreal** + **Unity** MCP servers. Falls back to **Computer-Using Agent (CUA)** when MCP isn't available. RAG over tool manuals fights hallucinations. Built on the Dify platform.

</details>

<details>
<summary><b>Holodeck 2.0 — Vision-Language-Guided 3D World Generation with Editing</b> (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.05899">[Paper]</a></summary>

- **Layer:** Generation (assets/layout, no gameplay) · **Surface:** 3D scenes
- **TL;DR:** VLM-driven text-to-3D world: object extraction → asset synthesis → constraint layout, across realistic / cartoon / anime / cyberpunk styles, with edit-by-feedback.

</details>

## Game-Dev Agent Benchmarks (eval the builder)

<details>
<summary><b>GBQA — A Game Benchmark for Evaluating LLMs as Quality Assurance Engineers</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.02648">[Paper]</a></summary>

- **Layer:** Evaluation (autonomous QA agent) · **Surface:** 30 games / 124 human-verified bugs / 3 difficulty tiers
- **TL;DR:** Pipeline that **autonomously develops games and injects bugs at scale** with human-in-the-loop verification. Best agent — Claude-4.6-Opus in thinking mode — finds only **48.39%** of verified bugs. Distinct from TITAN (production MMORPG, narrow) by being public, reproducible, and difficulty-stratified.

</details>

<details>
<summary><b>GameDevBench — Evaluating Agentic Capabilities Through Game Development</b> (02/26) &nbsp; <a href="https://arxiv.org/abs/2602.11103">[Paper]</a></summary>

- **Layer:** Evaluation (of generation agents) · Engine: Godot tutorial codebases
- **TL;DR:** 132 tasks from Godot tutorials in dense codebases; agents edit shaders, sprites, animations. Solutions average **3× the code volume** of prior code benchmarks. Best agent solves only **54.5%** (drops to **31.6%** on 2D-graphics work). Image+video feedback raises Sonnet 4.5 from 33.3% → 47.7%.

</details>

## Game-Playing Agent Benchmarks (eval the player)

<details>
<summary><b>GameWorld — Standardized & Verifiable Evaluation of Multimodal Game Agents</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2604.07429">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 34 games / 170 tasks
- **TL;DR:** Multimodal-agent gameplay benchmark with **state-verifiable metrics** (not heuristic judges). Compares **computer-use** (raw mouse/kbd) vs **generalist** (semantic action) interfaces.

</details>

<details>
<summary><b>SIMA 2 — A Generalist Embodied Agent for Virtual Worlds</b> (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.04797">[Paper]</a></summary>

- **Layer:** Evaluation (agent capability) · **Surface:** Diverse 3D virtual worlds
- **TL;DR:** Gemini-grounded **generalist embodied agent** with self-improvement loops. Generalizes to **unseen** virtual worlds and substantially closes the human-performance gap. The most capable game-playing baseline as of late 2025.

</details>

<details>
<summary><b>GVGAI-LLM — Evaluating LLM Agents with Infinite Games</b> (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.08501">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** ASCII/arcade games via VGDL
- **TL;DR:** Builds on GVGAI to *generate* fresh games and levels endlessly, side-stepping contamination. Reveals **persistent spatial-reasoning and planning gaps** in LLMs.

</details>

<details>
<summary><b>TextQuests — How Good are LLMs at Text-Based Video Games?</b> (07/25) &nbsp; <a href="https://arxiv.org/abs/2507.23701">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Infocom interactive fiction (Zork-style) — games requiring 30+ hours and hundreds of precise actions
- **TL;DR:** Pure intrinsic long-context reasoning — **no external tools or walkthroughs** allowed. Tests sustained exploration and trial-and-error in massive text worlds.

</details>

<details>
<summary><b>Orak — A Foundational Benchmark for Training and Evaluating LLM Agents on Diverse Video Games</b> (06/25) &nbsp; <a href="https://arxiv.org/abs/2506.03610">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 12 commercial-style games across all major genres (FPS, RPG, MOBA, racing, fighting…)
- **TL;DR:** First benchmark to bundle a **plug-and-play MCP-based interface** with a fine-tuning dataset of expert LLM trajectories, plus leaderboard / battle-arena / ablation modes. Genre breadth + MCP-native interface.

</details>

<details>
<summary><b>VS-Bench — Evaluating VLMs for Strategic Abilities in Multi-Agent Environments</b> (06/25) &nbsp; <a href="https://arxiv.org/abs/2506.02387">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 10 vision-grounded multi-agent environments (cooperative / competitive / mixed-motive)
- **TL;DR:** Three-axis VLM evaluation: **perception** (element recognition), **strategic reasoning** (next-action prediction accuracy), **decision-making** (normalized episode return). Best model: 46.6% next-action prediction / 31.4% normalized return.

</details>

<details>
<summary><b>lmgame-Bench — How Good are LLMs at Playing Games?</b> (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.15146">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Platformer / puzzle / narrative
- **TL;DR:** Identifies **brittle vision, prompt sensitivity, contamination** as the three blockers. Provides Gym-style API + perception + memory scaffolds. Shows RL on one game transfers to unseen games and *external* planning tasks.

</details>

<details>
<summary><b>gg-bench — Measuring General Intelligence with Generated Games</b> (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.07215">[Paper]</a></summary>

- **Layer:** Evaluation (and meta: a *data-generating process*) · **Surface:** LLM-generated 2-player turn-based strategy games (Gym-style)
- **TL;DR:** Strong contamination defense by construction — an LLM writes new games + Gym implementations; RL self-play trains opponents; candidate LLMs are scored by win-rate. Frontier chat models score 7–9%; reasoning models reach 31–36% — vast headroom on a benchmark that *cannot* be memorized because the games didn't exist before evaluation.

</details>

<details>
<summary><b>TALES — Text Adventure Learning Environment Suite</b> (04/25) &nbsp; <a href="https://arxiv.org/abs/2504.14128">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Unifies Jericho / ALFWorld / ScienceWorld / TextWorld / TextWorldExpress
- **TL;DR:** First **unified** benchmark across the canonical text-adventure environments, with a four-skill taxonomy (spatial / deductive / inductive / grounded). Best models <15% on human-targeted games. Engine-graded state verification.

</details>

<details>
<summary><b>GameArena — Evaluating LLM Reasoning through Live Computer Games</b> (12/24) &nbsp; <a href="https://arxiv.org/abs/2412.06394">[Paper]</a></summary>

- **Layer:** Evaluation (live-human variant) · **Surface:** Akinator / Taboo / Bluffing
- **TL;DR:** Dynamic benchmark using interactive games to capture **step-by-step reasoning traces** with humans-in-the-loop. 2,000+ sessions; resists data contamination and saturation that plague static benchmarks.

</details>

<details>
<summary><b>BALROG — Benchmarking Agentic LLM and VLM Reasoning On Games</b> (11/24) &nbsp; <a href="https://arxiv.org/abs/2411.13543">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** Mixed RL environments incl. **NetHack**
- **TL;DR:** Cross-environment agentic-reasoning benchmark spanning easy human tasks to extremely-hard NetHack-class challenges. Surprising finding: **adding visuals *hurts* most current models** — points to vision–reasoning integration as the bottleneck.

</details>

<details>
<summary><b>GameBench — Evaluating Strategic Reasoning Abilities of LLM Agents</b> (06/24) &nbsp; <a href="https://arxiv.org/abs/2406.06613">[Paper]</a></summary>

- **Layer:** Evaluation · **Surface:** 9 strategy game environments
- **TL;DR:** Cross-domain strategic-reasoning benchmark with CoT and Reasoning-via-Planning scaffolds. Shows neither GPT-3 nor GPT-4 approach human play.

</details>

## Procedural Content Generation Benchmarks

<details>
<summary><b>The Procedural Content Generation Benchmark</b> (03/25) &nbsp; <a href="https://arxiv.org/abs/2503.21474">[Paper]</a></summary>

- **Layer:** Evaluation (of generators) · **Surface:** 12 PCG tasks with multiple variants
- **TL;DR:** Open-source testbed standardizing **quality / diversity / controllability** metrics across PCG problems. Establishes baselines (random, ES, GA) — what an LLM-generator must beat.

</details>

## Automated Game Testing & Playtesting

<details>
<summary><b>SMART — Coverage-Aware Game Playtesting with LLM-Guided RL</b> (12/25) &nbsp; <a href="https://arxiv.org/abs/2512.12706">[Paper]</a></summary>

- Year: 2025
- **Layer:** Evaluation (playtesting) · **Surface:** Overcooked + Minecraft
- **TL;DR:** First framework to fuse **structural code-coverage rewards** (from AST diffs of game updates) with **LLM-derived semantic-intent rewards** in a single hybrid RL signal. **94% branch coverage of modified code (~2× baseline RL) + 98% task completion.**

</details>

<details>
<summary><b>TITAN — Leveraging LLM Agents for Automated Video Game Testing</b> (09/25) &nbsp; <a href="https://arxiv.org/abs/2509.22170">[Paper]</a></summary>

- **Layer:** Evaluation (QA of *running* games) · **Surface:** MMORPGs (PC + mobile)
- **TL;DR:** State abstraction + action prioritization + reflective long-horizon reasoning + LLM bug-oracle. **95% task completion** on commercial MMORPGs; deployed in 8 real QA pipelines; found 4 bugs traditional methods missed.

</details>

<details>
<summary><b>VideoGameQA-Bench — Evaluating VLMs for Video Game Quality Assurance</b> (05/25) &nbsp; <a href="https://arxiv.org/abs/2505.15952">[Paper]</a></summary>

- **Layer:** Evaluation (visual QA) · **Surface:** 9 tasks, 4,786 questions, 800+ games (image + video)
- **TL;DR:** Industry-grade **VLM** benchmark for visual unit testing, visual regression, needle-in-haystack, **glitch detection**, and bug-report generation. GPT-4o 82.8% on image-glitch detection; Gemini-2.5-Pro 78.1% on video-glitch.

</details>

## MCP Benchmarks (sibling protocols)

> Benchmarks that evaluate agents against MCP servers in *non-game* domains. They establish methodology and provide structural baselines for cross-domain MCP evaluation.

<details>
<summary><b>MCP-Universe — Benchmarking LLMs with Real-World MCP Servers</b> (08/25) &nbsp; <a href="https://arxiv.org/abs/2508.14704">[Paper]</a></summary>

- **Layer:** Evaluation (MCP tool-use) · **Surface:** 11 servers, 6 domains (Location Navigation, Repository Management, Financial Analysis, **3D Design**, Browser Automation, Web Searching), 231 tasks
- **TL;DR:** Leading general-purpose MCP benchmark; explicitly includes a **3D Design** domain. Headline: GPT-5 43.7%, Claude 4 Sonnet 29.4%. Provides a useful ceiling baseline for "what's currently feasible on MCP tool-use."

</details>

---

## World Models as Game Engines

> Batched separately because the world-model line answers "do you even need an engine?" — a structurally different question from the engine-mediated work above.

<details>
<summary><b>Matrix-Game (v1 / v2 / v3) — Open-Source Streaming World Models</b> (04/26) &nbsp; <a href="https://arxiv.org/abs/2506.18701">[Paper v1]</a> <a href="https://arxiv.org/abs/2508.13009">[Paper v2]</a> <a href="https://arxiv.org/abs/2604.08995">[Paper v3]</a></summary>

- **Layer:** Generation · **Surface:** Minecraft-foundational; Matrix-Game-MC dataset (2700h unlabeled + 1000h labeled)
- **TL;DR:** Cleanest open-source line of evidence that world models can sustain real-time **and** long-horizon together. v1: 17B foundation. v2: few-step autoregressive streaming diffusion. v3: memory-augmented 720p real-time longform.

</details>

<details>
<summary><b>Hunyuan-GameCraft (v1 + v2) — Cross-Game Interactive World Models with NL Instructions</b> (11/25) &nbsp; <a href="https://arxiv.org/abs/2506.17201">[Paper v1]</a> <a href="https://arxiv.org/abs/2511.23429">[Paper v2]</a></summary>

- **Layer:** Generation · **Surface:** **100+ AAA games**, 1M+ gameplay recordings
- **TL;DR:** Largest cross-game industrial-scale world-model dataset to date. v1 unifies keyboard/mouse into shared camera space + distillation for real-time. v2 adds **free-form NL instruction control** — instruction-following interactive worlds.

</details>

<details>
<summary><b>WHAM / Muse — World and Human Action Models towards Gameplay Ideation</b> (02/25) &nbsp; <a href="https://www.nature.com/articles/s41586-025-08600-3">[Paper]</a></summary>

- Follow-up: [WHAMM real-time Quake II](https://www.microsoft.com/en-us/research/articles/whamm-real-time-world-modelling-of-interactive-environments/)
- **Layer:** Generation (frame + action) · **Surface:** Bleeding Edge gameplay (1B image/action pairs, 7+ years)
- **TL;DR:** First **Nature-published** world model that *jointly* models environment dynamics and human controller actions. WHAMM follow-up reaches ~10 FPS on Quake II and ships via **Copilot Labs** — the only world-model in the corpus with consumer-facing deployment. Treats *human action* as a first-class output.

</details>

<details>
<summary><b>GameFactory — Creating New Games with Generative Interactive Videos</b> (01/25) &nbsp; <a href="https://arxiv.org/abs/2501.08325">[Paper]</a></summary>

- **Layer:** Generation · **Surface:** GF-Minecraft dataset; multi-phase training with domain adapter
- **TL;DR:** Tackles **scene-generalizable** action control. Domain adapter decouples game-style learning from action control so action-conditioned generation transfers to *new* scenes via open-domain video-diffusion priors.

</details>

<details>
<summary><b>GameNGen — Diffusion Models Are Real-Time Game Engines</b> (08/24) &nbsp; <a href="https://arxiv.org/abs/2408.14837">[Paper]</a></summary>

- **Layer:** Generation (frame-by-frame, no engine) · **Surface:** Diffusion model trained on DOOM
- **TL;DR:** First neural game engine: a diffusion model predicts next frames from prior frames + actions.

</details>

<details>
<summary><b>Genie — Generative Interactive Environments</b> (02/24) &nbsp; <a href="https://arxiv.org/abs/2402.15391">[Paper]</a></summary>

- **Layer:** Generation (foundation model) · **Surface:** 11B foundation world model
- **TL;DR:** First **action-controllable** generative interactive environment trained unsupervised on 200k+ hours of internet gameplay video. Latent-action space transfers — enables generalist agents trained on imitation.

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

**Eval-the-player benchmarks (strategy / Pokémon / chess)**
- [arXiv:2503.04094](https://arxiv.org/abs/2503.04094) — *PokéChamp* expert-level minimax language agent
- *PokeAgent Challenge* (NeurIPS Competition Track 2025)
- [arXiv:2509.16610](https://arxiv.org/abs/2509.16610) — *LLMsPark*: strategic-gaming benchmark
- [arXiv:2508.03368](https://arxiv.org/abs/2508.03368) — *Game Reasoning Arena* (board-game framework)

**Generation / world-models / agents**
- [arXiv:2411.00769](https://arxiv.org/abs/2411.00769) — *GameGen-X*: open-world game video generation
- [arXiv:2507.08892](https://arxiv.org/abs/2507.08892) — *Multi-Actor Generative AI as a Game Engine* (DeepMind)
- *Voyager* (Wang et al. 2024) — Minecraft open-ended embodied agent
- *Lumine* (Tan et al. 2025) — generalist agents in 3D open worlds
- [arXiv:2603.14724](https://arxiv.org/abs/2603.14724) — *GameUIAgent* (UI-design pipeline → Figma)

**Other PCG / level generation**
- [arXiv:2406.11875](https://arxiv.org/abs/2406.11875) — *ChatPCG* (LLM-driven reward design for PCG)
- [arXiv:2502.10906](https://arxiv.org/abs/2502.10906) — *PCGRLLM* (RL reward design via LLMs)
- [arXiv:1702.00539](https://arxiv.org/abs/1702.00539) — *PCGML* (Summerville et al. 2018) — foundational
- [arXiv:2302.05817](https://arxiv.org/abs/2302.05817) — *Level Generation Through LLMs* (Todd et al. 2023)
- *Gavel* (Todd et al. 2024) — generating games via evolution + LM
- *Sketch2Scene* (Xu et al. 2024) — sketch → 3D game scene
- *PANGeA* (Buongiorno et al. 2024) — narrative for turn-based RPG

**Testing / playtesting**
- [arXiv:2511.02534](https://arxiv.org/abs/2511.02534) — *KLPEG* (knowledge-graph-enhanced playtesting)
- [arXiv:2503.20036](https://arxiv.org/abs/2503.20036) — *BugCraft* (Minecraft crash-bug reproduction)
- [arXiv:2410.02829](https://arxiv.org/abs/2410.02829) — *LLMs as game-difficulty testers*
- [arXiv:2507.09490](https://arxiv.org/abs/2507.09490) — *Lap* (Match-3 mobile playtest)
- [arXiv:2512.00560](https://arxiv.org/abs/2512.00560) — *SAGE* (semantic gray-box regression testing)
- *DeepMind Diplomacy* (FAIR 2022, Science 378) — strategic dialogue with humans

**Engine-native gen / verification**
- *Verifying Game Logic in UE5 Blueprint via Model Checking* (Wayama et al. 2022)
- [arXiv:2601.23206](https://arxiv.org/abs/2601.23206) — small-LM dynamic content generation

---

## Coverage Map

| Engine | Generation | Evaluation |
|---|---|---|
| Unreal | AutoUE, DreamGarden, UnrealLLM, Cutscene Agent (MCP) | — |
| Unity | AutoGDD-Unity, UniGen, MCP-Unity (MCP), ZeroShot 3D Map | — |
| Godot | — | GameDevBench (tutorial-style) |
| Web / GUI | OpenGame, PlayCoder | OpenGame-Bench, PlayEval |

---

## Contributing

Contributions are welcome, feel free to post an issue or submit a PR!

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

The curation in this list (selection, ordering, summaries, tables, timeline) is licensed under the MIT License — see [LICENSE](./LICENSE). Linked papers retain their original copyright.
