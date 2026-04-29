# AI Agent 配置模板与最佳实践 - 综合报告

> 搜索日期: 2026-04-29
> 关键词: agent template, AI agent configuration, prompt engineering template, agent scaffolding, agent workflow template

---

## 一、专门的Agent配置模板仓库（高Star/高价值）

### 1. **Anthropic Skills** (官方)
- **仓库**: `anthropics/skills`
- **链接**: https://github.com/anthropics/skills
- **特点**: Anthropic官方维护的Agent Skills系统，包含完整的SKILL.md模板和17个示例技能
- **模板结构**:
  ```markdown
  ---
  name: skill-name
  description: 清晰的技能描述和使用场景
  ---
  # 技能指令内容
  ```
- **包含技能**: mcp-builder, webapp-testing, skill-creator, docx/pdf/pptx/xlsx文档处理, frontend-design等
- **价值**: 官方标准，三层加载机制（Metadata → SKILL.md → Bundled Resources）

### 2. **Agentic Coding Rules & Templates** (sammcj)
- **仓库**: `sammcj/agentic-coding`
- **链接**: https://github.com/sammcj/agentic-coding
- **特点**: 最全面的Agent编码规则、技能和模板集合
- **内容**:
  - `Rules/CLAUDE.md` - 详细的Claude Code规则（16KB）
  - `Rules/AGENTS.md` - 通用Agent规则
  - `Skills/` - 40+可重用技能（code-review, systematic-debugging, creating-development-plans等）
  - `Claude/commands/` - 提示模板
  - `Claude/hooks/` - 生命周期钩子
- **风格**: 详细型、结构化型

### 3. **Vibe Coding AI Rules** (obviousworks)
- **仓库**: `obviousworks/vibe-coding-ai-rules`
- **链接**: https://github.com/obviousworks/vibe-coding-ai-rules
- **特点**: 通用AGENTS.md标准模板，支持多种IDE
- **核心文件**:
  - `AGENTS.md` - 通用AI Agent配置标准（~10KB完整模板）
  - `global_rules.md` - 全局规则
  - `ide-specific/` - IDE特定配置（Cursor, Windsurf等）
  - `templates/` - 多种项目模板
- **风格**: 结构化型、通用型

### 4. **Agentic Prompts** (jwadow)
- **仓库**: `jwadow/agentic-prompts`
- **链接**: https://github.com/jwadow/agentic-prompts
- **特点**: 精选的提示、模式和配置集合
- **内容**:
  - `custom_modes.yaml` - 自定义模式配置（595KB）
  - `prompts/` - 提示模板
  - `roles_builder/` - 角色构建器
  - `commands/` - 命令模板
- **风格**: 详细型、模式化

### 5. **Claude Code Prompts** (repowise-dev)
- **仓库**: `repowise-dev/claude-code-prompts`
- **链接**: https://github.com/repowise-dev/claude-code-prompts
- **特点**: 独立编写的AI编码Agent提示模板
- **内容**:
  - `complete-prompts/` - 完整提示
  - `patterns/` - 模式库
  - `skills/` - 技能模板
- **风格**: 结构化型、生产级

### 6. **Awesome OpenClaw Agents** (mergisi)
- **仓库**: `mergisi/awesome-openclaw-agents`
- **链接**: https://github.com/mergisi/awesome-openclaw-agents
- **特点**: 162个生产级AI Agent模板，跨19个类别
- **配置格式**: SOUL.md
- **风格**: 多样化、生产级

### 7. **Awesome Claude Skills** (travisvn)
- **仓库**: `travisvn/awesome-claude-skills`
- **链接**: https://github.com/travisvn/awesome-claude-skills
- **特点**: 精选的Claude Skills、资源和工具
- **风格**: 收集型、社区驱动

---

## 二、知名AI项目中的配置

### 1. **Google Cloud Agent Starter Pack**
- **仓库**: `GoogleCloudPlatform/agent-starter-pack`
- **链接**: https://github.com/GoogleCloudPlatform/agent-starter-pack
- **特点**: Google官方出品，生产就绪模板，内置CI/CD、评估和可观测性
- **风格**: 企业级、完整型

### 2. **Vercel Open Agents**
- **仓库**: `vercel-labs/open-agents`
- **链接**: https://github.com/vercel-labs/open-agents
- **特点**: 开源云Agent模板

### 3. **Vercel Coding Agent Template**
- **仓库**: `vercel-labs/coding-agent-template`
- **链接**: https://github.com/vercel-labs/coding-agent-template
- **特点**: 多Agent AI编码平台

### 4. **AWS Fullstack Solution Template for AgentCore**
- **仓库**: `awslabs/fullstack-solution-template-for-agentcore`
- **链接**: https://github.com/awslabs/fullstack-solution-template-for-agentcore
- **特点**: Amazon Bedrock AgentCore全栈方案

### 5. **Microsoft Teams Agent Accelerator Templates**
- **仓库**: `microsoft/teams-agent-accelerator-templates`
- **链接**: https://github.com/microsoft/teams-agent-accelerator-templates
- **特点**: Microsoft Teams与AI Agent集成模板

