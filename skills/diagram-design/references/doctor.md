# 环境诊断

当用户要求运行诊断、健康检查或首次运行排障时，或调用 `/diagram-design:doctor` 或 `/doctor` 时，加载本文件。

目标是生成一次性报告，检查本地是否具备 Diagram Design 导入/导出和命令路由的就绪条件，不修改用户文件，也不安装依赖。

从本加载的参考文件解析 Diagram Design 安装位置，而非用户当前工作目录。普通项目目录是调用诊断的预期位置，不得视为仓库路径错误。

使用两种诊断模式：

- **已安装技能模式**（默认）：检查运行时和解析到的技能安装。不要求仅维护者才有的仓库文件。
- **维护者检出模式**：仅当解析到的安装根目录包含 `CONTRIBUTING.md`、`.github/workflows/ci.yml` 和 `scripts/verify-plugin-package.py` 时使用。追加下方的仓库完整性检查。

## 输入

可选标志：

- `--strict` — 在最终摘要中将警告视为失败。
- `--json` — 除人类可读摘要外，额外输出机器可读的 JSON 报告。

未提供标志时，以标准模式运行。

## 必需检查

按以下顺序运行所有检查，每项报告为 `pass`、`warn` 或 `fail`。

1. Python 运行时
- 先解析 `python3`，再解析 `python`。在 PATH 上但无法报告自身版本的名称不算解析成功：继续尝试下一个候选。（Windows 自带 `python3` 应用执行别名，是 Microsoft Store 存根而非解释器，且位于 python.org 安装之前。）完全无法启动的名称同样视为无效，报告为失败检查而非终止运行。
- 要求版本 >= 3.10。
- 未找到 Python 解释器时 `fail`。
- 版本低于 3.10 时 `fail`。

2. PNG 导出所需的 Playwright 可用性
- 检查当前 Python 解释器中 Playwright 导入是否可用（`import playwright`）；不要求可选的包版本属性。
- 验证该解释器中默认无头 Chromium 能启动并在探测后关闭。包括仅安装 headless-shell 的受支持情况；默认 PNG 导出不要求完整 Chromium 可执行文件路径。浏览器启动限时 5 秒，子进程探测限时 10 秒，超时后终止所属探测进程树。Windows 进程树清理和父进程回收各额外限时 2 秒；清理失败报告为警告。
- 缺失时标记 `warn`，并报告宿主环境须提供经批准的 Playwright 安装和兼容浏览器。
- 绝不自动安装依赖。

3. 预期脚本存在性（仅维护者检出模式）
- 验证以下仓库脚本存在：
  - `scripts/verify-drawio-import.py`
  - `scripts/verify-mermaid-import.py`
  - `scripts/verify-excalidraw-import.py`
  - `scripts/verify-plantuml-import.py`
  - `scripts/verify-motion.py`
  - `scripts/lint-skin.py`
  - `scripts/verify-docs-sync.py`
- 维护者检出模式下脚本缺失为 `fail`。
- 已安装技能模式下，报告维护者脚本不适用；其缺失不算警告或失败。

4. 插件接线面（仅维护者检出模式）
- 验证 Claude 命令文件存在并指向其参考文件：
  - `commands/export-diagram.md` -> `references/export.md`
  - `commands/import-drawio.md` -> `references/import-drawio.md`
  - `commands/import-mermaid.md` -> `references/import-mermaid.md`
  - `commands/import-excalidraw.md` -> `references/import-excalidraw.md`
  - `commands/import-plantuml.md` -> `references/import-plantuml.md`
  - `commands/profile.md` -> `references/profiles.md`
  - `commands/doctor.md` -> `references/doctor.md`
- 验证 Pi 提示文件存在并指向其参考文件：
  - `prompts/export-diagram.md` -> `references/export.md`
  - `prompts/import-mermaid.md` -> `references/import-mermaid.md`
  - `prompts/import-excalidraw.md` -> `references/import-excalidraw.md`
  - `prompts/import-plantuml.md` -> `references/import-plantuml.md`
  - `prompts/profile.md` -> `references/profiles.md`
  - `prompts/doctor.md` -> `references/doctor.md`
- 文件缺失为 `fail`。
- 参考路由不匹配为 `fail`。
- 已安装技能模式下，报告维护者命令/提示接线不适用；仓库路由树部分或完全缺失不算失败。

5. 常见路径错误
- 验证解析到的安装根目录下的 `SKILL.md`。不要相对用户当前项目搜索，也不要指示用户进入维护者仓库。
- 路径含空格且提供的命令示例未加引号时，检测 Windows 路径引号风险。
- 检测对不存在的本地已安装技能路径的引用（若命令输出包含）。
- 标记为 `warn` 并给出精确修复建议。
- 解析到的 `SKILL.md` 缺失时，应建议重装或更新 Diagram Design，而非切换到仓库检出。

## 输出契约

始终打印：

1. 一行紧凑摘要：
- `Doctor summary: <PASS|WARN|FAIL> (<pass_count> pass, <warn_count> warn, <fail_count> fail)`

2. 每项检查一行的清单：
- `[PASS] Python 3.11.9 found at ...`
- `[WARN] Playwright not installed ...`
- `[FAIL] Missing scripts/verify-docs-sync.py`

3. 仅在存在 warn/fail 时输出 `Next actions` 部分。

4. 若存在 `--json`，追加 JSON 对象，包含：
- `status`、`counts`、`checks[]`（`name`、`status`、`message`、`fix` 可选）、`timestamp`。

## 安全与行为规则

- 仅只读诊断：不修改文件，不安装包，不运行破坏性 git 命令。
- 任何命令意外失败时，捕获 stderr 并继续剩余检查。
- 未经本次运行直接验证，绝不声称检查通过。
- 优先给出明确、可复制粘贴的修复命令。

## 示例结果

```text
Doctor summary: WARN (6 pass, 2 warn, 0 fail)
[PASS] Python 3.11.9 found at /usr/bin/python3
[WARN] Playwright package not found in active interpreter
[PASS] scripts/verify-drawio-import.py present
...

Next actions
- Provision an approved PNG export renderer, then re-run the doctor check
- Re-run: /diagram-design:doctor --strict
```