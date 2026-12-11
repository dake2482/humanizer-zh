# Humanizer-zh: AI 写作去痕工具（中文版）

> 在不改变事实、语义和文体的前提下，识别并处理中文文本中聚簇出现的 AI 写作痕迹。

本项目基于 [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) 和 [blader/humanizer](https://github.com/blader/humanizer)，并结合中文写作场景与真实改写反馈持续迭代。

## 核心机制

Humanizer-zh 不用单个词或单个句式给文本下结论。它结合频率、上下文、结构重复和信息增量做聚簇判定，再按文本语域选择必要规则。

- **先判断，再改写**：候选方向和成句质量分开判断。
- **语域与文体门**：区分技术文档、新闻、公文、百科、观点文、博客和社交内容。
- **语义保真**：保留主体、对象、命题、情态、因果、范围、条件和时间关系。
- **作者样本校准**：有样本时匹配句长、用词、标点和过渡，但样本不能覆盖事实与语义边界。
- **假阳性保护**：不误伤正常无主语句、四字表达、文学排比、港台引号、技术空格和规范术语。
- **初稿、审计、终稿**：检查残留聚簇、事实与立场增量，以及是否为了去痕改过头，最后朗读终稿。

项目包含完整的中文模式目录，覆盖空泛升华、宣传口吻、模糊归因、互联网黑话、模板化对比、讲义腔、翻译腔、官样名词、均质节奏、小标题包装、假互动和标点混乱等问题。规则强调上下文和误伤边界，不执行“一出现就替换”的硬阈值。

## 安装

### 推荐：统一仓库 + 三端软链接

将仓库克隆到统一目录后，软链接至各 AI 工具的 skills 目录，保持单一真值源：

```bash
git clone https://github.com/dake2482/humanizer-zh.git ~/.gemini/config/repos/humanizer-zh

ln -sfn ~/.gemini/config/repos/humanizer-zh ~/.gemini/config/skills/humanizer-zh
ln -sfn ~/.gemini/config/repos/humanizer-zh ~/.claude/skills/humanizer-zh
ln -sfn ~/.gemini/config/repos/humanizer-zh ~/.zcode/skills/humanizer-zh
```

### 单独安装（Claude Code / Hermes Agent）

```bash
# Claude Code
git clone https://github.com/dake2482/humanizer-zh.git ~/.claude/skills/humanizer-zh

# Hermes Agent
cp -r humanizer-zh ~/.hermes/skills/
```

### 其他 AI Agent

将 `humanizer-zh` 文件夹放入对应工具的 skills 目录，确保 `SKILL.md` 及 `references/` 可被加载。

## 管线协同与版本说明

- **当前版本特性（v4.0+）**：整合通用与中文特有模式（覆盖第 30–39 条程式化引子、章节转场仪式、双主角巧合开场、借喻包装、洞察路标等），并将「中文破折号 `——` 一律去除」升级为硬规则。
- **与 `seo-writer` 联动**：作为 `seo-writer` 两阶段中文去 AI 味的第一阶段，完成后再交由 `lieflat-less-ai-tone` 做脚本复检与白名单精修（保留 TLDR、表格、代码块等 SEO 结构件不动）。
- **与多语言技能分工**：本技能专攻简体中文正文；其余 17 种非简中语言请使用 [dake2482/humanizer-multilingual](https://github.com/dake2482/humanizer-multilingual)。

## 使用

把需要审阅或改写的文本发给 Agent，并要求调用 `humanizer-zh`。例如：

```text
请用 humanizer-zh 审阅这篇文章，保留原意和语气，处理聚簇出现的 AI 写作痕迹。
```

也可以要求评价候选句、按作者样本校准，或将结果写入新文件。文件模式下，技能遵守用户指定路径；用户要求新文件时不会覆盖原文，未明确允许覆盖时也不会擅自修改源文件。

## 快速检查

- [ ] 文本语域和作者原有立场是否保持？
- [ ] 主体、对象、命题、情态、因果、范围、条件和时间是否未变？
- [ ] 是否只处理了聚簇、重复或没有新增信息的表达？
- [ ] 是否把句尾空泛升华、宣传口吻、模糊归因和黑话落到了具体内容？
- [ ] 模板化对比（含"不是A，是B"省略变体）、三段式、排比、自问自答和小标题包装是否过量？
- [ ] 程式化引子（"先把……说清楚""狠狠的试金石""值得认真拆""有一个我非常认同的规律"）是否已删掉？
- [ ] 章节转场仪式（"说完A说B""回到开头的问题""用一句话概括"）是否已删掉？
- [ ] 双主角巧合开场（"两个词同时火起来""撞在一起冒出问题"）是否已改为直接提问？
- [ ] 装饰性细节（凌晨三点、第三根烟、冷咖啡）是否无来源也无作用？
- [ ] 借喻包装（底座、钥匙、飞轮、护城河）是否已还原成本义？
- [ ] 洞察路标（"更微妙的是""还有一层""值得注意的是"）是否已删掉？
- [ ] 硬停词与翻案句（"说白了""不丢""看似……实则……"）是否已拆回事实陈述？
- [ ] 结尾大尺度升华（时代、文明、未来、全人类）是否已回到具体事实？
- [ ] 同一观点是否换说法重复解释了多遍？
- [ ] 破折号（——）是否已全部去除（硬规则，单次出现也处理）？
- [ ] 是否保护了正常无主语句、四字表达、文学修辞、港台引号、技术空格和规范术语？
- [ ] 是否新增事实、立场、经历、情绪、人物动作或绝对化判断？
- [ ] 是否为了去痕改得过头，或把文章改成统一的网络口吻？
- [ ] 终稿朗读时是否自然，指代和过渡是否清楚？

## 文件说明

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 核心流程、硬约束、规则选择和引用导航 |
| `references/patterns.md` | 完整中文模式目录（含通用模式 + 中文特有模式）、检测说明、误伤边界和必要示例 |
| `references/examples.md` | 通用改写示例、FDE 候选句判断表、语域校准、中文特有模式改写示例 |
| `README.md` | 安装、使用和架构说明 |
| `LICENSE` | MIT 许可证 |

## 贡献

欢迎提交 Issue 或 Pull Request，补充有上下文、有误伤说明的中文模式和改写案例。请避免特定模型指纹、单点命中阈值和机械替换规则。

## 致谢

- [blader/humanizer](https://github.com/blader/humanizer) - 原始英文版项目
- [jiji262/humanizer-chinese](https://github.com/jiji262/humanizer-chinese) - 简体中文适配参考
- [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) - 去除模式化表达的实践参考
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) - 模式观察来源
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) - 维基百科 AI 清理项目

## 许可

MIT License
