# deepseek harness

> 插件记录 · 采集日期 2026-12-23 · 版本号取自 npm registry 当日 `latest` 标签

| 插件名 | 插件简介 | GitHub 地址 |
| --- | --- | --- |
| billion-context | 上下文压缩插件。在编码代理与模型接口之间加一层本地代理，把「已消费完」的对话增量折叠成分层摘要，近期约 50K token 保持原样；100K 窗口即可装下约 5 倍 token 量，单会话可连跑数月、累计数十亿 token。提供 compress / decompress / search_context 等上下文工具，支持按需恢复原始内容并尽量保持 prompt cache 前缀稳定；适配 Claude Code、Codex、DSH 等多种 Coding Agent。npm：`billion-context@0.1.219` | https://github.com/ranxianglei/billion-context |
| dsh-context | 上下文洞察与管理插件。提供 context dashboard 与 `/context` 命令，把「上下文由哪些部分构成、每一轮如何演化」可视化出来，用于定位到底是哪些消息、工具结果、系统提示在吃窗口。偏观测与诊断，本身不做压缩，常与压缩类插件配合使用。npm：`dsh-context@0.99.1` | https://github.com/bowenliang123/dsh-context |
| dsh-cost-meter | 会话费用统计插件。展示本会话成本、当日累计费用与历史记录，并跟随官方价格同步；内置 170+ 模型 ID 的价格目录与自动匹配，支持多厂商多模型计费，还可查询与显示主流 Coding Plan 订阅额度。npm：`dsh-cost-meter@1.9.121` | https://github.com/Han-1413141/dsh-cost-meter |
| dsh-purge-community | `dsh-purge` 的独立社区维护分支。在宿主侧提供策略补丁、提示词与规则设置，并附带诊断信息、独立的更新检查与安装控制、本机备份与回滚。与上游同名包互斥（装一个会覆盖另一个），安装前必须核对 owner。npm 上的 `dsh-purge-community` 是 `0.0.0-stage` 占位包，实际分发走 GitHub Release 附件 `dsh-purge-community.tgz` | https://github.com/kingcharleslzy-ai/dsh-purge |
| dsh-market | 可视化插件市场。在 DSH 内浏览、搜索社区插件，一键安装并管理已装插件，带「猜你喜欢」推荐。注意 npm 包名是 `dshmarket`，直接装 `dsh-market` 会 404。npm：`dshmarket@1.88.8` | https://github.com/dsh-market/dsh-market |
| dsh-archive-manager | 归档会话的查看、搜索、预览、恢复与永久删除（`@michengai/dsh-archive-manager@1.10.3`） | https://github.com/MichengAI/dsh-archive-manager |
## 安装速查

`dsh plugin` 底层通过 pnpm 安装插件，所以先在当前 Node 版本下装好 pnpm（`npm i -g pnpm`），否则会报 `pnpm is not installed for this Node.js version.`

```bash
# npm 预构建包（推荐）
dsh plugin --profile web add billion-context
dsh plugin --profile web add dsh-context
dsh plugin --profile web add dsh-cost-meter
dsh plugin --profile web add dshmarket

# dsh-purge-community：走 GitHub Release 预构建包
dsh plugin --profile web add -w "https://github.com/kingcharleslzy-ai/dsh-purge/releases/latest/download/dsh-purge-community.tgz"

dsh plugin --profile web add @michengai/dsh-archive-manager

# GitHub 源码方式（任意插件）
dsh plugin --profile web add github:ranxianglei/billion-context
