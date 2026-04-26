# DeepTutor Skills Repository

本项目包含与 DeepTutor 相关的技能库配置、提示词工程参考以及交互式学习生成的示例。

## 目录与核心模块介绍

### 1. `guided-learning-generator` (核心 Skill)
**简介：**
这是本项目的核心 Trae Skill。它复刻了 DeepTutor 的引导式学习（Guided Learning）生成流程。
当需要生成 Guided Learning 或互动学习材料时，调用此技能将触发双 Agent 协作工作流：
- **DesignAgent 阶段：** 规划大纲，拆解知识点、提炼核心总结并预判用户的学习难点。
- **InteractiveAgent 阶段：** 串行生成具体的交互式学习单页，输出完整的引导式学习材料。

### 2. `transformer_index.html` (生成示例)
**简介：**
这是使用 `guided-learning-generator` 技能自动生成的互动式学习材料的真实案例。
- 以 **Transformer 架构**为主题，展示了从大纲设计到分步骤（Step 1 ~ Step 4）网页呈现的完整流程。
- 可以直接在浏览器中打开该文件，体验实际生成的交互式学习效果。

### 3. `PROMPT_SUMMARY.md` (提示词参考)
**简介：**
本文档汇总了 DeepTutor 线上系统中各核心模块的提示词（System Prompts），供开发和 Prompt 调优参考。
**涉及的模块包括：**
- **💬 通用聊天与可选模式 (Chat & Capabilities)：** 包含基础聊天设定以及深度解题、智能出题、深度研究等高阶超能力模式的提示词。
- **🤖 专属导师 (TutorBot Souls)：** 设定了具有特定性格和人设（如默认学习伴侣）的专属学习导师系统指令。
- **✍️ 协作写作 (Co-Writer)：** 包含用于辅助用户进行文本编辑、润色和协作创作的 Agent 设定。
- **🎓 引导式学习 (Guided Learning)：** 涵盖了大纲规划、交互内容生成及知识总结等 Agent 协作流的核心提示词。
- **💡 提示词技巧总结 (Prompt Engineering Techniques)：** 归纳了系统中使用的角色塑造、结构化输出和防御性设计等高级 Prompt 编写经验。
通过参考此文档，可以深入学习复杂 Agent 系统的角色设定和 Prompt 规则编写技巧。
