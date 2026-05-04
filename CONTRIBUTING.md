# Contributing

Thanks for helping keep this list current. Contributions are welcome via PR or issue.

## What belongs here

Papers, benchmarks, and frameworks that advance LLM/agent-driven **game generation** or **game-agent evaluation** — engine-native, web/GUI, symbolic/PCG, 3D scenes, world-models, or testing/QA.

Strong candidates:

- Peer-reviewed publications (NeurIPS, ICML, ICLR, ACL, CHI, IEEE Conf. on Games, AAAI, AIIDE, SIGGRAPH/SIGGRAPH Asia, IEEE TG).
- arXiv preprints from established research groups with reproducible methodology.
- Industry-released benchmarks with public artifacts.

Out of scope (please don't submit):

- Generic LLM-codegen papers without a games angle.
- Pure RL papers with no LLM/VLM agent component.
- Marketing posts, single-author student projects without methodology, or unmaintained demo repos.

## Per-paper entry schema

Place the entry under the matching section. If no section fits, propose one in the PR.

```markdown
### Paper Title — short subtitle if useful
- **Authors:** Author A, Author B, ... · YEAR (venue if applicable)
- **Paper:** [arXiv:NNNN.NNNNN](https://arxiv.org/abs/NNNN.NNNNN)
- **Layer:** Generation / Evaluation / Survey / Testing (or hybrid)
- **Engine / Surface:** Unity / Unreal / Godot / Web / Pygame / 3D / VGDL / world-model / ...
- **TL;DR:** One or two sentences saying what is *distinctive* — not what is generic.
```

Fields used elsewhere in the list (use them when they apply):

- **MCP-mediated:** mark with check if the paper uses Model Context Protocol.
- **Code:** GitHub link if the paper ships an open implementation.
- **DOI:** for non-arXiv venues (Nature, ACM, IEEE).

## Tagging conventions

- **Layer**: G = Generation, E = Evaluation, S = Survey, T = Testing/QA, M = Methodology. A paper can have multiple.
- **Surface**: pick the most specific (Unity / Unreal / Godot / Web / Pygame / 2D-tile / 3D-scene / PCG-toolbox / world-model / strategy / IF).
- The TL;DR should answer "what does only this paper contribute?" — generic descriptions are noise.

## When you submit a PR

- Add an entry in the appropriate section.
- Update the **Coverage Map** if the paper opens a new engine × layer cell.
- Update the **Corpus Timeline** Mermaid diagram with the paper's arXiv submission month.
- Add a row to the **Generation Papers** or **Evaluation & Benchmark Papers** table.
- Update the year totals in the **Papers per year by category** table.
- Increment the corpus count in the header line and update the **Last updated** date.

For tier-3 / linked-only entries (papers worth a mention but not a full section), add to **Other References**.

## Style

- Keep voice tight and opinionated. Prefer one strong sentence to three hedged ones.
- All metrics must be sourced from the cited paper.
- Don't speculate or invent.
- Match the existing voice and formatting.

## Issues

If you don't have time to open a PR, open an issue with:

- Paper title and link
- One-sentence reason it belongs
- Suggested section

Maintainers will triage.
