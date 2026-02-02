# Ralph Agent 指令

## 概述

Ralph 是一个自主 AI 代理循环系统,反复运行 AI 编码工具(Amp 或 Claude Code),直到所有 PRD 项目完成。每次迭代都是一个全新的实例,具有干净的上下文。

## 命令

```bash
# 使用 Amp 运行 Ralph (默认)
./ralph.sh [max_iterations]

# 使用 Claude Code 运行 Ralph
./ralph.sh --tool claude [max_iterations]
```

## 关键文件

- `ralph.sh` - 生成新 AI 实例的 bash 循环(支持 `--tool amp` 或 `--tool claude`)
- `prompt.md` - 给每个 AMP 实例的指令
- `CLAUDE.md` - 给每个 Claude Code 实例的指令
- `prd.json.example` - PRD 格式示例

## 模式

- 每次迭代生成一个新的 AI 实例(Amp 或 Claude Code),具有干净的上下文
- 记忆通过 git 历史记录、`progress.txt` 和 `prd.json` 持久化
- 任务应该足够小,可以在一个上下文窗口内完成
- 始终用发现的模式更新 AGENTS.md,供未来迭代使用
