# Paper-1

当前本地工作树为 `cuc-ai-fpga`，分支为 `develop`，项目入口为 [Paper-1 v2.3 / PC 2.1](paper1-ai.md)。

开始修改前，运行 `git branch --show-current` 和 `git status` 核对分支及已有改动，再按 [AGENTS.md](../../AGENTS.md) 开发。

## Local Python

Use the source from the current checkout:

```powershell
$env:PYTHONPATH = (Resolve-Path agent/src).Path
python -B -c "import sr2fpga_agent; print(sr2fpga_agent.__file__)"
```
