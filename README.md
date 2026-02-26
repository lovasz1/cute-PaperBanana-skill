# cute-PaperBanana-skill

PaperBanana-inspired prompt-only workflow that outputs ONE paste-ready **Gemini Web** prompt for:

1. **Diagram** — a publication-ready methodology/framework diagram
2. **Plot** — a publication-ready plot via Python (pandas + seaborn + matplotlib)

Chinese/English in-figure text. No API calls needed.

## Inspired by

[PaperBanana](https://github.com/dwzhu-pku/PaperBanana) — Retriever → Planner → Stylist → Critic pipeline for academic figure generation.

## Usage

This is a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill (prompt-only). Place the `SKILL.md` file into your skills directory and invoke it through Claude Code.

### Input

Paste your **Methodology** (for diagram) or **Raw Data** (for plot) along with a **Figure Caption**, and the skill generates a single prompt you can paste directly into Gemini Web.

### Output

One paste-ready prompt following NeurIPS 2025 style guidelines, ready for Gemini Web to generate your academic figure.

## License

MIT
