# lzy-marketplace
一个面向 Agent 的插件市场项目，提供多种专业技能扩展能力。

## 项目结构
```
lzy-marketplace/
├── plugins/
│   ├── lzy_doc_editor/          # 文档编辑插件
│   ├── lzy_code_analyzer/       # 代码分析插件
│   └── lzy_agent_reducer/       # Agent 自我迭代插件
└── .claude-plugin/
    └── marketplace.json         # Agent 插件市场配置文件
```

## 插件列表

### 1. lzy_doc_editor

一套用于 Agent 操作各种外部文档的技能集合。

**支持的文件格式：**
- `.docx` - Word 文档（创建、读取、编辑、跟踪修订、评论）
- `.xlsx` - Excel 表格
- `.pptx` - PowerPoint 演示文稿
- `.pdf` - PDF 文档

**主要功能：**
- 文档内容提取与分析
- 新建文档生成
- 现有文档编辑（包括跟踪修订和评论）
- 格式化处理（标题、列表、表格、图片等）

### 2. lzy_code_analyzer

用于前端代码架构分析的技能集合。

**包含技能：**
- `architecture-analysis` - 架构分析
- `ts-morph-analyzer` - TypeScript AST 分析
- `typescript-expert` - TypeScript 专业知识支持
- more

### 3. lzy_agent_reducer

一套 Agent 自我迭代的技能集合，支持 Agent 能力的持续优化和改进。

## 开发说明

### 插件配置

每个插件需要在 `.claude-plugin/plugin.json` 中定义：
- `name` - 插件名称
- `description` - 插件描述
- `version` - 版本号
- `author` - 作者信息

### 技能开发

技能文件存放在 `plugins/{plugin_name}/skills/` 目录下，每个技能应包含：
- `SKILL.md` - 技能说明文档（包含使用指南和 API 参考）
- `LICENSE.txt` - 许可协议
- 具体的实现代码和脚本

## 许可证

除非另有说明，本项目中的插件和资源遵循各自的许可协议。请参阅各插件目录下的 `LICENSE.txt` 文件获取详细信息。

## 作者

- **lzy19926**
