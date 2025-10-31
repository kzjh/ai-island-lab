# AI 小岛 · 仓库起步模板

> 口号：**用 AI 自动化，找回节奏。**

这是 AI 小岛的统一仓库模板（starter）。用于集中管理：n8n 工作流、Notion 模板、封面图模板、脚本与文档。

---

## 目录结构

```
.
├─ flows/                # 自动化工作流（n8n 等）
│  └─ n8n/               # n8n 导出的 JSON
├─ templates/            # 设计模板（公众号封面、卡片等）
│  └─ wechat_cover/      # 2:1 封面图模板 & 说明
├─ notion/               # 与 Notion 交互的脚本/结构
├─ scripts/              # 实用脚本（备份、同步、批处理）
├─ docs/                 # 文档（规范、流程、架构图）
├─ .github/              # GitHub Issues / PR 模板
├─ .gitignore
├─ .gitattributes
├─ LICENSE
└─ README.md
```

## 快速开始

1. **创建仓库**：在 GitHub 新建 `ai-island-lab`（建议 *Private*）。
2. **本地初始化**：
   ```bash
   git clone <你的仓库地址> ai-island-lab
   cd ai-island-lab
   ```
3. **把本模板内容拷入仓库**（或在 GitHub 页面直接拖拽上传）。
4. **首次提交**：
   ```bash
   git add .
   git commit -m "chore: 初始化 AI 小岛仓库结构"
   git push origin main
   ```

## 分支与提交规范（轻量版）

- `main`：稳定可用；
- `dev/*`：开发分支，例如 `dev/wechat-cover`；
- 提交信息：`type(scope): message`
  - 常用 type：`feat` 新功能、`fix` 修复、`docs` 文档、`chore` 杂项、`refactor` 重构。

## 配置文件

- `.env.example`：示例环境变量，请复制为 `.env` 使用（不要把真实 `.env` 提交到仓库）。

## 许可证

本仓库默认采用 MIT 许可证（见 `LICENSE`）。

## 贡献

欢迎通过 Issues / PR 参与协作：文本改进、工作流优化、模板补全。

—— AI 小岛

## 预览

GitHub Pages 预览： https://kzjh.github.io/ai-island-lab/dual-cta/
部署方式：main 分支下的 `/docs` 目录发布。
