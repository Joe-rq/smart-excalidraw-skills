# Excalidraw Prompt Engineer Skill

> 完整的 AI 驱动 Excalidraw 图表生成系统，支持 23+ 种图表类型、箭头优化算法和 JSON 修复工具

[![GitHub](https://img.shields.io/badge/GitHub-smart--excalidraw--next-blue)](https://github.com/liujuntao123/smart-excalidraw-next)
[![License](https://img.shields.io/badge/license-MIT-green)](../LICENSE)

## 简介

这是一个专为 Claude Code 设计的 Skill，提供了完整的 AI 驱动 Excalidraw 图表生成能力。基于 [Smart Excalidraw Next](https://github.com/liujuntao123/smart-excalidraw-next) 项目的核心技术，将其封装为可复用的 Claude Code Skill，让 AI 助手能够直接生成专业的 Excalidraw 图表。

## 主要功能

### 1. 多模态输入支持

- **文本输入**: 从自然语言描述生成图表
- **文件输入**: 处理 Markdown 或文本文件并生成相应图表
- **图像输入**: 基于视觉理解将图像转换为 Excalidraw 格式

### 2. 23+ 种图表类型

支持丰富的图表类型，涵盖各种业务场景：

| 类别 | 图表类型 |
|------|---------|
| **流程与过程** | 流程图、时序图、数据流图、状态图、泳道图 |
| **结构与层级** | 思维导图、组织架构图、树形图、网络拓扑图、架构图 |
| **数据与分析** | ER 图、UML 类图、甘特图、时间线、矩阵图 |
| **分析工具** | SWOT 分析、鱼骨图、概念图、金字塔图、漏斗图、韦恩图 |
| **创意展示** | 信息图 |

### 3. 智能箭头优化算法

独创的几何算法，基于象限空间推理计算最优箭头连接点：
- 自动确定元素间的相对位置
- 计算候选边对（左-右、上-下）
- 选择最大分离度的边对
- 精确计算边中心坐标

**优势**：
- 连接清晰专业
- O(n) 时间复杂度
- 处理所有特殊情况（对齐、重叠元素）

### 4. 强大的 JSON 修复系统

三层修复策略处理 LLM 输出格式问题：
1. **直接解析** - 最快，适用于有效 JSON
2. **自定义修复** - 快速，处理常见 LLM 问题
3. **强大库支持** - 全面，处理边缘情况

**处理的常见问题**：
- Markdown 代码块标记 (\`\`\`json\`\`\`)
- JSON 与文本混合
- 未闭合的字符串、括号、花括号
- 数组中缺少对象花括号
- 尾随逗号

## 文件结构

```
excalidraw-prompt-engineer/
├── README.md                           # 本文件
├── SKILL.md                            # Skill 定义和使用指南
├── TEST-REPORT.md                      # 测试报告
├── references/                         # 参考文档
│   ├── system-prompt.md               # 完整系统提示词
│   ├── chart-specs.md                 # 23 种图表类型视觉规范
│   ├── examples.md                    # 9 个高质量使用示例
│   ├── arrow-optimization.md          # 箭头优化算法详细文档
│   ├── json-repair-guide.md           # JSON 修复系统文档
│   └── implementation-guide.md        # 端到端实现指南
└── scripts/                           # 生产就绪脚本
    ├── optimizeArrows.js              # 箭头优化算法实现
    └── json-repair.js                 # JSON 修复工具实现
```

## 快速开始

### 作为 Claude Code Skill 使用

1. 将此目录放置在你的 Claude Code skills 目录中
2. 在 Claude Code 中调用此 skill：

```
/skill excalidraw-prompt-engineer
```

3. 描述你的图表需求，例如：
   - "创建一个用户登录的流程图"
   - "绘制微服务架构图"
   - "生成数据库 ER 图"

### 在项目中集成

如果你想在自己的项目中使用这些工具：

```javascript
// 1. 导入脚本
import { optimizeExcalidrawCode } from './scripts/optimizeArrows.js';
import { repairJsonClosure, safeParseJsonWithRepair } from './scripts/json-repair.js';

// 2. 准备提示词
import { SYSTEM_PROMPT, USER_PROMPT_TEMPLATE } from './prompts.js';

// 3. 生成图表
const userPrompt = USER_PROMPT_TEMPLATE(
  "创建一个用户登录流程图",
  "flowchart"  // 或 'auto' 自动选择
);

// 4. 调用 LLM
const response = await llm.chat({
  messages: [
    { role: 'system', content: SYSTEM_PROMPT },
    { role: 'user', content: userPrompt }
  ]
});

// 5. 后处理
const repairedJSON = repairJsonClosure(response);
const optimizedJSON = optimizeExcalidrawCode(repairedJSON);

// 6. 渲染
excalidrawAPI.updateScene({
  elements: JSON.parse(optimizedJSON)
});
```

## 核心组件说明

### System Prompt (references/system-prompt.md)

完整的系统提示词，定义了：
- AI 的任务和工作流程
- ExcalidrawElementSkeleton API 文档
- 最佳实践和视觉风格指南
- 图像处理说明

### Chart Specifications (references/chart-specs.md)

每种图表类型的详细视觉规范：
- 形状约定（使用哪些元素类型）
- 布局指南（空间排列）
- 配色方案（视觉样式）
- 连接模式（元素如何关联）

### Arrow Optimization (scripts/optimizeArrows.js)

智能箭头优化算法的核心实现：

```javascript
// 主函数
optimizeExcalidrawCode(codeString)

// 关键函数
determineEdges(startEle, endEle)        // 计算最优边对
getEdgeCenter(element, edge)            // 获取边中心坐标
getStartEdgeCenter(startEle, endEle)    // 起始元素边中心
getEndEdgeCenter(endEle, startEle)      // 结束元素边中心
```

### JSON Repair (scripts/json-repair.js)

JSON 修复工具实现：

```javascript
// 基础修复
repairJsonClosure(input)

// 安全解析（带错误处理）
safeParseJsonWithRepair(input)
// 返回: { ok, value, error }
```

## 与 Smart Excalidraw Next 的关系

本 Skill 基于 [Smart Excalidraw Next](https://github.com/liujuntao123/smart-excalidraw-next) 项目的核心技术构建：

- **源项目**: Smart Excalidraw Next 是一个完整的 Web 应用，提供图形化界面让用户通过自然语言生成 Excalidraw 图表
- **本 Skill**: 将项目的核心 AI 图表生成能力提取为 Claude Code Skill，让 AI 助手可以直接使用这些能力

### 技术复用

从 Smart Excalidraw Next 项目中复用的核心组件：

| 组件 | 源文件 | Skill 位置 |
|------|--------|-----------|
| 箭头优化算法 | `lib/optimizeArrows.js` | `scripts/optimizeArrows.js` |
| JSON 修复工具 | `lib/json-repair.js` | `scripts/json-repair.js` |
| 提示词系统 | `lib/prompts.js` | `references/system-prompt.md` |
| 图表规范 | 项目文档 | `references/chart-specs.md` |

### 使用场景对比

**Smart Excalidraw Next (Web 应用)**:
- 适合终端用户直接使用
- 提供图形化界面
- 支持实时编辑和导出
- 在线访问：https://smart-excalidraw.aizhi.site/

**Excalidraw Prompt Engineer Skill**:
- 适合开发者和 AI 工作流
- 通过 Claude Code 调用
- 可集成到自动化流程中
- 适合批量生成和程序化操作

## 最佳实践

### 1. 选择合适的图表类型

根据内容自动选择或明确指定：

```javascript
// 自动选择（推荐）
USER_PROMPT_TEMPLATE(userInput, 'auto')

// 明确指定
USER_PROMPT_TEMPLATE(userInput, 'flowchart')
```

### 2. 布局规划

- 主要元素间保持至少 800px 间距
- 预先计算位置避免重叠
- 使用一致的尺寸规范

### 3. 元素绑定

确保箭头正确绑定到元素：

```json
{
  "type": "arrow",
  "start": { "type": "rectangle" },
  "end": { "id": "target-element-id" }
}
```

### 4. 配色方案

每个图表使用 2-4 种主色调，保持视觉一致性。

## 高级特性

### Frame 分组

使用 frame 元素组织相关元素：

```json
{
  "type": "frame",
  "children": ["elem-1", "elem-2"],
  "name": "Neural Network - Input Layer"
}
```

### 多模态处理

支持图像输入，AI 会分析图像并转换为 Excalidraw 格式。

### 自定义规范

可扩展图表规范以支持特定领域需求。

## 故障排除

### JSON 格式错误
使用 `json-repair.js` 处理常见的 LLM 输出问题。

### 箭头连接不正确
确保箭头包含 `start` 和 `end` 绑定，然后应用箭头优化算法。

### 元素重叠
检查布局规划，确保元素间有足够间距（建议 800px+）。

### 视觉风格不一致
明确指定图表类型，严格遵循 `chart-specs.md` 中的规范。

## 测试

查看 `TEST-REPORT.md` 了解完整的测试报告，包括：
- 功能测试结果
- 性能基准测试
- 已知问题和限制

## 贡献

欢迎贡献！如果你想：
- 添加新的图表类型
- 改进箭头优化算法
- 增强 JSON 修复能力
- 完善文档

请访问主项目仓库：https://github.com/liujuntao123/smart-excalidraw-next

## 许可证

MIT License

## 相关链接

- **主项目**: [Smart Excalidraw Next](https://github.com/liujuntao123/smart-excalidraw-next)
- **在线体验**: https://smart-excalidraw.aizhi.site/
- **作者微信**: liujuntaoljt

## 致谢

感谢 Smart Excalidraw Next 项目提供的核心技术支持，让这个 Skill 能够为更多开发者和 AI 工作流提供价值。

---

**用 AI 生成专业图表** - 让可视化创作更简单
