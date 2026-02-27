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

## Full example: MCM/ICM 2025 Problem C — Model II with style transfer

Below is a complete end-to-end example using a real **2025 MCM/ICM Problem C** paper. We take the Model II section (comparing Rank-based vs. Percent-based scoring systems with Judge Save mechanism), drag the paper into Claude Code along with a reference image for style transfer, and the skill generates a paste-ready Gemini prompt.

### Workflow

```
1. Drag paper PDF + reference image into Claude Code
2. Tell the skill which section to visualize (e.g., "Model 2 的分析框架")
3. Skill outputs one paste-ready prompt
4. Copy prompt → paste into Gemini Web (with reference image in same message)
5. Click "Regenerate" 2-3 times → pick best result
```

> **Note:** The original paper text is not shown here. Only the generated prompt and result are displayed.

### Generated prompt (output of this skill)

<details>
<summary>Click to expand full prompt</summary>

~~~
你是一名资深学术图示绘制专家。
请根据以下详细描述生成一张高分辨率、论文发表级的学术图。

生成前请先在内部校验：
1. 内容是否忠实于 Figure Description 中列出的每个模块和连线？
2. 是否有未在描述中提及的多余元素？
3. 图内是否意外包含标题、图注或编号（如"图1""Figure 1"）？
若发现问题，在内部修正后再输出最终图像。

同一消息中的参考图仅用于风格迁移（illustrative 扁平插画图标风格、双语标注方式、
彩色粗箭头、callout 标注框、现代信息图感），禁止复刻参考图的具体内容（联邦学习、
设备异构性、服务器、Non-IID 等均不要出现）。

【Figure Description】

这张图展示 Model II 的完整分析框架——比较 Rank-based（排名组合）与 Percent-based
（百分比组合）两种评分体系，叠加 Judge Save（评委保送）机制的效果，最终指向
"Hybrid Meritocracy（混合精英制）"的建议。整体为从左到右的三分区水平叙事流，
白底，宽幅 16:9，现代学术信息图风格。

——左侧分区（约 20% 宽度）：Input Data / 输入数据——

最左侧垂直排列两个输入源。上方是"Judge Score / 评委打分"，用一个评委手持评分牌
的扁平插画图标装在圆角矩形中，填充暖金色底（#FEF3C7），描边深琥珀（#92400E），
代表专业评判。下方是"Fan Votes / 观众投票"，用一排观众举手或手机投票的扁平插画
图标装在圆角矩形中，填充淡紫底（#EDE9FE），描边深紫（#5B21B6），代表大众人气。
两个输入框各自向右伸出粗实线箭头（深灰 #374151），在进入中央分区前通过一个分叉
节点各分出两条支路，分别射入上行和下行方法框，减少线条冗余。

——中央分区（约 40% 宽度）：Scoring Methods / 评分方法——

中央分区用虚线圆角大矩形围起，底色极浅灰（#F9FAFB，10% 不透明度），内部呈 2×2 网格。

上行在大框顶部左侧有小标签"Without Judge Save / 无评委保送"（11pt，灰色）；
下行在大框下半部左侧有小标签"With Judge Save / 有评委保送"（11pt，灰色）。
上下行之间用一条水平虚线分隔，虚线正中间放一个小盾牌图标（绿色 #10B981），
旁标注"Judge Save Mechanism / 评委保送机制"（13pt 加粗绿色）。

四个单元格从左到右、从上到下：
(1) 左上"Rank Combination / 排名组合法"——圆角矩形，填充浅蓝（#DBEAFE），
    描边蓝（#2563EB），内部副标签 11pt"Combines ordinal ranks / 组合序数排名"。
(2) 右上"Percent Combination / 百分比组合法"——圆角矩形，填充浅粉（#FCE7F3），
    描边粉红（#DB2777），内部副标签 11pt"Combines weighted percentiles / 组合加权百分位"。
(3) 左下"Rank + Judge Save / 排名+评委保送"——与左上同色系蓝底，
    右上角叠加一枚绿色小盾牌徽章（#10B981）。
(4) 右下"Percent + Judge Save / 百分比+评委保送"——与右上同色系粉底，
    右上角同样叠加绿色小盾牌徽章。

——右侧分区（约 40% 宽度）：Key Findings / 关键发现——

右侧垂直排列三个发现面板，由上到下：

面板 1："Fan Favoritism / 粉丝偏好效应"。从中央"Percent Combination"框伸出
一条粗红色箭头（#EF4444）指向此面板。面板是一个圆角矩形，浅红底（#FEF2F2），
描边红色，内部上方放警告图标，紧跟大号加粗数字"84.2%"和文字"aligned with
Fan Votes Only / 与纯粉丝投票结果一致"；下方小字灰色对比信息"vs. Rank Combination:
only 7.9% / 排名法仅 7.9%"；最下方一行小斜体注释"Magnitude Effect / 量级效应"。

面板 2："Discrepancy Reduction / 分歧消减"。从中央下行两个"+Judge Save"框
各伸出一条绿色箭头（#10B981）汇聚指向此面板。面板是一个圆角矩形，浅绿底
（#ECFDF5），描边绿色，内部用"89 weeks → 43 weeks / 89 周 → 43 周"的对比呈现：
左侧"89"用浅灰色删除线淡化，右侧"43"用深绿加粗突出，中间一个朝下绿色箭头
标注"↓ 51.7%"。

面板 3（最底部，视觉上最突出）："Recommendation / 建议"。用比其他面板更大的
加粗圆角矩形框，填充浅绿（#D1FAE5），描边深绿（#065F46），2px 描边。内部居中
最大字："Hybrid Meritocracy / 混合精英制"（20pt 加粗），下方副标签
"Rank Combination + Judge Save = Professional Firewall / 排名法 + 评委保送 =
专业防火墙"（13pt），左侧有一个勾选图标（深绿色）。从中央"Rank + Judge Save"
单元格到此框有一条最粗的蓝绿色箭头（#0D9488，3px），标识为推荐路径。

