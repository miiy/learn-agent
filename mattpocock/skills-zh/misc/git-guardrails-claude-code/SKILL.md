---
name: git-guardrails-claude-code
description: 设置 Claude Code 钩子，在危险的 git 命令（push、reset --hard、clean、branch -D 等）执行之前把它们拦下。当用户想防止破坏性的 git 操作、添加 git 安全钩子，或在 Claude Code 中拦截 git push/reset 时使用。
---

# 设置 Git 护栏

设置一个 PreToolUse 钩子，在 Claude 执行危险的 git 命令之前拦截并阻止它们。

## 哪些会被拦截

- `git push`（包括 `--force` 在内的所有变体）
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

被拦截时，Claude 会看到一条消息，告诉它没有权限使用这些命令。

## 步骤

### 1. 询问范围

问用户：是只为**当前项目**安装（`.claude/settings.json`），还是为**所有项目**安装（`~/.claude/settings.json`）？

### 2. 复制钩子脚本

随技能捆绑的脚本位于：[scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

根据范围把它复制到目标位置：

- **项目级**：`.claude/hooks/block-dangerous-git.sh`
- **全局**：`~/.claude/hooks/block-dangerous-git.sh`

用 `chmod +x` 把它设为可执行。

### 3. 把钩子加到设置里

添加到相应的设置文件：

**项目级**（`.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**全局**（`~/.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

如果设置文件已经存在，把钩子合并进已有的 `hooks.PreToolUse` 数组。不要覆盖其他设置。

### 4. 询问是否需要定制

问用户是否想在拦截清单中增加或移除任何模式。相应地编辑复制后的脚本。

### 5. 验证

运行一个快速测试：

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

它应当以退出码 2 退出，并向 stderr 打印一条 BLOCKED 消息。
