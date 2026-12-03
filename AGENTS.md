# AGENTS.md — console-ui

本仓库是 000mycodes Tier 0 的**控制台设计令牌单一事实源**，只输出 token 变量；
组件样式仍留在各产品仓。详细边界、消费方和改令牌流程见 `README.md`。

## 先读

1. `README.md`：边界、使用方式、消费方、改令牌流程。
2. `handoff.md`：当前状态与唯一活跃待办入口。
3. `docs/README.md`：本仓文档地图。
4. 全局规范：
   - 文档：`../bayjf/docs/DOC-CONVENTION.md`
   - Git / 提交：优先读本地 `../bayjf/docs/GIT-CONVENTION.md`；远程/CI 兜底读 [GitHub](https://github.com/bayernjf/bayjf/blob/dev/docs/GIT-CONVENTION.md)。
   - Tier：`../bayjf/docs/PROJECT-TIER-CONVENTION.md`

## 硬约束

- `tokens.css` 是令牌唯一事实源；不要手改消费方内嵌块或 `tokens.lock`。
- 改令牌后必须运行 `npm run sync`，并让消费方运行 `npm run check:tokens`。
- 提交信息用英文 Conventional Commits；原子提交；在 `dev` 分支工作，不直接改 `main`。
- 不提交 `.env`、凭证、生成物或消费方仓库内的临时文件。
- 新增消费方：在 `scripts/sync.mjs` 的 `CONSUMERS` 增加一项，再跑 `npm run sync`。

## 常用命令

```bash
npm run check     # 只校验令牌同步，发现漂移退出码 1
npm run sync      # 写入所有消费方 + 刷新 lock + 同步校验脚本
npm test          # 令牌同步脚本测试
```

## 文档规则

- 文档入口是 `README.md` 与 `docs/README.md`。
- 新文档按 `DOC-CONVENTION.md` 命名：稳定文档用 `NN-<topic>.md`，一次性记录用 `YYYY-MM-DD-<topic>.md`。
- 完成工作后更新 `handoff.md` 的待办状态、证据路径和 `updated` 日期。
