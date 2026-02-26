# cute-PaperBanana-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that turns your paper's **Methodology** or **Raw Data** into a single paste-ready **Gemini Web** prompt — which then generates publication-ready academic figures.

No API calls. No code to run. Just copy → paste → get your figure.

## What it does

| Mode | You provide | You get |
|------|------------|---------|
| **Diagram** | Methodology text + Figure Caption | A detailed prompt → paste into Gemini → methodology/framework diagram |
| **Plot** | Raw Data (CSV/JSON/table) + Figure Caption | A detailed prompt → paste into Gemini → runnable Python script (pandas + seaborn + matplotlib) that exports PDF/SVG |

Supports Chinese and English in-figure text. Defaults to Chinese (简体中文).

## How it works

Inspired by [PaperBanana](https://github.com/dwzhu-pku/PaperBanana)'s multi-agent pipeline, compressed into a single prompt-only workflow:

```
Retriever  →  Planner  →  Stylist  →  Critic  →  Final Prompt
(pick        (detailed    (NeurIPS    (self-     (one paste-ready
 template)    figure       2025 style  check &    Gemini prompt)
              description) quantize)   revise)
```

Key design choice from PaperBanana: all intelligence is front-loaded into the **description quality** — the final Gemini prompt is minimal because the description is already precise and complete.

## Style

Follows **NeurIPS 2025** visual conventions:
- Soft pastels & scientific color palettes (no eye-burning primaries)
- Shape semantics: rounded rects for processing, cylinders for storage, grids for tensors
- Icon conventions: 🔥 = trainable, ❄️ = frozen, 🔍 = retrieval
- Domain-aware styling: Agent/LLM (narrative), CV/3D (geometric), Theory (minimalist)

## Install

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Example
cp SKILL.md ~/.agents/skills/gemini-diagram-prompt-zh/SKILL.md
```

Then invoke it in Claude Code — paste your methodology or data and it handles the rest.

## Quick example

**Input:**
```
Figure Caption: Overview of our retrieval-augmented generation framework

Methodology:
Our system first encodes the user query with a bi-encoder,
retrieves relevant passages from a vector database,
then feeds the concatenated context into a finetuned LLM decoder
to generate the final response...
```

**Output:** One long, detailed prompt you paste into Gemini Web → get a clean white-background framework diagram with proper academic styling.

## Acknowledgments

Built on ideas from [PaperBanana](https://github.com/dwzhu-pku/PaperBanana) by [@dwzhu-pku](https://github.com/dwzhu-pku).

## License

[MIT](LICENSE)