### 6. **LangGraph/ LangChain 示例**
- **仓库**: `pareshraut/Langgraph-agents`
- **链接**: https://github.com/pareshraut/Langgraph-agents
- **特点**: 多Agent聊天机器人示例，Supervisor和Swarm协调模式
- **配置**: `.env` + `langgraph.json`

---

## 三、不同风格的配置实例

### 1. 简洁型配置

**Anthropic SKILL.md 最小模板**:
```markdown
---
name: template-skill
description: Replace with description of the skill and when Claude should use it.
---

# Insert instructions below
```

**简洁型特点**:
- YAML frontmatter + Markdown内容
- 仅包含name和description两个必填字段
- 适合快速创建和轻量级使用

### 2. 详细型配置

**sammcj/agentic-coding 的 CLAUDE.md 结构**:
```markdown
# Sam's Agentic Coding Rules

## Coding Agent Rules, Skills and Templates
- Agent Rules - 指令文件
- Agent Skills - 可重用技能
- Agent Commands - 提示模板
- Hooks - 生命周期事件
- Custom Agents - 自定义Agent

## Patterns / Workflows
- Setup -> Plan -> Act -> Review & Iterate

## Tips For Agentic Coding
### Claude Code
### Writing Rules
### Getting High Quality Outcomes
### Context Window & Token Usage
### Agent Rules
```

**详细型特点**:
- 包含完整的工作流程说明
- 详细的规则编写指南
- 上下文窗口管理建议
- 工具选择和MCP服务器建议

### 3. 结构化型配置

**AGENTS.md 通用标准模板** (obviousworks):
```markdown
# AGENTS.md - Universal AI Agent Configuration

# [Project Name]

## Project Overview
## Tech Stack
### Core Technologies
### Key Dependencies
### Development Tools

## Setup Commands
## Build and Development Commands
### File-Scoped Commands (Preferred)
### Project-Wide Commands (Use Sparingly)

## Code Style and Conventions
### Language-Specific Rules
### Naming Conventions
### Formatting Rules
### Do's ✅
### Don'ts ❌
### Good and Bad Examples

## Project Structure
## Testing Instructions
## Security Considerations
## Git Workflow and PR Process
## Safety and Permissions
## Performance Considerations
## Troubleshooting and Common Issues
## When Stuck or Uncertain
## Additional Resources
## Context Management Notes
```

**结构化型特点**:
- 标准化的章节结构
- 覆盖项目全生命周期
- 明确的Do's和Don'ts
- 安全和权限管理
- 性能考虑和故障排除

---

## 四、配置风格对比

| 风格 | 代表仓库 | 适用场景 | 优点 | 缺点 |
|------|---------|---------|------|------|
| **简洁型** | anthropics/skills | 快速原型、轻量级任务 | 快速创建、易于维护 | 功能有限、不够全面 |
| **详细型** | sammcj/agentic-coding | 专业开发、复杂项目 | 全面指导、最佳实践丰富 | 学习曲线陡、维护成本高 |
| **结构化型** | obviousworks/vibe-coding-ai-rules | 团队协作、企业项目 | 标准化、易于协作 | 可能过于僵化 |
| **模式化型** | jwadow/agentic-prompts | 特定领域任务 | 领域专精、可重用 | 通用性较差 |

---

## 五、关键发现与最佳实践

### 1. Agent配置的核心要素
- **身份定义**: name, description, role
- **行为规则**: 编码规范、安全限制、权限管理
- **工作流程**: Setup → Plan → Act → Review
- **上下文管理**: 文件范围命令优先、避免全项目命令
- **工具集成**: MCP服务器、Skills系统

### 2. 提示工程最佳实践
- 使用XML标签提高LLM遵循度
- 清晰、简洁、具体，避免歧义
- 使用强调（**bold**, *italic*）突出重要部分
- 解释"为什么"而不仅仅是"做什么"
- 避免过度使用MUST/ALWAYS等强制词汇

### 3. 上下文窗口管理
- 保持使用率在75%以下
- 使用文件范围命令而非项目范围
- 启用prompt caching（可减少75-90%成本）
- 避免多模态操作（图片/截图）过度使用
- 保持文件不超过700行

### 4. 安全与权限
- 区分"无需批准"和"需要批准"的操作
- 永不提交secrets、API keys
- 使用环境变量管理敏感数据
- 配置.gitignore和.gitleaks

---

## 六、推荐的入门路径

1. **初学者**: 从 `anthropics/skills` 的模板开始，了解SKILL.md标准
2. **进阶**: 参考 `obviousworks/vibe-coding-ai-rules` 的AGENTS.md标准
3. **专业**: 深入研究 `sammcj/agentic-coding` 的完整规则和技能系统
4. **企业**: 参考 `GoogleCloudPlatform/agent-starter-pack` 的生产级模板

---

## 七、相关资源链接

- [Agent Skills标准](http://agentskills.io)
- [Claude Code文档](https://claude.com/product/claude-code)
- [MCP协议](https://modelcontextprotocol.io)
- [OpenCode](https://opencode.ai)
- [Cline](https://cline.bot)

---

*报告结束*
