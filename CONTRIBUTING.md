# Contributing / 投稿规范

Submit an Issue or PR with a real Nano Banana 3 example. Include:

- The complete prompt actually used, without rewriting it to match an attractive image.
- Output preview, creator and public source linking the prompt to the result.
- Every required reference image, mask, style guide and multi-turn step, or a clear statement of what is missing.
- Known model and generation parameters, with evidence. Keep requested values separate from measured output.
- Usage notes and limitations. Failure studies are welcome when labeled accurately.

通过 Issue 或 PR 提交真实 Nano Banana 3 案例，包含完整原始提示词、效果图、原帖链接和作者账号；需要的参考图、蒙版、风格指南和多轮步骤应齐全。缺失部分直接说明，不能补编。已知参数附依据，区分提示词要求与实际输出。失败观察案例也可以收录。

## Editing the catalogue / 修改内容

Edit data/cases.json; it is the only content source for generated pages. Use the existing categories and bilingual title/usage/limitations fields. Preserve original prompt language in both editions. No API secret, access token or signed private-media URL belongs in the catalogue.

修改 data/cases.json，复用现有分类，并填写中英文标题、使用说明和局限。source 仅填写原帖链接、作者账号及作者主页；标题链接原帖，作者账号链接主页。两种语言页面使用同一份提示词，任何改编都明确标注；不写入密钥、Token 或带私密签名的素材链接。

Selected cases use a `studio` object with `model` and `aspectRatio` to generate Infera Lab trial links. Enable it only when the prompt and required inputs are complete and the studio supports the task. These are launch settings, not additional evidence about the source output. Reference images must still be uploaded by the reader. The builder adds campaign parameters for README, card and case-page entries.

适配在线体验的案例通过 `studio` 中的 `model` 和 `aspectRatio` 生成 Infera Lab 运行链接。仅为提示词和所需输入完整、且工作室支持的任务添加入口；这些是运行设置，不是来源作品的新增参数证据。参考图仍由读者上传。生成脚本统一添加首页、卡片和详情页的来源参数。

Run:

~~~~sh
python3 scripts/build.py
python3 scripts/build.py --check
~~~~

Review the generated English and Chinese README and case pages together. Files under docs/ are local research notes and are ignored by Git.

生成后一起检查中英文首页和案例页。docs/ 为本地研究笔记，已被 Git 忽略。

If a prompt is adapted, include a bilingual `adaptation` note explaining the change and whether the adapted version has been run. A preview from the source must be labeled as such. Preserve the creator and source link.

改编提示词时，用双语 `adaptation` 说明修改内容及是否已实测；来源作品预览不能作为适配版本的生成结果，保留原作者和来源链接。

Keep related adapted views in the same case with `variations`. Each entry includes a bilingual `title` and `input` requirement, the adapted `prompt`, its `sourceUrl`, and the source `preview` URL. Variations are shown within the case page and do not increase gallery case counts.

同一案例的相关适配视角使用 `variations`，逐项填写双语 `title`、输入要求 `input`、适配版 `prompt`、原帖 `sourceUrl` 和来源预览 `preview`。变体展示在案例页内，不重复计算画廊案例数。

## Original comparisons / 原创对比

Use the identical prompt and record every attempt, provider model ID, requested settings, output dimensions, date and file checksum. Keep each image in assets/benchmarks/. Include both outputs, even when one performs poorly; a single pair does not establish a model ranking.

同提示词对比必须记录完整尝试、服务方模型 ID、请求参数、输出尺寸、日期和文件校验值，图片保存于 assets/benchmarks/。两边结果都保留；不能用单组结果推断模型总体排名。
