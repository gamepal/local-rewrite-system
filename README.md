# Local Novel Rewrite System

这是一个本地独立运行的小说改写系统，完全复刻了 Manus 的 **novel-rewrite-studio（金牌网文工作室）** 技能工作流。
系统通过五阶段多 Agent 协作（主编、策划、主笔、校对），能将您提供的任意短篇/中篇小说扩展或改写成一部完整的长篇网文。

## ✨ 核心特性

- **多角色流水线**：分析 -> 大纲 -> 逐章撰写 -> 全稿校对 -> 打包交付。
- **超长文本处理**：采用“滑动窗口”机制，每次撰写新章节时携带最近几章内容与核心大纲，防止模型“失忆”。
- **可靠的断点续传**：基于 `state.json` 的状态机设计。即使中途断网、API报错或人为中断，重新运行即可从中断的章节无缝继续。
- **多模型兼容**：支持所有兼容 OpenAI 规范的 API（如 DeepSeek, Kimi, 通义千问, GPT-4o 等）。
- **抗乱码容错**：自动探测原著编码，支持多字节中文的安全读取与解析。
- **智能输出清洗**：自动剥离大模型在校对阶段可能产生的“编辑评语”或“客套话”，保证最终交付的 Markdown 文件干净纯粹。

## 🚀 快速开始

### 1. 环境准备
确保已安装 Python 3.10+。
```bash
pip install -r requirements.txt
```

### 2. 配置 API Key
将 `config.example.yaml` 复制为 `config.yaml`，并填入您的模型信息：
```yaml
input: "您的原著小说.txt"
book_title: "重生之我的测试小说"
total_chapters: 60

api_key: "sk-xxxxxx"
base_url: "https://api.deepseek.com/v1"
model: "deepseek-chat"
```

### 3. 运行系统
```bash
python src/main.py --config config.yaml
```
*或者直接通过命令行传参：*
```bash
python src/main.py --input my_novel.txt --title "新书名" --chapters 60 --model gpt-4o
```

### 4. 查看进度与结果
- 运行过程中，所有中间产物（大纲、单章草稿、断点状态）保存在 `workspace/` 目录下。
- 全部 5 个阶段完成后，最终的成书与完整创作日志将输出在 `output/` 目录下。

## 📁 目录结构

```
.
├── src/
│   ├── main.py        # 命令行入口
│   ├── engine.py      # 五阶段流水线引擎与断点续传
│   ├── agents.py      # 四大角色（分析、策划、主笔、校对）Prompt 与逻辑
│   └── llm_client.py  # LLM 通信层（含自动重试）
├── docs/
│   └── architecture.md # 架构设计文档
├── skill/
│   └── SKILL.md       # Manus 原始技能定义（供参考与对齐）
├── config.example.yaml# 配置文件示例
└── requirements.txt   # 依赖清单
```

## 💡 最佳实践建议

1. **模型选择**：长篇改写极度消耗 Token，建议使用价格较低且上下文窗口较大的模型（如 DeepSeek-V3 或 Kimi）。
2. **断点续传**：如果对某一章的生成结果不满意，可以直接在 `workspace/novel.md` 中删除该章内容，并将 `workspace/state.json` 中的 `chapters_done` 减 1，重新运行程序即可重写该章。
3. **原著准备**：原著文件最好是纯文本（.txt 或 .md），系统会自动处理常见中文编码。
