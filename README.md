# Ralph

![Ralph](ralph.webp)

Ralph 是一个自主 AI 代理循环系统,反复运行 AI 编码工具([Amp](https://ampcode.com) 或 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)),直到所有 PRD 项目完成。每次迭代都是一个全新的实例,具有干净的上下文。记忆通过 git 历史记录、`progress.txt` 和 `prd.json` 持久化。

基于 [Geoffrey Huntley 的 Ralph 模式](https://ghuntley.com/ralph/)。

[阅读我关于如何使用 Ralph 的深度文章](https://x.com/ryancarson/status/2008548371712135632)

## 前置要求

- 安装并认证以下 AI 编码工具之一:
  - [Amp CLI](https://ampcode.com) (默认)
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`npm install -g @anthropic-ai/claude-code`)
- 安装 `jq` (macOS 上使用 `brew install jq`)
- 为你的项目准备一个 git 仓库

## 设置

### 选项 1: 复制到你的项目

将 ralph 文件复制到你的项目中:

```bash
# 从你的项目根目录
mkdir -p scripts/ralph
cp /path/to/ralph/ralph.sh scripts/ralph/

# 根据你选择的 AI 工具复制提示词模板:
cp /path/to/ralph/prompt.md scripts/ralph/prompt.md    # 用于 Amp
# 或
cp /path/to/ralph/CLAUDE.md scripts/ralph/CLAUDE.md    # 用于 Claude Code

chmod +x scripts/ralph/ralph.sh
```

### 选项 2: 全局安装技能

将技能复制到你的 Amp 或 Claude 配置中,以便在所有项目中使用:

**对于 AMP**
```bash
cp -r skills/prd ~/.config/amp/skills/
cp -r skills/ralph ~/.config/amp/skills/
```

**对于 Claude Code**
```bash
cp -r skills/prd ~/.claude/skills/
cp -r skills/ralph ~/.claude/skills/
```

### 配置 Amp 自动切换(推荐)

添加到 `~/.config/amp/settings.json`:

```json
{
  "amp.experimental.autoHandoff": { "context": 90 }
}
```

这将启用上下文填满时的自动切换功能,允许 Ralph 处理超出单个上下文窗口的大型任务。

## 工作流程

### 1. 创建 PRD

使用 PRD 技能生成详细的需求文档:

```
加载 prd 技能并为 [你的功能描述] 创建 PRD
```

回答澄清问题。该技能会将输出保存到 `tasks/prd-[feature-name].md`。

### 2. 将 PRD 转换为 Ralph 格式

使用 Ralph 技能将 markdown PRD 转换为 JSON:

```
加载 ralph 技能并将 tasks/prd-[feature-name].md 转换为 prd.json
```

这将创建 `prd.json`,其中包含为自主执行而结构化的用户任务。

### 3. 运行 Ralph

```bash
# 使用 Amp (默认)
./scripts/ralph/ralph.sh [max_iterations]

# 使用 Claude Code
./scripts/ralph/ralph.sh --tool claude [max_iterations]
```

默认为 10 次迭代。使用 `--tool amp` 或 `--tool claude` 选择你的 AI 编码工具。

Ralph 将:
1. 创建功能分支(从 PRD 的 `branchName`)
2. 选择 `passes: false` 的最高优先级任务
3. 实现该单个任务
4. 运行质量检查(类型检查、测试)
5. 如果检查通过则提交
6. 更新 `prd.json` 将任务标记为 `passes: true`
7. 将学习内容追加到 `progress.txt`
8. 重复直到所有任务通过或达到最大迭代次数

## 关键文件

| 文件 | 用途 |
|------|---------|
| `ralph.sh` | 生成新 AI 实例的 bash 循环(支持 `--tool amp` 或 `--tool claude`) |
| `prompt.md` | Amp 的提示词模板 |
| `CLAUDE.md` | Claude Code 的提示词模板 |
| `prd.json` | 包含 `passes` 状态的用户任务(任务列表) |
| `prd.json.example` | PRD 格式示例供参考 |
| `progress.txt` | 仅追加的学习内容供未来迭代使用 |
| `skills/prd/` | 生成 PRD 的技能 |
| `skills/ralph/` | 将 PRD 转换为 JSON 的技能 |

## 核心概念

### 每次迭代 = 新的上下文

每次迭代会生成一个**新的 AI 实例**(Amp 或 Claude Code),具有干净的上下文。迭代之间唯一的记忆是:
- Git 历史记录(来自之前迭代的提交)
- `progress.txt`(学习内容和上下文)
- `prd.json`(哪些任务已完成)

### 小任务

每个 PRD 项目应该足够小,可以在一个上下文窗口内完成。如果任务太大,LLM 会在完成之前耗尽上下文,产生质量差的代码。

合适大小的任务:
- 添加数据库列和迁移
- 向现有页面添加 UI 组件
- 使用新逻辑更新服务器操作
- 向列表添加过滤下拉菜单

太大的任务(需要拆分):
- "构建整个仪表板"
- "添加身份验证"
- "重构 API"

### AGENTS.md 更新至关重要

每次迭代后,Ralph 会用学习内容更新相关的 `AGENTS.md` 文件。这很关键,因为 AI 编码工具会自动读取这些文件,所以未来的迭代(和未来的人类开发者)都能从发现的模式、注意事项和约定中受益。

添加到 AGENTS.md 的示例:
- 发现的模式("此代码库使用 X 来实现 Y")
- 注意事项("更改 W 时不要忘记更新 Z")
- 有用的上下文("设置面板在组件 X 中")

### 反馈循环

Ralph 只有在存在反馈循环的情况下才能工作:
- 类型检查捕获类型错误
- 测试验证行为
- CI 必须保持绿色(损坏的代码会在迭代中累积)

### UI 任务的浏览器验证

前端任务必须在验收标准中包含"使用 dev-browser 技能在浏览器中验证"。Ralph 将使用 dev-browser 技能导航到页面,与 UI 交互,并确认更改有效。

### 停止条件

当所有任务都是 `passes: true` 时,Ralph 输出 `<promise>COMPLETE</promise>`,循环退出。

## 调试

检查当前状态:

```bash
# 查看哪些任务已完成
cat prd.json | jq '.userStories[] | {id, title, passes}'

# 查看之前迭代的学习内容
cat progress.txt

# 检查 git 历史
git log --oneline -10
```

## 自定义提示词

将 `prompt.md`(用于 Amp)或 `CLAUDE.md`(用于 Claude Code)复制到项目后,可以为你的项目自定义:
- 添加项目特定的质量检查命令
- 包含代码库约定
- 添加你的技术栈的常见注意事项

## 归档

当你开始新功能(不同的 `branchName`)时,Ralph 会自动归档之前的运行。归档保存到 `archive/YYYY-MM-DD-feature-name/`。

## 参考资料

- [Geoffrey Huntley 的 Ralph 文章](https://ghuntley.com/ralph/)
- [Amp 文档](https://ampcode.com/manual)
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code)
