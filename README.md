# lzy-marketplace
个人收集的常用skills。 


## 插件概览表

| 插件名称 | 描述 | Skills 数量 | 核心功能 | 主要依赖 |
|----------|------|-------------|---------|---------|
| lzy_doc_editor | 文档编辑插件 | 4 | Word/Excel/PPT/PDF 创建、编辑、转换 | LibreOffice, pandoc, Poppler, openpyxl, docx-js, pptxgenjs, pypdf |
| lzy_code_analyzer | 代码分析插件 | 5 | 前端架构分析、TypeScript 代码分析、编码规范 | ts-morph, Node.js |
| lzy_agent_reducer | Agent 自我迭代插件 | 2 | Skill 创建迭代、MCP 服务器开发 | Python, MCP SDK, FastMCP |

## 完整 Skills 表格

| 插件名称 | Skill 名称 | 类型 | 主要用途 | 触发场景 | 关键特性 |
|----------|-----------|------|---------|---------|---------|
| lzy_doc_editor | docx | 文档编辑 | Word 文档创建/编辑 | 处理.docx 文件、创建报告/备忘录、跟踪修订 | docx-js 创建、XML 编辑、LibreOffice 转换、追踪变更/评论 |
| lzy_doc_editor | xlsx | 电子表格 | Excel 表格创建/编辑 | 处理.xlsx/.csv 文件、财务报表、数据表格 | openpyxl/pandas、公式验证、LibreOffice 重计算、颜色编码标准 |
| lzy_doc_editor | pptx | 演示文稿 | PowerPoint 创建/编辑 | 处理.pptx 文件、创建演示文稿/幻灯片 | pptxgenjs、模板编辑、设计规范指南、QA 流程 |
| lzy_doc_editor | pdf | PDF 处理 | PDF 读取/创建/编辑 | 处理.pdf 文件、表单填写、OCR | pypdf/pdfplumber、表单填写、图像转换、表格提取 |
| lzy_code_analyzer | architecture-analysis | 代码分析 | 前端架构分析 | 理解项目结构、技术栈识别 | 框架检测、构建工具识别、架构模式、多种输出格式 |
| lzy_code_analyzer | ts-morph-analyzer | 代码分析 | TypeScript 代码分析 | 调试、理解代码库、调用链追踪 | ts-morph、签名提取、调用层次追踪、代码味道检测 |
| lzy_code_analyzer | typescript-expert | 专业知识 | TypeScript 专家支持 | TS 类型问题、迁移、性能优化 | 类型级编程、性能优化、错误修复、单/多仓库管理 |
| lzy_code_analyzer | cc-skill-coding-standards | 编码规范 | 通用编码标准 | TypeScript/React/Node.js 开发 | KISS/DRY/YAGNI 原则、命名规范、错误处理模式 |
| lzy_code_analyzer | react-patterns | 框架模式 | React 最佳实践 | React 组件开发、性能优化 | 钩子模式、状态管理选择、组合模式、TypeScript 模式 |
| lzy_agent_reducer | skill-creator | 技能开发 | 创建/迭代 skills | 创建新 skill、优化现有 skill | 测试用例运行、基准评估、描述优化、打包技能 |
| lzy_agent_reducer | mcp-builder | MCP 开发 | MCP 服务器创建 | 构建 MCP 服务器集成外部 API | Python/TypeScript 指南、工具设计、评估创建 |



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