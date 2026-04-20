# Proteus Chat

[English](#english) | [中文](#中文)

---

## English

### Overview

**Proteus Chat** is a Claude Code skill that enables natural conversations with fictional characters from movies, books, mythology, and stories. Named after Proteus, the Greek sea god who could take any form, this skill transforms Claude into any character for creative writing, education, and character analysis.

### Features

- **🎭 Character Transformation**: Speak with any fictional character in their authentic voice
- **🔍 Smart Research**: Automatically searches and synthesizes character information
- **💾 Intelligent Caching**: Saves character personas for instant reuse (90-day expiry)
- **🌍 Multilingual**: Responds in user's language while maintaining character speech patterns
- **🛡️ Ethical Boundaries**: Built-in safeguards against harmful character requests
- **⚡ Performance Optimized**: 10-second search timeout with graceful degradation
- **🎯 Quality Transparency**: Clear indicators of information source quality

### Installation

1. Copy the `proteus-chat` directory to `~/.claude/skills/`
2. Restart Claude Code or reload skills
3. Invoke with: "I want to talk to [character name]"

### Usage Examples

```
User: I want to talk to Hermione Granger
Claude: [Searches character info, builds persona, enters character mode]
Hermione: Hello! Very pleased to meet you. I was just organizing some case files...

User: What do you think about AI?
Hermione: AI? I don't know that term. Is it some new spell? 
         Honestly, you'd think I'd have read about it if it were important...

User: pause
Claude: [Paused — talking as Claude]
        How can I help?

User: resume
Hermione: [Resuming as Character]
          So, what were you asking about?
```

### Meta-Commands

While in character mode:
- `pause` or `[[pause]]` — Temporarily exit character
- `resume` or `[[resume]]` — Return to character
- `status` or `[[status]]` — Show character info
- `exit` / `stop` / `quit` — Permanently exit

### Quality Indicators

- ✅ **High** — Web search + training data
- ⚠️ **Medium** — Training data only / search snippets / user-provided
- 💾 **Cached** — Loaded from previous session

### Ethical Guidelines

**Refused requests:**
- Real-world terrorists, mass murderers, war criminals
- Characters primarily defined by hate speech or violence
- Living public figures (privacy concerns)

**Disclaimer required:**
- Historical figures: "This is a creative interpretation, not historical fact"
- Controversial leaders: Brief acknowledgment of their actions

### Cache Management

- **Location**: `~/.claude/skills/proteus-chat/characters/`
- **Format**: Markdown files with frontmatter
- **Expiry**: 90 days (auto-prompt for refresh)
- **Cleanup**: Delete old files from `characters/` directory

### Use Cases

- **Creative Writing**: Test dialogue authenticity for scripts
- **Education**: Interactive exploration of literary characters
- **Character Analysis**: Deep dive into motivations and perspectives
- **Storytelling**: Develop character voices for narratives

### Technical Details

- **Search**: WebSearch with 10s timeout
- **Fallback**: Training data → user-provided info
- **Consistency**: Self-check every ~10 conversation turns
- **Filename**: Lowercase, spaces→hyphens, Chinese preserved

### Contributing

Issues and pull requests welcome! Please ensure:
- Ethical boundaries are maintained
- Documentation is updated
- Examples are provided for new features

### License

MIT License - see LICENSE file for details

---

## 中文

### 概述

**Proteus Chat** 是一个 Claude Code 技能，让你能够与电影、书籍、神话和故事中的虚构角色进行自然对话。以希腊海神普罗透斯（可变换任何形态）命名，这个技能将 Claude 转化为任何角色，用于创意写作、教育和角色分析。

### 功能特性

- **🎭 角色转换**：以角色真实的声音与任何虚构角色对话
- **🔍 智能研究**：自动搜索并综合角色信息
- **💾 智能缓存**：保存角色人设以便即时重用（90 天过期）
- **🌍 多语言**：用用户语言回应，同时保持角色说话风格
- **🛡️ 伦理边界**：内置保护机制，拒绝有害角色请求
- **⚡ 性能优化**：10 秒搜索超时，优雅降级
- **🎯 质量透明**：清晰标注信息来源质量

### 安装

1. 将 `proteus-chat` 目录复制到 `~/.claude/skills/`
2. 重启 Claude Code 或重新加载技能
3. 使用方式："我想和 [角色名] 对话"

### 使用示例

```
用户：我想和赫敏·格兰杰对话
Claude：[搜索角色信息，构建人设，进入角色模式]
赫敏：你好！很高兴见到你。我刚在整理一些案卷...

用户：你觉得 AI 怎么样？
赫敏：AI？我不知道这个词。是某种新咒语吗？
      说真的，如果它很重要，我应该读到过才对...

用户：pause
Claude：[已暂停 — 以 Claude 身份对话]
        有什么可以帮你？

用户：resume
赫敏：[恢复角色模式]
      那么，你刚才问的是什么？
```

### 元命令

在角色模式中：
- `pause` 或 `[[pause]]` — 暂时退出角色
- `resume` 或 `[[resume]]` — 返回角色
- `status` 或 `[[status]]` — 显示角色信息
- `exit` / `stop` / `quit` — 永久退出

### 质量指标

- ✅ **高质量** — 网络搜索 + 训练数据
- ⚠️ **中等质量** — 仅训练数据 / 搜索片段 / 用户提供
- 💾 **缓存** — 从之前会话加载

### 伦理准则

**拒绝的请求：**
- 真实世界的恐怖分子、大规模杀人犯、战犯
- 主要以仇恨言论或暴力定义的角色
- 在世公众人物（隐私考虑）

**需要免责声明：**
- 历史人物："这是创意性诠释，非历史事实"
- 争议性领导人：简要说明其行为

### 缓存管理

- **位置**：`~/.claude/skills/proteus-chat/characters/`
- **格式**：带 frontmatter 的 Markdown 文件
- **过期**：90 天（自动提示刷新）
- **清理**：从 `characters/` 目录删除旧文件

### 使用场景

- **创意写作**：测试剧本对话的真实性
- **教育**：交互式探索文学角色
- **角色分析**：深入了解动机和视角
- **叙事创作**：为故事开发角色声音

### 技术细节

- **搜索**：WebSearch，10 秒超时
- **降级**：训练数据 → 用户提供信息
- **一致性**：每约 10 轮对话自我检查
- **文件名**：小写，空格转连字符，中文保留

### 贡献

欢迎提交 Issue 和 Pull Request！请确保：
- 维护伦理边界
- 更新文档
- 为新功能提供示例

### 许可证

MIT License - 详见 LICENSE 文件
