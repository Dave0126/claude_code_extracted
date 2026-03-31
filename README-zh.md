# Claude Code 提取源码

English README: `README.md`

## 中文说明

本仓库包含一份**未经过混淆/压缩的 Claude Code 源码**（版本：`2.1.88`）。该源码来源为：从 **npm 源**下载 Claude Code 的发布包后，依据其中的 **source map** 进行反向还原/提取所得。

拉取来源（镜像）：`https://repo.huaweicloud.com/repository/npm/`

```bash
npm pack @anthropic-ai/claude-code@2.1.88 --registry=https://repo.huaweicloud.com/repository/npm/  
```

## 重要说明

- 本仓库**不是** Claude Code 的官方源码仓库，也**不代表** Anthropic 或任何相关方。
- 本仓库内容仅用于**学习与研究**（阅读实现、理解结构、调试分析等）。
- 版权、商标等权利归原作者/权利人所有；请勿将本仓库内容用于商业用途或任何可能造成侵权的场景。
- 若你是权利人且认为本仓库内容不当，请联系我以便处理（删除/下架等）。

## 还原方式（概述）

1. 从 npm registry（例如华为云 npm 镜像）下载 Claude Code 的发布包（tarball）。
2. 使用包内的 `*.map`（source map）将构建产物还原为更可读的源码结构。
3. 将提取结果整理到本仓库中。

## 目录结构

- `src/`: 通过 source map 提取/还原后的主要源码
- `vendor/`: 依赖/第三方相关文件（若存在）
