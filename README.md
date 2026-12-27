# xxh11432.github.io

熊潇华（[@xxh11432](https://github.com/xxh11432)）的个人主页，托管于 GitHub Pages：

- 在线地址：**https://xxh11432.github.io/**
- 旗舰项目：**[GitStarts](https://www.gitstars.cn/)**（[源码](https://github.com/xxh11432/GitStarts)）

## 设计与特性

- **极客账本视觉体系（Engineering Ledger）**：深色黑曜石终端风默认主题 + 浅色蓝图主题自由切换（`localStorage` 持久化）
- **零外部阻塞依赖**：纯原生 HTML / CSS / JavaScript，内联 SVG Favicon，静态本地资源，避免第三方图床与统计代理超时报错
- **交互式终端**：Hero 区域内置 `xxh11432@cqu` 命令行（支持 `help` / `ls` / `cat <repo>` / `stack` / `stats` / `theme` / `contact` / `clear`）
- **命令面板**：支持 `⌘K` / `Ctrl+K` 键盘检索与快捷跳转
- **完整开源矩阵**：收录 `GitStarts`、`AppGitstars`、`resume-skills`、`resume-master`、`code-review-skill` 全部 5 个公开项目，支持分类筛选与语言分布展示
- **实时数据同步与优雅降级**：尝试通过 CORS 友好的 GitHub REST API 更新仓库数与 Star 数；失败或离线时静默回退至已验证快照，控制台零报错

## 本次修复记录

- 移除无法访问或已超时的第三方外链统计/图标（`github-readme-stats.vercel.app`、`techstack-generator.vercel.app`、`streak-stats.demolab.com` 等）
- 停用长期失败或冗余的模板 GitHub Actions（`contrib.yml` 403、`metrics.yml` 缺 `METRICS_TOKEN`、`waka.yml` 缺 `GH_TOKEN`/`WAKATIME_API_KEY`、`snake.yml` 重复生成）
- 替换占位的外部头像与杂乱模板 README，改用真实 GitHub 头像与 `GitStarts` 实景截图

## 本地预览

直接用浏览器打开 `index.html` 即可（无需构建步骤）。
