# agent-node 2.5.9

基于 `main`（`66ede8253d628b6ffa5333af99d02aa3d472452e`）的 `@sleep2agi/agent-node@2.5.9` **发版准备 PR**（待 `admin` 明确批复「可以」后再合入并执行发布，本 PR 阶段不执行 `npm publish`、不触发线上发版），同步更新配对常量 `PAIRED_AGENT_NODE_VERSION="2.5.9"`（`PAIRED_AGENT_NETWORK_VERSION` 保持 `"2.3.8"`，待 `2.5.9` 发完后再提交 `2.3.9` PR）。

## 本版核心改动（较 `2.5.8`）

1. **单轮完成增量 Token / 计费模式采集、幂等上报与老 Hub 兼容（`#6766` / 父卡 `#6721`，PR `#4547`）**：
   - 新增 `agent-node/src/runtime/turn-token-usage.ts` 并在 `agent-node/src/cli.ts` 与 `runtime-context-usage.ts` 接入全运行时回合完成路径：按 PR1 `hub#4543` 契约计算净增量（`uncached_input_tokens` 不含 `cache_read_tokens`、`output_tokens` 含 `reasoning_tokens`、自动标注 `billing_mode`），携带确定性幂等 `turn_key` 直调 `POST /api/token-usage`；连接新版 Hub 零小时表双计，连接老 Hub（返回 `404`/`400` 等）自动平滑降级到旧 `report_token_usage`。
2. **P0 修复无外部通道桥接时自回执漏 ACK 与收件箱 20 条窗口队头饿死（`#6774` / 父卡 `#6771`，PR `#4551`）**：
   - 新增 `agent-node/src/inbox-task-isolation.ts`：仅当节点实际启用外部 channel bridge（活跃 `telegram`/`feishu` 或非 `server:commhub` 的 `externalChannels`）时才保留 `from === ALIAS` 的 `reply` 未 ACK，默认 `channels: []` 收到自回执立即 `ack_inbox`；同时在工作拉取路径对截断且含非 `task` 行的收件箱页面执行客户端任务隔离（`types: ["task", "broadcast"]` + 超老 Hub `limit: 100` 降级），杜绝定时/普通任务被历史回执或消息饿死。
3. **团队与人类主理人 OKR 节点自动可见（`#6772` / 父卡 `#6761` / `#6767`，PR `#4553`）**：
   - 新增 `agent-node/src/org-goals-context.ts`：5 分钟 TTL 非阻塞拉取 Hub `org_whoami`（短超时 `2.5s`、0 重试），将全网总目标、本团队目标、上级链、主理人目标与 KR 及兄弟团队全景以 `<= 1200` 字符预算自动注入 `【Agent Network 接入边界】` 与持久化会话上下文；同一会话未变更轮次 0 重复堆叠，老 Hub 或未配置目标时 0 字符 0 告警。

## 发版前 `/dev/shm` 隔离离线打包与真实进程烟测证据（PASS，45/45 断言）

- **离线构建与打包**：
  - `sleep2agi-agent-node-2.5.9.tgz`（`839.4 kB`，6 files，shasum `fb12b0105678c61e5fa0d2e9b46780cf29aea60a`），解包安装至 `/dev/shm` 隔离前缀验证 `package.json` / `build-info.json` 与 `dist/cli.js --help` 正常。
  - 同隔离环境模拟验证 `sleep2agi-agent-network-2.3.9.tgz`（`1.9 MB`，228 files，shasum `4daef0cd2c9257e055c83ba816b5630b21543ea2`）构建与打包正常。
- **真实双端隔离联调（`127.0.0.1` 临时 Hub `main@66ede8253d` + 独立 SQLite + 已打包 `agent-node@2.5.9`，对生产零流量）**：
  - `#6766`：单轮任务落盘 `node_turn_token_usage`（反缓存双计 `uncached_input_tokens=900` + `cache_read_tokens=300`、`output_tokens=250`、`reasoning_tokens=40`、`reported_cost_usd=0.0123`）、`node_token_usage` 小时表仅累加 1 次、同 `turn_key` 重放返 `deduplicated: true` 且不重复累加；模拟 `404` 老 Hub 平滑回退旧 `report_token_usage`。
  - `P0 #6774`：预先灌入 25 条未 ACK `from === ALIAS` 自回执后投递 `normal` 任务，节点首轮即优先消费任务并自动 `ack_inbox` 将 25 条历史自回执清零至 `0 pending`。
  - `#6772`：通过临时 Hub REST 写入全网/本部门/兄弟团队目标与主理人 KR（90%），Turn 1 自动注入 `【当前组织与团队近期 OKR 大目标（Hub 实时同步）】`，Turn 2 同会话未变更 0 重复膨胀，更新目标后新会话自动刷新至 V2，模拟无目标字段老 Hub 注入 0 字符且 0 告警日志。
  - 烟测结束后已清理全部临时子进程与 `/dev/shm` 目录，`/proc/*/environ` 与 `ss -ltn` 复核 0 残留。

## Install

```bash
npm install -g @sleep2agi/agent-node@2.5.9
```

## Upgrade

```bash
npm install -g @sleep2agi/agent-node@2.5.9
```