——连线总结——

所有箭头采用正交肘形折线，转角保持直角或轻微圆角。线条语义：深灰实线 = 输入数据流；
红色粗实线 = 问题标识（粉丝偏好）；绿色实线 = 改善效果（Judge Save）；
蓝绿色最粗实线 = 推荐路径。数学算子或分叉点用小圆点标记。

——全局注意事项——

所有模块标签双语排列（English 在上较大，中文在下较小）。关键统计数字
（84.2%、7.9%、89、43、51.7%）用加粗突出显示。颜色语义统一：蓝系 =
排名法/专业性方向，粉红系 = 百分比法/粉丝偏向，绿系 = 解决方案/Judge Save/推荐，
红 = 问题/警告。图标风格与参考图一致：现代扁平插画，双色或柔和填充，无重阴影。

【Visual Spec】
- 画布：纯白底，宽高比 16:9
- 语言：双语（English 主标签 + 中文副标签）
- 调色板（HEX）：文字/线条 #1F2937；排名蓝 #2563EB（浅底 #DBEAFE）；
  百分比粉 #DB2777（浅底 #FCE7F3）；Judge Save 绿 #10B981（浅底 #D1FAE5 / #ECFDF5）；
  警告红 #EF4444（浅底 #FEF2F2）；评委金 #92400E（浅底 #FEF3C7）；
  投票紫 #5B21B6（浅底 #EDE9FE）；推荐蓝绿 #0D9488；Zone 底色 #F9FAFB
- 几何：圆角 12px；线宽 主线 2.0px / 推荐路径 3.0px / 细线 1.2px；
  虚线 dash 6px / gap 4px；箭头头部宽度≈线宽×4；折线转角直角或轻微圆角
- 字号：主标签 20pt 加粗无衬线；中文副标签 13pt；统计数字 16pt 加粗；
  框内说明 11pt；连线注释 11pt
- 图标：现代扁平插画风格（与参考图一致），每个关键模块最多 1 个
- 禁止：图标题/图注/编号/水印/渐变/重阴影/3D效果/衬线字体标签/Jet彩虹色
~~~

</details>

### Result from Gemini Web

Paste the prompt + reference image into Gemini Web in a single message:

![MCM 2025 Problem C — Model II analysis framework generated by Gemini](examples/mcm2025c-model2-result.png)

The figure faithfully renders the three-zone layout (Input → Scoring Methods → Key Findings), preserves the bilingual labels, color semantics (blue = rank-based, pink = percent-based, green = Judge Save, red = warning), and key statistics (84.2%, 51.7%, etc.) — all from a single paste-ready prompt.

### Why this matters

This example demonstrates several advantages of the prompt-only workflow:

- **Zero cost** — Gemini Web is free; no API calls needed
- **Fast iteration** — click "Regenerate" for 2-3 candidates, pick the best
- **Style transfer** — attach any reference image in the same message for visual consistency
- **Interactive refinement** — if a region is off, describe the fix in a follow-up message (e.g., "move the recommendation box lower", "remove the title text")
- **Non-CS papers welcome** — this example is from a math modeling competition, not a typical ML paper, yet the skill adapts to the domain

### Tips for this kind of workflow

1. Copy the full prompt into Gemini Web **with the reference image in the same message** — click "Regenerate" 2-3 times and pick the best
2. If the result is unsatisfactory, screenshot the output and send it back to Gemini alongside the original prompt, asking for targeted improvements
3. If Gemini adds "Figure 1" or a title, simply follow up with "请去掉图中的标题和编号"
4. For layout tweaks to a specific region, describe only that region's adjustment in a follow-up message

## Limitations

While the prompt-only workflow is convenient and free, there are clear trade-offs to be aware of:

| Limitation | Detail |
|------------|--------|
| **Text rendering** | Gemini's image generation can garble or misplace text — especially dense Chinese characters, small labels, and mathematical notation. You may need to regenerate several times. |
| **Layout precision** | The prompt specifies exact percentages, positions, and pixel values, but Gemini interprets them approximately. Fine-grained spatial control (e.g., "this box at exactly 20% width") is unreliable. |
| **Color accuracy** | HEX values in the prompt are suggestions, not guarantees. Gemini may shift hues or ignore subtle differences between similar colors. |
| **No programmatic control** | Unlike code-based tools (TikZ, Matplotlib, draw.io), you cannot fine-tune individual elements after generation. Each iteration requires a full regeneration. |
| **Consistency across regenerations** | Clicking "Regenerate" produces varied results. There is no seed or deterministic control — you are picking from a distribution. |
| **Complex diagrams** | For figures with many (>10) interconnected modules, Gemini may simplify, omit connections, or merge elements. The skill works best for mid-complexity diagrams. |
| **Reference image dependency** | Style transfer quality depends heavily on the reference image. Without one, results default to Gemini's generic style, which may not match your paper's aesthetic. |
| **Not camera-ready** | Output is raster (PNG), not vector. For final camera-ready submission, you may still need to redraw in a vector tool — but the Gemini output serves as a detailed visual draft and layout reference. |

For production-quality figures in published papers, consider using this skill's output as a **detailed visual blueprint**, then recreating it in a vector tool (Figma, Illustrator, draw.io, or TikZ) for pixel-perfect control.

## Acknowledgments

Built on ideas from [PaperBanana](https://github.com/dwzhu-pku/PaperBanana) by [@dwzhu-pku](https://github.com/dwzhu-pku).

## License

[MIT](LICENSE)
