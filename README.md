# Multi JavaScript Workspace

这是一个用于测试 JavaScript 项目依赖分析的示例 monorepo 仓库。

## 项目结构

```
multi-js-workspace/
├── package.json                    # 根项目 (25个依赖 + 14个开发依赖)
├── packages/
│   ├── ui-components/package.json  # UI组件库 (5个依赖 + 10个开发依赖)
│   └── utils/package.json          # 工具库 (3个依赖 + 3个开发依赖)
├── apps/
│   └── web/package.json            # Web应用 (13个依赖 + 7个开发依赖)
├── docs/package.json               # 文档站点 (2个依赖 + 1个开发依赖)
├── simple-tool/package.json        # 简单CLI工具 (1个依赖 + 0个开发依赖)
└── broken-config/package.json      # 错误配置文件 (用于测试解析失败场景)
```

## 特点

- **monorepo 结构**：包含多个子项目
- **不同依赖复杂度**：从1个依赖到25个依赖不等
- **不同目录层级**：根目录和子目录项目
- **多种项目类型**：库、应用、文档、CLI工具
- **版本要求配置**：有些项目指定了Node.js版本要求
- **main字段配置**：部分项目配置了main字段
- **错误处理测试**：包含一个JSON格式错误的package.json

这个仓库非常适合用来测试 JavaScript 项目依赖分析脚本的各种功能。
