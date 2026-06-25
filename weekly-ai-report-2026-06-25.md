# 每周 AI & Vibe Coding GitHub 热门项目周报

**期数：2026年6月25日（本周）**

---

## 1. OpenMontage

| 项目 | 详情 |
|------|------|
| **GitHub** | [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) |
| **Star 数** | ~68,700+ |
| **本周增长** | 今日单日 +3,719 ⭐，爆发式增长中 |
| **分类** | AI Agent / 视频制作 |

**一句话**：全球首个开源 AI Agent 视频制作系统，把你的 AI 编码助手变成完整的视频制作工作室。

**能做什么**：内置 12 条制作流水线、52 个工具、500+ Agent 技能。用自然语言描述视频需求，AI Agent 自动完成从剪辑到特效的全流程。

**快速上手**：
```bash
git clone https://github.com/calesthio/OpenMontage.git
cd OpenMontage && pip install -r requirements.txt
```

---

## 2. Ponytail

| 项目 | 详情 |
|------|------|
| **GitHub** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| **Star 数** | ~61,200+ |
| **本周增长** | 今日 +6,100+ ⭐，持续高速增长 |
| **分类** | AI 编码 / Vibe Coding |

**一句话**：让 AI Agent 像最懒的资深开发者一样思考——最好的代码是你永远不需要写的代码。

**能做什么**：一套 Skill/规则集，强制 AI 编码前先思考"这行代码真的需要吗"，从源头减少冗余代码和技术债。适用于 Cursor、Claude Code、Codex 等所有主流 AI 编码工具。

**快速上手**：
```bash
# 将规则文件复制到项目根目录即可生效
# 支持 Claude Code / Cursor / Codex 等
cp ponytail-rules.md .cursorrules   # 或 CLAUDE.md
```

---

## 3. Design.md

| 项目 | 详情 |
|------|------|
| **GitHub** | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) |
| **Star 数** | ~27,100+ |
| **本周增长** | 今日 +2,700+ ⭐ |
| **分类** | Vibe Coding / 设计系统 |

**一句话**：给 AI 编码 Agent 一份结构化的设计系统描述文件，让它真正理解你的视觉语言。Google Labs 出品。

**能做什么**：Vibe Coding 最大痛点之一是 AI 不懂你的设计规范。DESIGN.md 定义了一套标准格式，让 AI Agent 持久地理解你的配色、字体、间距、组件规范，生成的 UI 不再"千页一面"。

**快速上手**：
```bash
# 在项目根目录创建 DESIGN.md，按规范描述你的设计系统
# AI Agent 会自动读取并遵循
```

---

## 4. Taste-Skill

| 项目 | 详情 |
|------|------|
| **GitHub** | [Leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill) |
| **Star 数** | ~20,500+ |
| **本周增长** | 3个月爆发增长，Vibe Coding 设计领域标杆 |
| **分类** | Vibe Coding / 设计 Skills |

**一句话**：给 AI 编码 Agent 注入"设计品味"，终结 AI 生成界面的千篇一律。

**能做什么**：一套可移植的 Agent Skills，包含 10+ 种设计方向（极简、粗野主义、高端视觉等），通过可调参数（设计方差/动效强度/视觉密度）精确控制 AI 输出的 UI 风格。支持 Claude Code、Cursor、Codex。

**快速上手**：
```bash
# 一键安装到 Claude Code
npx skills add https://github.com/Leonxlnx/taste-skill

# 或安装特定风格
npx skills add https://github.com/Leonxlnx/taste-skill --skill "minimalist-ui"
npx skills add https://github.com/Leonxlnx/taste-skill --skill "industrial-brutalist-ui"
```

---

## 5. XHS-Visual-Director-Skill（小红书视觉导演）

| 项目 | 详情 |
|------|------|
| **GitHub** | [ziguishian/xhs-visual-director-skill](https://github.com/ziguishian/xhs-visual-director-skill) |
| **Star 数** | ~7,990+ |
| **本周增长** | 今日 +799 ⭐，本周新项目 |
| **分类** | AI Agent / 内容创作 |

**一句话**：AI 小红书图文"视觉导演"——不只是写文案，而是规划完整的图文结构、视觉方案和发布策略。

**能做什么**：先判断内容任务类型，再选择视觉风格，最后输出完整图文结构、逐页视觉方案、图像生成提示词、发布文案和自检清单。从"帮你写"升级到"帮你导演"。

**快速上手**：
```bash
# 安装为 Agent Skill
npx skills add https://github.com/ziguishian/xhs-visual-director-skill
```

---

## 个性化推荐

> 用户背景：技术爱好者，使用 macOS，有 ECS 服务器，对旅游/亲子活动感兴趣，常做攻略 PPT 和内容分享（小红书等），对 AI 和 Vibe Coding 都感兴趣。

### 最推荐：XHS-Visual-Director-Skill

**为什么**：你做了不少旅游攻略（苏州亲子游、淮安金湖两日游、端午知识问答 PPT），这些内容如果发到小红书/社交媒体，这个工具能直接帮你从"写文案"升级到"规划完整图文方案"。AI 自动生成配图提示词 + 逐页视觉方案 + 发布文案，旅游分享效率翻倍。

### 次推荐：OpenMontage

**为什么**：旅游攻略的终极形态是视频。你已经有 AI 辅助内容创作的习惯，OpenMontage 可以把攻略素材（照片、文字）变成短视频，分享给家人或发到社交平台。

### 日常推荐：Ponytail + Design.md

**为什么**：你有自己的开发项目和 ECS 服务器，这两个工具能让你的 Vibe Coding 更精准——Ponytail 减少废代码，Design.md 让 UI 输出更统一。日常开发中直接受益。

---

*数据来源：GitHub Trending、Trendshift、OSSInsight、123zhidao AI 每日播报*
*生成时间：2026-06-25*
