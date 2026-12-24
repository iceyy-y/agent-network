# commhub-server 0.9.18

基于 `main@b8ae9e0c59ce7cadd5cbee8f1045d72e32dbf345` 准备 `@sleep2agi/commhub-server@0.9.18` 发布包（版本准备 PR，待 `admin` 明确批复「可以」后由发布流程统一合入并发布至 npm）。

## 本版核心改动（较 `0.9.17`）

1. **单轮 Token 归属去重台账、三态费用折算与按权限查询接口（`#6757`，PR `#4543`）**：
   - 新增增量表 `node_turn_token_usage` 与节点鉴权上报入口 `POST /api/token-usage`，以 `(network_id, node_id, turn_key)` 主键实现 `ON CONFLICT DO NOTHING` 幂等去重，重试不重复累加账本与旧版 `node_token_usage` 小时汇总；严格执行 `reasoning_tokens <= output_tokens` 防双算校验。
   - 实现三态费用口径：`actual_cost_usd`（上游实付）、`estimated_cost_usd`（API 列表价估算）、`api_equivalent_usd`（订阅制 API 等效值）与 `pricing_status`（`known` / `partial` / `unknown`），未收录模型保持 `null` 与 `unknown` 绝不误归零。
   - 新增按权限门控查询接口 `GET /api/tasks/:task_id/token-usage` 与 `GET /api/sessions/token-usage`（均带 `Cache-Control: no-store`，严格校验网络与可见节点范围并拒绝 `ntok_` 与跨网越权）。

2. **组织与部门「近期大目标」双库存储、REST 鉴权与 `org_whoami` 透出（`#6762`，PR `#4545`）**：
   - 新增增量表 `network_org_goals` 及 `GET/PUT /api/networks/:id/org-goals`、`GET/PUT /api/networks/:id/org-goals/:scope_id`（`Cache-Control: no-store`），支持根组织 `root` 与多级部门目标读写、Unicode 码点长度校验与删除部门联动清理。
   - 节点 `ntok_` 调用 `/mcp` `org_whoami` 自动透出 `org_goals`（`root_goal`、`department_goal`、`ancestors` 继承链），跨网零泄露且 `/mcp` `tools/list` 零字节变动。

3. **人类成员「近期目标与 OKR」+ `org_whoami` 主人 OKR 与全网团队 `team_goals` 全景透出（`#6768`，PR `#4549`）**：
   - 新增增量表 `network_member_goals` 及 `GET/PUT /api/networks/:id/member-goals`、`GET/PUT /api/networks/:id/member-goals/:user_id`（支持 `:user_id="me"`、`Cache-Control: no-store`），支持本人自写、owner/admin 与 RFC-040 部门负责人代管子树成员及移出成员联动清理。
   - 节点 `ntok_` 调用 `/mcp` `org_whoami` 同时透出所属人类 `owner_goals` 与全网跨部门 `team_goals` 全景视图，保持跨网隔离与 `tools/list` 零漂移。

4. **收件箱可执行 `task` 优先于 `reply`/`message` 防 20 条窗口队头阻塞饿死（P0 `#6773`，PR `#4548`）**：
   - 调整 `get_inbox` 默认混合拉取与 `human_first=true` 排序，使 `control`/`task`/`broadcast` 优先于 `reply`/`message`/`ack`，防止积压历史未 ACK 回复占满首页窗口导致定时任务与普通任务永久饿死，同时保持游标分页无丢无重。

## 全隔离迁移、回滚与端到端预演（`279/279 PASS`）

在 `/dev/shm` 独立 `HOME`、独立临时 SQLite WAL 库与 `127.0.0.1` 随机空闲端口下，基于真实独立 Hub 进程完成 `0.9.17 (472b16b68) → b8ae9e0c → 0.9.17` 升级、联调与回滚预演（对生产零流量）：

- **Phase 1（`0.9.17` 预置基线｜38 断言）**：建网/跨网、建多级部门树、配置 `task_access='all'` 与 `scoped` 成员、注册节点并写入历史任务与收件箱消息；锁定 `tools/list` 基线（`owner=67`、`node=64`），`slow-sql=0`、报错 `0`。
- **Phase 2（同库热升 `b8ae9e0c` 兼容核验｜22 断言）**：WAL 迁移零报错、零 `slow-sql`，3 张增量表无损建表；既有成员权限/部门/历史任务/收件箱消息 100% 保留；`/mcp` `tools/list` 与 `0.9.17` 0 字节漂移。
- **Feature ①（`#6762` + `#6768`｜41 断言）**：全网/多级部门目标 + owner OKR 写入、权限门控与节点 `org_whoami` 同时准确返回 `org_goals`、`owner_goals`、`team_goals` 且跨网零泄露。
- **Feature ②（`#6773`｜88 断言）**：灌入 35 条未 ACK `type='reply'` 后投递 1 条 `priority='normal'` `type='task'`，默认 `get_inbox(limit=20)` 与 `human_first=true` 首包第 1 条均立即命中该 `task`，翻页无损遍历全部 36 条消息。
- **Feature ③（`#6757`｜77 断言）**：`POST /api/token-usage` 同 `turn_key` 幂等去重（账本与小时汇总均精确 `turns=3`）、三态费用口径与未收录模型 `null`/`unknown` 校验、`GET /api/tasks/:task_id/token-usage` 与 `GET /api/sessions/token-usage` 权限门控全绿。
- **Phase 3（同库回滚 `0.9.17`｜13 断言）**：含新表与新数据的 WAL 库切回 `0.9.17` 零报错启动、零 `slow-sql`，既有接口与小时用量汇总均正常可读。

## Install

```bash
npm install -g @sleep2agi/commhub-server@0.9.18
```

## Upgrade

```bash
npm install -g @sleep2agi/commhub-server@0.9.18
```
