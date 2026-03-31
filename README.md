# Claude Code Extracted Source

Chinese README: `README-zh.md`

## English

This repository contains an **unobfuscated / unminified extracted source** of Claude Code (version: `2.1.88`). The source was obtained by downloading the Claude Code release package from an **npm registry**, then reconstructing/extracting readable sources using the shipped **source maps**.

Mirror used: `https://repo.huaweicloud.com/repository/npm/`

```bash
npm pack @anthropic-ai/claude-code@2.1.88 --registry=https://repo.huaweicloud.com/repository/npm/  
```

### Important Notice

- This is **NOT** an official Claude Code source repository and does **NOT** represent Anthropic or any related party.
- The contents are provided **for learning and research only** (reading implementation details, understanding structure, debugging/analysis, etc.).
- Copyrights, trademarks, and other rights belong to the original author(s)/rightsholder(s). Do not use this repository for commercial purposes or any potentially infringing activities.
- If you are a rightsholder and believe this repository is inappropriate, please contact me for removal/takedown.

### Extraction (High Level)

1. Download the Claude Code release tarball from an npm registry (e.g. Huawei Cloud npm mirror).
2. Use the bundled `*.map` source maps to reconstruct more readable source files.
3. Organize the extracted output into this repository.

### Layout

- `src/`: primary extracted/reconstructed sources
- `vendor/`: dependencies / third-party files (if any)
