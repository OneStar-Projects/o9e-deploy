# 生产配置变更记录

记录 cosl-6456（192.169.219.215）上的配置类变更，供后续分析与回溯。

格式：每次变更一节，包含**背景 / 变更前实测 / 变更内容 / 执行步骤 / 变更后验证 / 回滚方法 / 遗留项**。
"实测"一律记录命令和原始输出，不记结论性描述——结论会过期，数据不会。

---

## 2026-08-27　关闭 Center.AnonymousAccess

### 背景

排查"分区域隔离"方案时发现，n9e 有两个匿名访问开关处于打开状态，导致**未登录即可读取指标数据和告警详情**。
这使得任何基于业务组/数据源的隔离方案都失去意义——鉴权代码根本不会被执行：

```go
// center/router/router_query.go 的四处调用点
if !anonymousAccess && !CheckDsPerm(ctx, f.DatasourceId, f.Cate, q) { ... }
//  ^^^^^^^^^^^^^^^^ 为 true 时整个鉴权被短路跳过

// center/router/router_funcs.go:183
func HasPermission(ctx, c, sourceType, sourceId string, isAnonymousAccess bool) bool {
	if sourceType == "event" && isAnonymousAccess {
		return true      // 告警详情直接放行
	}
```

### 变更前调研

**配置来源**：`etc/o9e/config.toml.tpl:66-68`，容器 entrypoint 用 envsubst 渲染成 `/app/etc/config.toml`。

**git 溯源**：这三行从初始提交 `bfa6285`（2026-06-08「init: o9e single-node 部署仓库」）就存在，
中间两次改动都只涉及相邻的 `TopoStudioUrl`。上游 n9e 自带的示例配置 `nightingale/etc/config.toml:135-137`
同样是 `true`。

> 结论：**这是上游示例配置的惯性，不是为了让某个功能跑起来而特意打开的**。降低了关闭的风险评估。

**调用方调研**（nginx access log，容器重启后约 6 小时窗口，共 11948 行）：

| 端点 | 调用次数 |
|---|---|
| `/api/n9e/proxy/1/*`（指标查询） | 9841 |
| `alert-cur-event` / `alert-his-event` | 0 |
| `event-notify-records` / `event-detail` / `alert-eval-detail` | 0 |
| `query-range-batch` / `ds-query` / `logs-query` | 0 |

User-Agent 分布：`Mozilla/5.0 (Macintosh ... Chrome/151)` 11937 次，`curl/8.7.1` 1 次。
全部 9952 次 `/proxy/1` 来自 `172.20.0.1`（docker 网关 = 宿主机），Referer 为 `http://localhost:28765/biz-wall`
——**是本地开发前端的业务墙页面，不是生产用户或免登录集成**。

直连 17000 的连接（绕过 nginx）只有 `deepflow-server`（172.23.0.4），走 remote-write，不受本开关影响。

> **证据局限**：nginx 容器 6 小时前重启过，日志窗口只有 6 小时，且恰好是本地开发时段，样本有偏。
> 不能排除其他时段存在别的调用方。若需更强证据，可先打开 `PrintAccessLog`（当前 `false`）观察 1-2 天。

### 变更前实测（基线）

直连 n9e，不带任何认证：

```bash
for p in "proxy/1/api/v1/query?query=up" "alert-cur-event/1" "alert-his-event/1" "event-notify-records/1"; do
  printf "%-42s %s\n" "$p" "$(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:17000/api/n9e/$p")"
done
```

```
proxy/1/api/v1/query?query=up               200
alert-cur-event/1                           200
alert-his-event/1                           200
event-notify-records/1                      200
```

### 变更内容

`etc/o9e/config.toml.tpl`：

```diff
 [Center.AnonymousAccess]
-PromQuerier = true
-AlertDetail = true
+PromQuerier = false
+AlertDetail = false
```

### 执行步骤

服务器上的 `/home/kylin/o9e-deploy` 是 git checkout，但**落后本地一个 commit 且有未提交改动**
（`deepflow/common/config/deepflow-server/server.yaml`）。为避免 `git pull` 把 deepflow 的变更
一并带入，**直接修改服务器上的文件**，本地仓库另行提交保持一致。

```bash
# 1. 备份
cd /home/kylin/o9e-deploy
cp etc/o9e/config.toml.tpl /tmp/config.toml.tpl.bak.20260827-203412

# 2. 按行号精确替换（避免误伤同名字段）
sed -i "67s/^PromQuerier = true$/PromQuerier = false/; \
        68s/^AlertDetail = true$/AlertDetail = false/" etc/o9e/config.toml.tpl

# 3. 重启（entrypoint 重新 envsubst 渲染 config.toml）
docker restart o9e
```

重启耗时约 20 秒（7 次 3 秒轮询后转 healthy）。

### 变更后验证

**① 渲染结果**

```
[Center.AnonymousAccess]
PromQuerier = false
AlertDetail = false
```

**② 匿名访问**

```
proxy/1/api/v1/query?query=up               401   ← 已封堵（原 200）
alert-cur-event/1                           401   ← 已封堵（原 200）
alert-his-event/1                           401   ← 已封堵（原 200）
event-notify-records/1                      200   ← 仍开放（裸路由，不受本开关控制）
event-detail/abc123                         400   ← 仍开放，仅被 hash 格式校验拦下
```

**③ 采集链路未受影响**

```
count(up)                    = 61
time()-max(timestamp(up))    = 1.355 秒        ← 数据实时在写
```

**④ 告警引擎重新注册**

```
instance          engine_cluster  datasource_id  last_beat
172.20.0.6:17000  default         1              2026-08-27 20:38:04
172.20.0.6:17000  default         2              2026-08-27 20:38:04
172.20.0.6:17000  default         99999999       2026-08-27 20:38:04
```

**⑤ 日志**

`docker logs o9e --since 5m` 中仅有 alert_eval_3 的既有噪音
（`unmarshal annotations json failed`、`fill event target error, ident: 10.185.252.x doesn't exist in cache`），
与本次变更无关——那是 snmp 设备 IP 未注册为 target 导致的既有问题。

### 回滚方法

```bash
cd /home/kylin/o9e-deploy
cp /tmp/config.toml.tpl.bak.20260827-203412 etc/o9e/config.toml.tpl
docker restart o9e
```

### 遗留项

**① 需人工验证的页面**

本次变更后，未登录的取数调用会返回 401。**唯一已知的高频调用方是业务墙页面 `/biz-wall`**
（本地开发前端 localhost:28765）。

> **2026-08-27 已验证：业务墙正常出数**，说明该页面携带登录态，不依赖匿名通道。
> 本项关闭。

**② 三个不受开关控制的裸路由（仍然完全开放，需改代码）**

`center/router/router.go:449-452`，均无 `rt.auth()`，handler 内部也无鉴权：

| 路由 | 泄露内容 |
|---|---|
| `GET /event-notify-records/:eid` | 通知记录：谁被通知、通过什么渠道 |
| `GET /event-detail/:hash` | 事件日志 HTML 页 |
| `GET /alert-eval-detail/:id` | 告警评估详情 |

**③ 告警通知链接**

`AlertDetail = false` 后，若告警通知模板中包含指向 `/alert-cur-event/:eid` 的链接，
收件人点开会要求登录。代码中已有替代机制 `ValidateSourceToken`（`__token` 查询参数，
见 `center/router/router_funcs.go:199`），可为通知链接签发一次性 token。
**当前未确认通知模板是否包含此类链接。**

**④ 本地仓库同步**

服务器已改，本地仓库需提交同样变更以避免漂移。
> 已完成：commit `bae2ae3`，两边文件内容（含注释）已对齐。

---

## 2026-08-27　区域业务组资源归属（测试样本）

### 背景

区域业务组框架已由人工建好（BJ / TJ / YJ / ZJ 四组，各配同名用户组，`perm_flag = rw`），
但四个组**零资源**，无法验证隔离效果。本次挑三台机器分别归入三个区域，
留 ZJ 为空组，用于后续实测下列行为：

- 区域用户能否只看到本区域机器
- **未归组机器是否对所有用户可见**（`router_target.go:82-87` 的 `bgids = append(bgids, 0)`）
- 空业务组用户会看到什么

### 变更前状态

```
业务组             机器  告警规则  看板
Default Busi Group   0      0       9
资源清单             0     22      10
network              1      0       0
BJ / TJ / YJ / ZJ    0      0       0
未归组机器：12 台
```

### 变更内容

```sql
INSERT IGNORE INTO target_busi_group (target_ident, group_id, update_at) VALUES
  ('YJ-IMC-1', 4, UNIX_TIMESTAMP()),   -- → BJ
  ('YJ-IMC-2', 5, UNIX_TIMESTAMP()),   -- → TJ
  ('YJ-IMC-3', 6, UNIX_TIMESTAMP());   -- → YJ
```

直接写库而非走 API：该表的过滤在查询期做 SQL join，无需等缓存刷新。
表有唯一键 `(target_ident, group_id)`，用 `INSERT IGNORE` 保证幂等。

### 变更后验证

```
id  name                targets                    cnt
 3  network             yjcollect2.13-10.185.2.13    1
 4  BJ                  YJ-IMC-1                     1
 5  TJ                  YJ-IMC-2                     1
 6  YJ                  YJ-IMC-3                     1
 7  ZJ                  (空)                         0
仍未归组：9 台
```

三台机器均为 windows / categraf v0.5.13 / 10.185.2.x：
`YJ-IMC-1` = 10.185.2.1，`YJ-IMC-2` = 10.185.2.2，`YJ-IMC-3` = 10.185.2.3。

### 回滚方法

```sql
DELETE FROM target_busi_group WHERE target_ident IN ('YJ-IMC-1','YJ-IMC-2','YJ-IMC-3');
```

### 遗留项

- 仍有 **9 台机器未归组**，按"未归组 = 对所有人可见"的语义，它们对任何登录用户都可见。
  正式启用区域隔离前必须全部归组，且需要新机器上线时的归组流程或代码兜底。
- 22 条告警规则仍全部挂在"资源清单"组，19 个看板在 Default / 资源清单，均未按区域拆分。

---

## 2026-08-27　隔离效果实测（临时账号，已删除）

### 方法

建临时账号 `test-bj`（`Standard` 角色，仅加入 `BJ` 用户组 → 对 `BJ` 业务组有 `rw`，
该组含唯一机器 `YJ-IMC-1`），登录取 JWT 后逐个调 API，与"正确隔离下应该看到什么"对照。

账号创建走 SQL（`CryptoPass = MD5(salt + "<-*Uk30^96eY*->" + 明文)`，salt 取自 `configs` 表
的 `salt` 键）。**测试完毕已删除账号及其成员关系，残留检查为 0。**

### 结果

| 端点 | 正确隔离应看到 | 实际看到 | 结论 |
|---|---|---|---|
| `GET /targets` | 1 台（YJ-IMC-1） | **10 台** | ❌ 未归组的 9 台全部可见 |
| `GET /alert-cur-events/list` | 0 条 | **54 条**（全属"资源清单"组） | ❌ 告警不按业务组过滤 |
| `GET /cfgsync/instances` | 0 个 | **371 个** | ❌ 监控资源零隔离 |
| `GET /screen/busi-group-status` | 1 个业务组 | **7 个全部**（含 BJ/TJ/YJ/ZJ） | ❌ 大屏零隔离 |
| `POST /datasource/list` | 受限 | **VM-1 + ES-1 全可见** | ❌ 数据源无授权机制 |
| `GET /proxy/1/api/v1/query` | 403 | **200**，`count(up)` 返回 61 | ❌ 指标查询无鉴权 |
| `GET /boards?bids=22,23,17` | 403 | **3 个别组看板** | ❌ 看板可越权读 |
| `GET /busi-groups` | 仅 BJ | **仅 BJ** | ✅ 唯一正确的一项 |
| `GET /biz-systems` | — | 0 个（表为空） | ⚠️ 无样本，未验证 |
| `GET /cfgsync/secrets` | 403 | 0 个（表为空） | ⚠️ 无样本，未验证 |

**8 项可验证的推断中，7 项被证实存在，1 项（业务组列表本身）隔离正确。**

### 关键佐证

对照数据库真实分布，可排除"恰好没数据"的干扰：

```
alert_cur_event   group_id=2  55 条        ← 全部属于"资源清单"组
alert_his_event   group_id=2  25224 条（近7天）
```

test-bj 对 `group_id=2` **没有任何权限**，却读到了其中 54 条。

`GET /proxy/1/api/v1/query?query=count(up)` 返回 61 —— 拿到了全部 61 个 target 的指标，
包含其他区域的机器。

### 结论对方案的影响

此前列出的漏洞清单由**代码推断**升级为**实测证实**，改造优先级不变：

1. 数据源授权（`/proxy`、`/datasource/list` 两项一并解决）
2. cfgsync 过滤（371 个实例全裸）
3. 大屏 bgids 过滤
4. `EventHistoryGroupView = true`（告警事件，仅配置，最便宜）
5. `boardGetsByBids` 补权限
6. 全量归组（消除"未归组 = 公开"）

其中 **第 4 项是纯配置**，应最先做。

### 复现方法

如需再次验证，重建账号：

```sql
-- 密码 TestBJ@2026tmp，hash 依赖 configs.salt，换环境需重算
INSERT INTO users (username,nickname,password,roles,create_at,create_by,update_at,update_by)
VALUES ('test-bj','临时测试账号BJ','<MD5(salt+"<-*Uk30^96eY*->"+明文)>','Standard',
        UNIX_TIMESTAMP(),'ops-verify',UNIX_TIMESTAMP(),'ops-verify');
INSERT INTO user_group_member (group_id,user_id) VALUES (2, LAST_INSERT_ID());
```

---

## 2026-08-27　EventHistoryGroupView = true + 全量归组验证

### 背景

上一轮实测证实两个漏洞：区域账号能看到全平台告警（54 条）和全部未归组机器（9 台）。
本轮一次性修掉这两个——前者是配置项，后者由人工完成资源归组。

### 变更内容

**① 配置**：`etc/o9e/config.toml.tpl` 的 `[Center]` 段新增

```toml
EventHistoryGroupView = true
```

注意必须放在 `[Center.AnonymousAccess]` 子表**之前** —— TOML 语义下，子表之后的键会归入子表。

**② 数据**：13 台 target 全部归组（人工在界面完成）

```
network   1 台   yjcollect2.13-10.185.2.13
BJ        1 台   YJ-IMC-1
TJ        1 台   YJ-IMC-2
YJ       10 台   COSLOS-116/124/147/18/188/IAM、ecs-wlxxjk、YJ-DHCP-1/2、YJ-IMC-3
ZJ        0 台
未归组    0 台
```

### 执行

```bash
# 本地改好后同步到服务器(服务器 git checkout 落后且有未提交改动,不走 git pull)
scp etc/o9e/config.toml.tpl cosl-6456:/tmp/config.toml.tpl.new
ssh cosl-6456 'cd /home/kylin/o9e-deploy \
  && cp etc/o9e/config.toml.tpl /tmp/config.toml.tpl.bak.$(date +%Y%m%d-%H%M%S) \
  && cp /tmp/config.toml.tpl.new etc/o9e/config.toml.tpl'
docker restart o9e     # 第 6 次轮询(约 18 秒)转 healthy
```

渲染确认：

```
EventHistoryGroupView = true
PromQuerier = false
AlertDetail = false
```

### 验证（临时账号 test-bj，仅 BJ 组 rw，该组含 1 台 YJ-IMC-1）

**修复项**

| 端点 | 修复前 | 修复后 | |
|---|---|---|---|
| `GET /targets` | 10 台 | **1 台（YJ-IMC-1）** | ✅ |
| `GET /alert-cur-events/list` | 54 条（资源清单组） | **0 条** | ✅ |

**未修复项（基线对照，确认仍漏，等代码改造）**

| 端点 | 结果 |
|---|---|
| `GET /cfgsync/instances` | 371 个实例 |
| `GET /screen/busi-group-status` | 7 个业务组 |
| `POST /datasource/list` | ES-1, VM-1 |
| `GET /proxy/1` `count(up)` | 61 |
| `GET /boards?bids=22,23,17` | 3 个别组看板 |

账号验证后已删除。

### 回滚方法

```bash
# 配置
ssh cosl-6456 'cd /home/kylin/o9e-deploy && cp /tmp/config.toml.tpl.bak.<时间戳> etc/o9e/config.toml.tpl'
docker restart o9e
# 归组(如需)
DELETE FROM target_busi_group WHERE target_ident IN (...);
```

### 遗留项

**targets 的增量问题未解决。** 本次只清了存量：13 台全部归组后，未归组集合为空，
`router_target.go:86` 的 `bgids = append(bgids, 0)` 匹配不到东西，所以不再泄露。

但**新机器首次上报时没有业务组记录**，又会落进"未归组"集合，对所有区域用户可见。
三种解法：

- **A 每次人工归组** —— 靠流程，迟早漏
- **B 去掉 `append(0)`** —— 一行改动，但新机器对区域用户完全不可见，违背上游"防止新机器丢失"的设计意图
- **C 建一个 `_未分配` 业务组，target 注册时自动归入，只授权管理员组** —— 推荐。
  未归组集合恒为空，新机器不丢失，区域用户看不到尚未确定归属的机器

> **更正（08-30）**：C 已落地，但组名是 **`_待分配`**（不是 `_未分配`）。
> 现场未归组机器数为 0。注意 `EnsureUnassignedBusiGroup` 是**按组名**找组的，
> 在 UI 里重命名这个组会静默再建一个重名组，老组里的机器就此滞留。

### 剩余改造项优先级

```
1. 数据源授权        /proxy + /datasource/list 一并解决    ~2.5 天
2. cfgsync 过滤      371 个实例全裸,面最大                  ~2 天
3. 大屏 bgids 过滤                                          ~1.5 天
4. boardGetsByBids 补权限                                   ~0.5 天
5. target 增量兜底(方案 C)                                  ~0.5 天
```

> **更正（08-30）**：这 5 项**已全部完成**。另外 08-30 的全量审计又挖出 12 个
> 同类越权（`bgrw()` 只锁 URL 的 `:id`、不看 body 里的 `ids[]`），
> 含一个零判权的 `POST /alert-cur-events/card/details`，已一并修完。
> 见本文件 08-30 条目第二节。

---

## 2026-08-27　告警规则归属区域业务组

### 背景

上一轮把 `EventHistoryGroupView` 打开后，区域账号看到 0 条告警。**这不是隔离做对了**——
是区域用户对告警所在的业务组没有权限。结果看着一样，原因完全不同。

根因：告警事件的业务组**来自规则所在的组，不是被监控对象的归属**。
`models/alert_rule.go:1268`：

```go
event.GroupId = ar.GroupId
```

当时 22 条规则全挂在「资源清单」组（该组 0 台机器、只授权管理员组），
而被监控的 371 个设备归 `YJ`。**规则和它监控的对象不在同一个业务组**，
导致区域用户能看到自己的设备，却看不到这些设备的任何告警。

另一个佐证：54 条告警的 `target_ident` 全是 snmp 设备 IP（10.185.103.x / 10.185.240.x），
这些 IP 根本不在 `target` 表里，所以没有业务组——这也解释了 n9e 日志里那批
`fill event target error, ident: 10.185.252.x doesn't exist in cache`。

### 变更前调研

**22 条规则的 PromQL 全是全局的，没有区域维度：**

```
net-icmp-down      snmp_icmp_up == 0
net-port-down      snmp_interface_status_ifOperStatus == 2 and on(...)
机房温度过高        room_temperature{site!=""} > 35
UPS负载过高         ups_output_load_percent{site!=""} > 95
alert-1            cpu_usage_active > 99
```

`site` 标签的值是具体机房名（`vip汇聚`、`机关227`、`科技园A座1层大屏操作室`…），
是楼栋/房间级别，**不是区域维度**。

**但指标上已有可用的区域代理 —— `ident` 标签：**

```
snmp_icmp_up{ ..., ident="yjcollect2.13-10.185.2.13", area="燕郊", location="汇聚机房" }
room_temperature{ ..., ident="yjcollect2.13-10.185.2.13", site="vip汇聚" }
```

`ident` 是采集机身份，由 categraf 全局配置提供。而按设计「区域 = 采集机」，
所以在打 `region` 标签之前，`ident` 就是现成的区域代理。

**当前所有数据都来自同一台采集机 `yjcollect2.13`，它归 `YJ` 组** ——
因此这批规则整体归 YJ 即可，无需改任何 PromQL。

### 例外：一条规则跨区域

`alert-1`（`cpu_usage_active > 99`）是唯一的主机类规则。实测
`count(cpu_usage_active) by (ident)` 覆盖 `YJ-IMC-1`(BJ组)、`YJ-IMC-2`(TJ组)
及 YJ 组的机器，**跨三个区域**。

保持在「资源清单」组不动。理由：BJ/TJ 当前各 1 台是实测样本，正式区域划分未定，
等定了再决定是拆成多份还是留总部统管。

### 变更内容

```sql
UPDATE alert_rule SET group_id = 6 WHERE group_id = 2 AND id <> 1;        -- 21 条
UPDATE alert_cur_event e JOIN alert_rule r ON r.id = e.rule_id            -- 59 条存量事件
  SET e.group_id = r.group_id WHERE e.group_id <> r.group_id;
```

结果：

```
变更前   group_id=2  22 条规则
变更后   group_id=2   1 条(alert-1)
         group_id=6  21 条
当前告警 group_id=6  59 条
```

### 验证（临时账号 test-bj / test-yj，测后已删除）

```
账号       机器        告警         可见业务组   监控资源
test-bj    1 台        0 条         BJ           371 个   ← 仍漏
test-yj    11 台       55 条        YJ           371 个   ← 仍漏
```

**告警隔离已正确工作**：YJ 用户看到自己设备的 55 条告警，BJ 用户看到 0 条
（BJ 组确实没有网络设备）。59→55 是期间有告警恢复的正常波动。

监控资源两个账号都看到 371 个，符合预期——cfgsync 过滤尚未改造。

### 回滚方法

```sql
UPDATE alert_rule SET group_id = 2 WHERE group_id = 6;
UPDATE alert_cur_event e JOIN alert_rule r ON r.id = e.rule_id SET e.group_id = r.group_id;
```

### 遗留项

**① 拆采集机后规则要按区域复制。** 一条规则只能挂一个 `group_id`，
所以每个区域一套。届时 PromQL 加 `{region="R"}` 过滤。

**`region` 比 `ident` 更适合做这个过滤**：一个区域可能有多台采集机，
用 `ident` 得写 `{ident=~"a|b|c"}`，加机器就要改规则；用 `region` 则新采集机自动纳入。

> **更正（08-30）**：上面这段结论反了，最终走的是 ident。
> 反对 ident 的理由是「加机器就要改规则」——那只在**人手写死** regex 时成立。
> 实际实现是**查询时从 `target_busi_group` 现算** ident 集合，新采集机一进组就
> 自动纳入，规则本身不含 ident。这条反对意见因此不成立，而 region 标签那边的代价
> （改 13 台采集机、序列全断、历史不可见）是实打实的。详见 08-30 条目第一节。

**② `alert-1` 的归属待定**，取决于正式区域划分和主机的真实分布。

**③ 一个语义提醒**：区域用户看到的告警数量取决于「规则挂在哪个组」，
而不是「告警对象属于哪个区域」。若将来出现"A 区域的规则监控了 B 区域的设备"，
告警会归 A，隔离就错位了。规则的 PromQL 过滤范围必须和它所在的业务组一致——
这条没有任何机制强制，只能靠规范。

> **更正（08-30）**：③ 不只是「靠规范」的问题，它是**指标层隔离的一个可达绕过**。
> `Standard` 角色持有 `/alert-rules/{add,put,del}`，区域用户能建一条查别的区域指标
> 的规则，再从告警内容里把数据读出来。求值时没有用户上下文，注入不到那一层。
> 处置方案 A/B 见 `design-multi-region.md` §10。

---

## 2026-08-28　数据源授权列迁移（先于代码部署）

### 背景

数据源授权改造（n9e commit `bf219f1a`）新增 `datasource.busi_group_ids` 列。
该列由 n9e 启动时的 `AutoMigrate` 自动创建，但**如果等代码部署时才建列，
会出现一个白屏窗口**：

```
新版启动 → AutoMigrate 建列(全 NULL) → 按「未授权 = 仅 admin」规则,
所有区域用户瞬间查不到任何指标 → 直到 UPDATE 执行完才恢复
```

故先于部署手工加列并赋值。旧版二进制不认识这一列，加了完全无感。

### 变更内容

```sql
ALTER TABLE datasource
  ADD COLUMN busi_group_ids varchar(1024) NULL
  COMMENT "authorized busi group ids as json array, empty means admin only";

UPDATE datasource SET busi_group_ids = "[6]" WHERE id = 1;   -- VM-1 → YJ
-- ES-1 保持 NULL = 仅 admin
```

列定义与 `models/migrate/migrate.go` 的 `Datasource.BusiGroupIds` 逐字一致，
新版启动时 `AutoMigrate` 认为列已存在，是 no-op。

**授权依据**：当前 371 个监控实例全部由 `yjcollect2.13-10.185.2.13` 采集，
该机归 `YJ`（id=6），所以 VM-1 里的数据都属于 YJ。将来按区域拆 VM 时，
每个新数据源关联对应区域组；总部汇聚 VM 留 NULL 即自动私有。

### 变更后验证

```
Field           Type            Null  Default
busi_group_ids  varchar(1024)   YES   NULL

id  name  plugin_type    busi_group_ids
 1  VM-1  prometheus     [6]
 2  ES-1  elasticsearch  (NULL = 仅 admin)
```

现网未受影响：`count(up)` = 61，告警引擎心跳正常（00:35:26），
`docker logs o9e` 中涉及新列的错误 **0 条**。

### 回滚方法

```sql
ALTER TABLE datasource DROP COLUMN busi_group_ids;
```

注意：回滚列之后必须同时回滚代码，否则新版 `AutoMigrate` 会再把列建回来（全 NULL），
反而造成区域用户全部查不到指标。

### 遗留项

**代码部署后需验证**（临时账号法，见前文）：

| 检查项 | test-yj | test-bj |
|---|---|---|
| `POST /datasource/list` | 仅 VM-1 | 空 |
| `GET /proxy/1/api/v1/query?query=count(up)` | 200 | **403**（此前 200/61） |
| `GET /proxy/2/*`（ES-1） | 403 | 403 |
| `GET /cfgsync/instances` | 371 | **0**（此前两者都是 371） |

回归项：admin 的看板、即时查询、22 条告警规则求值正常；`count(up)` 在 admin 下仍为 61。

**一个待观察点**：`busi_group_ids` 为 NULL 时 GORM 的 json serializer 走
「dbValue 为 nil → 零值」分支，是安全的；但若有任何路径写入空字符串 `''`，
`json.Unmarshal([]byte(""))` 会报错。`models/` 下已有 7 处同样的 `serializer:json`
用法在生产跑着（`alert_rule.NotifyRuleIds` 等），风险很低，部署后留意日志即可。

---

## 2026-08-28　数据源授权 + cfgsync 隔离部署验证

### 部署

n9e `feat/cfgsync-mvp` 推送触发 Jenkins 构建，容器于 `2026-08-28T00:58:18Z` 起新镜像。
`AutoMigrate` 对 `busi_group_ids` 无报错（列已由前一条迁移建好，是 no-op），
列值保持 `VM-1 → [6]`、`ES-1 → NULL`。

### 验证（临时账号 test-yj / test-bj，测后已删除，残留检查 0）

| 检查项 | test-yj (YJ 组) | test-bj (BJ 组) |
|---|---|---|
| `POST /datasource/list` | `["VM-1"]` | `[]` |
| `GET /datasource/brief` | `["VM-1"]` | `[]` |
| `GET /proxy/1` (VM-1) | **200** | **403** |
| `GET /proxy/2` (ES-1) | **403** | **403** |
| `POST /query-instant-batch` ds=2 | **403** | **403** |
| `GET /cfgsync/instances` | 371 | **0** |
| `GET /targets` | 11 台 | 1 台 |
| `GET /alert-cur-events/list` | 55 条 | 0 条 |
| `GET /busi-groups` | `["YJ"]` | `["BJ"]` |

对比改造前：`test-bj` 的 `proxy/1 count(up)` 从 **200/61** 变为 **403**，
`cfgsync/instances` 从 **371** 变为 **0**，`datasource/list` 从全部可见变为空。

`test-yj` 能查 VM-1 但查不了 ES-1（后者 NULL = 仅 admin），
说明授权是**按数据源逐个生效**的，不是"有权限就全放开"。

### 回归

```
告警引擎心跳     三行均刷新至 09:00:21
指标写入新鲜度   0.32 秒
当前告警         57 条,全部 group_id=6
```

### 过程中发现并修复:告警规则缓存陈旧

部署后一度出现「规则在 group 6,但事件的 group_id 是 2」的不一致。按时间切分后清楚：

```
事件组 6   49 条   最新 09:01:05   ← 重启后新产生,正确
事件组 2    6 条   最新 08:57:45   ← 重启前残留
```

**根因**：2026-08-27 那次直接 `UPDATE alert_rule SET group_id` 改库时**没有同时
更新 `update_at`**。告警规则缓存和数据源缓存一样有 stat 门（count + max(update_at)），
运行中的引擎因此一直用着 `group_id=2` 的旧规则，新产生的事件继续打成 2。
本次部署重启后缓存重载，事件立刻转为 6。

已把残留的 6 条同步过来，现在 57 条全部在 group 6。

**这是一条通用教训**：n9e 的 memsto 缓存普遍用「count + max(update_at)」判断是否重载，
**任何绕过 API 直接改库的操作，都必须同时 touch 该表的 `update_at`，否则改动要等到
下次重启才生效**。数据源授权当初选 JSON 列而不是关联表，正是为了规避这一点；
告警规则这次踩到了。

后续所有直接改库的运维操作，SQL 里都应带上：

```sql
UPDATE alert_rule SET group_id = ?, update_at = UNIX_TIMESTAMP() WHERE ...;
```

### 遗留项

- **前端「授权业务组」字段尚未人工验证** —— 后端行为已确认，但管理员在数据源
  编辑页能否正常选择和保存，需要在界面上实际点一遍。
- `busi_group_ids` 为 NULL 走 GORM json serializer 的零值分支，已在生产验证无异常。

---

## 2026-08-28　大屏 / 看板 / 告警详情 / 业务服务隔离部署验证

### 部署

```
镜像       fuqiangleon/o9e:latest  c066c3c47e77
容器启动   2026-08-28 17:19:10
代码       feat/cfgsync-mvp @ 2418f870（4 个 commit：0066bc4a / 7c5d9961 / abdc0b41 / 2418f870）
```

**部署确认踩了个坑**：第一次检查时容器还是 16 小时前的镜像（`e0a53cdae773`，
启动于 00:58），行为侧 `/event-notify-records/1` 未登录仍返回 200。
**判断代码是否真上线，看容器启动时间比看 commit 时间可靠** ——
推送成功不等于部署完成。重新部署后 `c066c3c47e77` 才带上本批改动。

### 验证方法

沿用临时账号法，这次建三个（测后全删，残留检查 0）：

| 账号 | 角色 | 用户组 | 对应业务组 |
|---|---|---|---|
| `test-bj` | Standard | BJ(2) | BJ(4)，含 1 台机器 |
| `test-yj` | Standard | YJ(4) | YJ(6)，含 11 台机器 |
| `test-adm` | **Admin** | — | 全部（用于回归对照） |

密码同上次 `TestBJ@2026tmp`，salt 未变（`856bd2e1…`），hash 沿用
`e40c48e00c2e1a94a92715e08218d6dd`。

> 建 `test-adm` 而不是登录 `admin`，是为了不碰生产管理员口令；
> 回归对照必须有 admin 视角，否则只能证明"看得少了"，证明不了"该看的还在"。

### 结果 1：大屏收敛

`GET /screen/busi-group-status`

| | 改动前 | 现在 |
|---|---|---|
| test-bj | 7 个业务组（含 BJ/TJ/YJ/ZJ 全部） | **1 个（BJ）** |
| test-yj | 7 个 | **1 个（YJ）** |
| test-adm | 7 个 | 6 个（全部，正确） |

`GET /screen/overview`

| 指标 | test-bj | test-yj | test-adm |
|---|---|---|---|
| 机器 total | 1 | 11 | **13** |
| 告警 p1 | 0 | 53 | 53 |
| 告警 rule_total | 0 | 21 | **22** |
| 数据源 total | 0 | 1 | **2** |
| 业务组 total | 1 | 1 | **6** |
| 看板 total / public | 0 / 10 | 0 / 10 | **19** / 10 |
| **用户 total** | **0** | **0** | **5** |
| **event_pipeline** | **全 0** | **全 0** | 全 0（表本就空） |
| no_busi_group | 0 | 0 | 0 |

用户 / 用户组 / 角色 / 管道 / 通知这几项对非 admin 直接返回 0 ——
`users`、`event_pipeline`、`notification_record` 三张表**没有任何业务组维度**，
过滤不了，只能整块隐藏。admin 侧数值完整，说明没误伤全局视图。

### 结果 2：看板批量读

`GET /boards?bids=`（board 10~23 属 Default Busi Group 且 `public=0`，
board 1~13 属"资源清单"且 `public=1`）

| 请求 | test-bj | test-yj | test-adm |
|---|---|---|---|
| `bids=22,23,17`（别组 private） | **0**（原 3 个） | **0** | 3 |
| `bids=1,2`（public） | 2 | 2 | 2 |

public 看板仍可读 —— 确认没有过度收紧。

### 结果 3：三个原本裸奔的路由

事件 171805 属 group 6(YJ)；规则 3 属 group 6，规则 1 属 group 2(资源清单)。

| 端点 | 无 token | test-bj | test-yj | test-adm |
|---|---|---|---|---|
| `/event-notify-records/171805` | **401**（原 200） | **403** | 200 | 200 |
| `/alert-eval-detail/3` (group 6) | 401 | **403** | 200 | 200 |
| `/alert-eval-detail/1` (group 2) | 401 | **403** | **403** | 200 |
| `/event-detail/<32位hex>` | **401** | 500* | 500* | 500* |

\* 500 是 hash 不存在导致 `getEventLogs` 报错，属原有行为，非本次引入。
该接口按设计只要求登录、不做业务组判定（按 hash 查日志拿不到事件 id）。

顺带确认上游原有的两个（`AnonymousAccess.AlertDetail=false` 后生效）：

| `/alert-cur-event/171805` | 401 | **403** | 200 | 200 |
| `/alert-his-event/146976` | 401 | **403** | **403** | 200 |

> 排查中一度以为 `/alert-cur-events/171805`（复数）无鉴权全返回 200，
> 实际是**路径写错**落到了前端 SPA fallback，返回的是 HTML。
> 真实路由是单数 `/alert-cur-event/:eid`。测 API 时若拿到 HTML，先怀疑路径。

### 结果 4：新机器自动进「待分配」组（唯一改了写路径的改动）

**触发路径要点**：`GetHeartbeatFromMetric` 默认 false（现场未配置），
所以**推指标不会注册机器**，最初用 `/opentsdb/put` 探测毫无反应。
真实注册路径是 `POST /v1/n9e/heartbeat`（categraf agent 心跳），
它调 `identSet.MSet` → `UpdateTargets` → `BindTargetsToUnassigned`。

用一台假机器实测：

```bash
curl -X POST http://127.0.0.1:17000/v1/n9e/heartbeat -H 'Content-Type: application/json' \
  -d '{"hostname":"TEST-UNASSIGNED-PROBE","host_ip":"10.99.99.254","unixtime":<ms>}'
```

注册前基线：无 `_待分配` 业务组，未归组机器 **0** 台。

心跳后 6 秒：

```
busi_group          id=8  name=_待分配  create_by=system      ← 自动创建
target              TEST-UNASSIGNED-PROBE                     ← 注册成功
target_busi_group   TEST-UNASSIGNED-PROBE → 8                 ← 自动归组
busi_group_member   业务组 8 关联用户组数 = 0                 ← 只有 admin 可见
```

可见性：

| | test-bj | test-yj | test-adm |
|---|---|---|---|
| `GET /targets` total | 1 | 11 | **14**（13+探针） |
| 列表含 PROBE | 否 | 否 | **是** |

探针机器测后已删除（`target` + `target_busi_group` 各 1 行），
**`_待分配` 业务组 id=8 保留** —— 这是正常产物，后续新机器都会落进来。

### 结果 5：业务服务（biz_systems）

表原为空，造两条样本验证（测后已删）：`probe-yj`(group 6)、`probe-orphan`(group 0)。

`group_id` 列迁移成功：`bigint NOT NULL DEFAULT 0`，带索引。

| 操作 | test-bj | test-yj | test-adm |
|---|---|---|---|
| `GET /biz-systems` | `[]` | `[probe-yj]` | `[probe-yj, probe-orphan]` |
| `PUT /biz-systems/1`（group 6） | **403** | 200 | 200 |
| `PUT /biz-systems/2`（group 0，未归组） | **403** | **403** | 200 |
| `POST` 不带 group_id | — | **400** `group_id is required` | — |
| `POST` 到别人组（group_id=4） | — | **403** | — |

未归组（`group_id=0`）只有 admin 可见可改 —— 与数据源同语义，
与 target 的「未归组对所有人可见」**相反**，这是有意的。

### 回归（确认没改坏）

| 检查 | 结果 |
|---|---|
| 数据源列表 | bj `[]` / yj `[VM-1]` / admin `[ES-1, VM-1]` |
| `/proxy/1` `count(up)` | bj **403** / yj 200 值 61 / admin 200 值 61 |
| `/cfgsync/instances` | bj 0 / yj 371 / admin 371 |
| 告警引擎心跳 | 三行均刷新至 19:15:25 |
| 当前告警 | 57 条，全部 group_id=6 |
| 指标写入新鲜度 | 0.20 秒 |

### 回滚方法

回滚镜像到 `e0a53cdae773` 即可（本批无数据库结构变更之外的破坏性操作）。
`biz_systems.group_id` 列保留无害（默认 0）；`_待分配` 业务组删掉即可，
删后新机器退回"未归组 = 对所有登录用户可见"的旧行为。

### 遗留项

- **前端「授权业务组」字段仍未人工验证** —— 后端已两轮确认，界面未点过。
  这是唯一一个跨了两次部署都没消掉的遗留项。
- `_待分配` 组目前只在有新机器时才被创建（惰性）。已建出 id=8，后续不再触发建组逻辑。
- 大屏的用户/管道/通知三项对非 admin 直接归零，是**隐藏**而非过滤。
  若将来区域需要看自己的通知记录，得先给 `notification_record` 加业务组维度。

---

## 2026-08-28　cfgsync 绑定权限补测

### 背景

上一轮部署验证只测了 `/cfgsync/instances` 的列表过滤，**主机下拉和绑定接口没单独验**。
这两个是「区域用户绑定时只能看到自己的 host」的直接实现，补测。

临时账号同前（`test-bj` / `test-yj` / `test-adm`），测后已删，残留检查 0。

### 基线

| 业务组 | 机器 | 其中 cfgsync 采集机 |
|---|---|---|
| BJ(4) | 1 台 `YJ-IMC-1` | **0**（该机不是采集机） |
| YJ(6) | 11 台 | 8 台在 `cfgsync_host_token` |

绑定分布：`yjcollect2.13` 370 条、`COSLOS-147` 1 条、`ecs-wlxxjk…215` 1 条，共 372。

### 结果：主机下拉

`GET /cfgsync/hosts`

| test-bj | test-yj | test-adm |
|---|---|---|
| **0 台** | 8 台 | 8 台 |

test-bj 为空是正确的 —— BJ 组唯一那台机器不是采集机。

### 结果：越权绑定/解绑

test-bj 打 YJ 的采集机 `yjcollect2.13-10.185.2.13`、实例 3(`docker-hub`)：

```
POST   /cfgsync/bindings → 403  无权访问采集机 yjcollect2.13-10.185.2.13
DELETE /cfgsync/bindings → 403  无权访问采集机 yjcollect2.13-10.185.2.13
```

`cfgsyncCheckBindScope` 是**双向**校验（主机可见 + 实例有权）。少任何一边都是洞：
只校验主机 → 能把别区域的实例绑到自己机器上读它的配置（含 secret_refs）；
只校验实例 → 能把自己的实例绑到别区域采集机上污染对方采集配置。

### 结果：越权读

| 端点 | bj | yj | admin |
|---|---|---|---|
| `/cfgsync/bindings/host/<YJ采集机>` | **403** | 200 | 200 |
| `/cfgsync/bindings/instance/3` | **403** | 200 | 200 |
| `/cfgsync/instances/3` | **403** | 200 | 200 |
| `/cfgsync/host-state/<YJ采集机>` | **403** | 200 | 200 |
| `/cfgsync/preview/host/<YJ采集机>` | **403** | 200 | 200 |
| `/cfgsync/main-config/categraf` | **403** | **403** | 200 |
| `/cfgsync/secrets` | **403** | **403** | 200 |
| `/cfgsync/host-states`（列表） | 200 / **0 条** | 200 / 8 条 | 200 / 8 条 |
| `/cfgsync/instances`（列表） | 200 / **0 条** | 200 / 371 条 | 200 / 371 条 |

列表类接口返回 200 但内容为空，详情类直接 403 —— 符合设计。

### 过程中的操作失误：误建空的主配置模板

测 `PUT /cfgsync/main-config/categraf` 时，为了凑齐三列对照，**对 admin 也发了空 body 的
PUT**。这是不该做的 —— 写接口的 admin 成功路径不属于权限验证范围。

结果在 `cfgsync_main_config_template` 建出一行 `agent_type=categraf, content=''`。

**实际影响为零**，两个独立原因：

1. 该行 `create_at == update_at == 20:48:28`（即操作时刻）、`revision=1` ——
   是**新建**而非覆盖，表原本 0 行，没有内容被破坏。
2. `bundle.go:112` 注释明确：**主配置 config.toml 尚未接入下发链路**（留 Phase 2.5）。
   全仓库只有 router 的 GET/PUT 引用该表，bundle 生成不读它。托管机上的
   `/run/categraf/conf/config.toml` 是 install.sh 放的静态文件，与该表无关。

已 `DELETE FROM cfgsync_main_config_template WHERE update_by='test-adm'`，表回到 0 行。
复核：绑定总数仍 372、无孤儿成员、无残留账号。

### 由此暴露的一个真实风险（已修）

`PUT /main-config/:agent_type` **不校验 content 非空**，空 body 会静默写入空模板。
现在无害，但 **Phase 2.5 把主配置接进下发链路之后，这一个请求会把所有 categraf 的
主配置清空**，且该表只存最新版（`agent_type` 唯一键）、无历史，**回滚无源**。

修法：保存前用渲染器现成的 `render.Compile()` 编译一遍（`router_cfgsync.go`
`cfgsyncMainConfigPut`，`ginx.BindJSON` 之后）。不自己写校验，是为了让保存时的判据和
渲染时**完全一致**，不会出现"存得进去、下发时才炸"。一次挡掉三类：

| 输入 | 结果 |
|---|---|
| 空内容 | 400 `render.tmpl 内容为空` |
| 模板语法错（未闭合引号等） | 400 `template: ...: unterminated quoted string` |
| 沙箱白名单外的函数 | 400 `function "xxx" not defined` |
| 正常 toml / 带 `{{ .ident }}` 的 toml | 通过 |

未做**历史版本表**：那是跟 Phase 2.5 下发接入一起设计更合适的功能，现在单独加会
先有一张没人读的表。

### 测试方法的教训

**测写接口时，只测「应当被拒」的路径，不测 admin 的成功路径。**
成功路径会真的改生产数据，而权限验证根本不需要它 —— 403 与否才是被测对象。
本次是空 body 撞上"不存在就创建"的逻辑，恰好落在无害的表上，是运气不是设计。

---

## 2026-08-28　机器归属清理 + 指标层区域隔离方案确定

### 清理：YJ-IMC-1 / YJ-IMC-2 移回 YJ 组

`target_busi_group.update_at` 显示这两条绑定建于 **2026-08-27 20:58:06**，与 YJ-IMC-3
（同一秒、归 YJ）是同一批操作 —— 即隔离改造当天为了验证「BJ 用户只看得到 BJ 机器」
而人为把三台同批机器（10.185.2.1/2/3，windows，同 agent 版本）拆到三个组。
不是真实业务归属。

```sql
update target_busi_group set group_id=6, update_at=unix_timestamp()
where target_ident in ('YJ-IMC-1','YJ-IMC-2') and group_id in (4,5);
-- 回滚：group_id 分别改回 4 / 5
```

改后各组机器数：YJ 13、BJ/TJ/ZJ/资源清单/Default/_待分配 均 0。

告警影响为零：n9e 的 `alert_rule.group_id` 是「规则归属哪个业务组」，目标由 PromQL
决定，与机器归属无关。

**顺带发现**：VM 里还有 `TEST-UNASSIGNED-PROBE` 的序列（8/27 测 `_待分配` 自动归组
用的探针）。target 行已删，时序数据等 retention 自然过期，不处理。

### 由此暴露的问题：两层隔离的粒度不一致

隔离实际上是两套独立过滤：

| 层 | 依据 | 结果 |
|---|---|---|
| 资源列表层 | `target_busi_group` | BJ 用户能看到归在 BJ 组的机器 |
| 指标数据层 | `datasource.busi_group_ids` | VM-1 只授权 `[6]`(YJ)，BJ 用户查它 403 |

清理前的 `YJ-IMC-1` 就是活样本：BJ 用户**看得见机器、所有图都是空的**。

更根本的是 **VM-1 是全量库，数据源授权粒度只到「整个数据源」** ——
授权给 YJ 等于 YJ 能查全平台指标。今天恰好无害（3 台采集机全在 YJ，库里 100% 是
YJ 数据，「YJ 看全部」== 「YJ 看 YJ」），**但接入第二个区域的那一刻就破**。

### 方案：categraf 打 region 标签 + 查询侧注入

> ⚠️ **本节的「方案」已于 2026-08-30 作废，别照着做。**
> region 标签这条路在上线前预检里被判定不划算（要改 13 台采集机跨两套部署方式、
> 序列 identity 全变、**区域用户永久看不到切换点之前的历史**、漏配一台静默丢数据），
> 已改为 **按用户可见的 ident 集合注入**：`MyBusiGroupIds` → `target_busi_group`
> → ident 列表 → `ident=~"a|b|…"`，采集侧零改动。见本文件 2026-08-30 条目第一节。
>
> **下面「调研确认的三个事实」仍然有效**（100% 数据经过 categraf、`area` 标签不可用、
> 注入必须用 metricsql 而非 promql parser），只有「设计」往下的部分作废。
>
> 另有一处语义**反转**了：本节设计的是「先剔掉用户写的 region filter 再注入」，
> 搬到 ident 上必须改成**纯追加**——用户写 `up{ident="host-a"}` 想看一台机器，
> 剔掉后会被放大成他名下的全部机器，那是错误结果，不是泄露。

调研确认的三个事实：

1. **VM 里 100% 数据都经过 categraf** —— deepflow 指标在 ClickHouse 不在 VM
   （`{auto_service_id!=""}` 空结果）；k8s 联邦指标带 `ident=COSLOS-147`，
   走的是 categraf 的 prometheus 插件。**没有绕过 global labels 的旁路。**
2. **现成的 `area` 标签不能用** —— 只覆盖 20 个 `snmp_*` 指标（网络设备），
   值域是 泉州/燕郊/舟山，与业务组不对应。`agent_host` 同样只在 snmp 上。
3. n9e 已依赖 `prometheus/promql/parser` 和 `VictoriaMetrics/metricsql`
   （`pkg/promql/parser.go`），但现有代码只**读** selector，没有改写先例。
   后端是 VM，注入应该用 `metricsql`，否则用户手写的 MetricsQL 扩展语法会解析失败。

设计：

- **采集侧**：categraf `[global.labels]` 加 `region = "YJ"`。
  短期手工改 3 台采集机；长期走 cfgsync 主配置模板 `region = "{{ .region }}"`，
  渲染时按 host 所属业务组注入 —— 这正是主配置模板存在的意义，Phase 2.5 接上即自动。
- **存储**：`busi_group` 加 `region varchar(64)` 可空。区域组填 YJ/BJ/TJ/ZJ，
  用途组（`资源清单` / `_待分配`）留空。**不直接用业务组名** —— 组名可改可增，
  而 region 一旦写进时序库就不可改，两者生命周期不同必须解耦。
- **查询侧**：解析 → 遍历 AST 给每个 selector 追加 `region=~"YJ|BJ"` → 重新序列化。
  admin 不注入；用户 region 集合为空直接拒。
- **历史数据**：接受断层。改造前的数据区域用户查不到，等 retention 过期。
  不开 `region=~"YJ|"` 的空值后门 —— 那是个会持续到 retention 结束的真洞。
  代价仅为 YJ 用户看不到改造前的历史，admin 不受影响。

> **更正（08-30）**：最后这条**做了相反的决定，必须知道。**
> ident 方案下无 ident 的序列（DeepFlow 全部如此）注入后会整体消失，
> 所以加了 `Center.RegionIsolation.AllowIdentlessSeries`，开启时往 ident 集合
> 追加一个空串，拼出 `ident=~"host-a|"` —— **正是这里说的空值后门**。
> 区别在于：region 版开它是为了保历史（洞会持续到 retention 结束），
> ident 版开它是为了保 DeepFlow 页面（现场必须开，否则那些页面对区域用户全空）。
> 它是**全放行**不是按区域放行，**接入第二个区域前必须改回 false**。
> 「历史断层」这条代价本身则已消失——ident 方案不改数据，历史照常可见。

**易漏点**：`dsProxy` 是通用代理，还转发 `/api/v1/label/*/values`、`/api/v1/series`、
`/api/v1/labels`。这些必须同样注入 `match[]`，否则区域用户能直接枚举出别的区域的
机器名 —— 漏了等于前面全白做。

---

## 2026-08-30　跨模块业务组隔离审计 + 指标层机制改为 ident 注入

### 一、更正 8/28 的指标层方案：region 标签 → ident 集合注入

**8/28 记的 region 方案已废弃**，不要照那条执行。上线前把代价逐条摊开后判定不划算：

- 要逐台改 13 台采集机（8 台走 cfgsync + 3 台 windows 手工 + 2 台已死），跨两套部署方式
- 加 global label 会改变**所有**时间序列的 identity，VM 当成全新序列：
  存储短期近似翻倍、所有 `rate()` 在切换点断一次
- 开关打开后区域用户**永久看不到切换点之前的历史**
- 漏配一台 = 那台的指标对区域用户直接消失，且不报错

改成 `MyBusiGroupIds` → `target_busi_group` → 该用户可见的机器 ident 列表 →
注入 `ident=~"host-a|host-b|…"`。上面四条代价全部归零：数据侧零改动、零序列变更、
历史可见、无漏配面。且与资源列表层用的是**同一张表**，不会再出现 8/28 记的
「看得见机器、图是空的」。

两处语义反转，与 region 版不同，别搞混：

1. **纯追加，不剔用户自写的 filter。** region 版是「先剔掉用户写的 region filter
   再注入」。搬到 ident 上必须改掉：用户写 `up{ident="host-a"}` 想看一台机器，
   剔掉后会被放大成他名下的**全部**机器 —— 那是错误结果，不是泄露。
   纯追加后两个 filter 天然 AND 取交集。
2. **`AllowIdentlessSeries` 是给 DeepFlow 留的临时门。** DeepFlow 的序列不带 ident，
   注入后对区域用户全部消失。该开关往 ident 集合里追加一个空串，拼出
   `ident=~"host-a|"`，PromQL 里标签缺失 == 标签值为空串，于是无 ident 的序列被放行。
   这是**全放行**不是按区域放行，**接第二个区域前必须改回 false**。

代价是粒度天花板：**`ident` 是采集者不是被监控资源**，SNMP / k8s 联邦 / 代理采集
出来的序列全部塌到那台采集机的 ident 上。部署约束因此变成一条：
**每个区域用自己的采集机，沿组织边界最细粒度拆。**

配置项名 `Center.RegionIsolation` 与文件名 `router_region.go` 故意保留 —— 对外的
功能名还是「区域隔离」，且改名会让现场 config.toml 里已有的配置段**静默失效**
（TOML 反序列化不认的段直接丢，不报错）。

### 二、跨模块越权审计与修复

审计范围是业务组维度的全部资源：告警规则、记录规则、屏蔽、订阅、看板、自愈模板、
机器、cfgsync。两批修复**均已提交，尚未 push，因此尚未部署、行为验证一次未跑**。

反复出现的是同两个缺陷模式：

1. 列表 / 详情端点漏挂 `bgro()`
2. **`bgrw()` 只锁 URL 上的 `:id`，从不校验 body** —— 任何「路由 `:id` + body `ids[]`」
   的端点都可绕过：在自己有权限的组下塞一个别组的 id 即可

`5504860d` 补的六处读写：`/target/list` 追加业务组范围（5 条前端路径在用，
是功能缺口不只是 API 洞）、`targetDel` 补 ident 校验、三条 `/busi-group/:id/` 路由
补 `bgro()`/`bgrw()`、告警规则与记录规则与订阅的详情按记录自身 `group_id` 判权。

`0d8b3b5f` 按 `idsForm`（body 带 `ids[]`）模式全量扫了 19 处，补完剩余的：

| 端点 | 问题 |
|---|---|
| `POST /alert-cur-events/card/details` | **本轮最严重**。路由上只有 `auth()`、连 `user()` 都没有，body 给一批 event id 就返回完整事件（tags / annotations / 规则名）。event id 自增可枚举。同组的 `/card` 列表接口本就有 `GetBusinessGroupIds` 收窄，只有它漏了 |
| `GET /trace-logs/:traceid` | 与 `eventDetailPage` 同类页面却无任何兜底 |
| `POST /busi-groups/alert-rules/clones` | 只校验目标组，克隆别组规则即可读其数据源与查询语句 |
| `alertMuteDel` / `alertSubscribeDel` | 删除不带 bgid 过滤 |
| `alertMutePutFields` / `alertRulePutFields` / `recordingRulePutFields` | 批量改字段不校验归属 |
| `alertSubscribePut` | 拿 body 里的 group_id 判权（调用方可控） |
| `taskTplGet/Put/Del/BindTags/UnbindTags` | 五处均不校验归属 |
| `GET /busi-group/:id/alert-mute/:amid` | 缺 nil 检查，500 而非 404 |
| `PUT /recording-rule/:rrid` | 写操作挂在读权限点 `/recording-rules` 上 |

新增 `bgidMatchCheck` 统一这类端点的判据（记录的 `group_id` 必须等于 URL 的 `:id`）。
判据取「必须相等」而非「有权限即可」，与 `AlertRuleDels` 里既有的
`param(busiGroupId) for protect` 口径一致；前端批量操作本就要先选中具体业务组，
收严不影响正常路径。

model 层 `AlertMuteDel` / `AlertSubscribeDel` 加可选 `bgid` 参数，照 `AlertRuleDels`
的现成签名，两者各只有一个调用方，无波及面。

**扫描结论**：端点级遗漏基本清了，剩下的是设计层面的缺口（见第四节）。
`alert/` 与 `pushgw/` 两个目录未扫 —— 它们是后台任务、没有用户上下文，
理论上不属于「用户越权」范畴，但该假设未验证。

### 三、现场核实的事实（只读查询）

```sql
select id,name,plugin_type,busi_group_ids from datasource;
select operation from role_operation where role_name='Standard' and operation like '%alert-rules%';
select id,name from busi_group;  select id,group_id,name,public from board;
```

- **数据源只有两个**：`VM-1`(prometheus，授权 `[6]`=YJ)、`ES-1`(elasticsearch，
  `busi_group_ids` 为 **NULL**)。**没有 Jaeger / VictoriaLogs 数据源。**
- `CanAccessDatasource` 里 `len(BusiGroupIds)==0 → return false`，
  即**空授权是代码强制拒绝**，不是靠配置习惯。ES-1 当前对所有非 admin 是 403。
  ES 的真实风险因此不是「现在敞开」，而是「哪天给它授权了某个业务组，
  那个组就能看 ES 全量」—— ES 没有查询注入这一层。
- **Standard 角色持有 `/alert-rules/add`、`/alert-rules/put`、`/alert-rules/del`。**
  区域用户能自建告警规则。这使第四节第一条从理论缺口变成可达路径。
- 业务组 7 个：`_待分配`(8)、BJ(4)、TJ(5)、YJ(6)、ZJ(7)、资源清单(2)、
  Default Busi Group(1)。
- 看板 20 个。组 2「资源清单」下 10 个 `public=1`，全是通用模板
  （主机 / MySQL / Oracle / Redis / Docker / 网络设备 / 机房动环等），
  **泄露面是「有哪些监控模板」，不含业务数据** —— 数据走 VM-1，只授权组 6。
  组 1 下 11 个 `public=0`。

### 四、已知缺口与处理决策

| 缺口 | 今天可利用 | 决策 |
|---|---|---|
| **告警规则的 PromQL 不注入**。求值在后台、无用户上下文，`isolationScope` 完全不参与。区域用户可建规则查别区域指标，从告警内容把数据读出来 | **是**（Standard 有 add/put/del） | **待定，见下** |
| `AllowIdentlessSeries=true` 是全放行不是按区域放行 | 否（单区域） | 接第二区域前必须改 false，写进上线清单 |
| `ident` 是采集者不是被监控资源 | 否 | 靠部署约束缓解：每区域独立采集机 |
| ES 无查询级隔离 | 否（空授权=拒绝） | 加启动守卫：非 prometheus 数据源被授权业务组时打 WARNING |
| public 看板绕过业务组 | 是，但泄露面是通用模板 | 不改代码。组 2 已盘点，10 个模板看板确认可公开 |
| 跨区域业务组是可见性通道（用户加进两个区域的组即可同时看两边） | 是 | 功能不是漏洞，文档化 |
| 注入是改写查询不是物理隔离，VM 里仍是全量库 | — | 接受 |
| 重命名 `_待分配` 会静默建出重名组（自动归属按名字找） | 否 | 极低频运维事故，加 id 持久化不划算，接受 + 文档 |
| 未归组机器对区域用户可见（`/target/list` 与 `GET /targets` 均含未归组兜底） | 否（现场计数 0） | 保持现状。新机器由 `BindTargetsToUnassigned` 自动进 `_待分配`(admin-only)，「未归组」是该自动归属**失败**时的兜底异常态 |
| 接第二个 k8s 集群需 join key 加 cluster 前缀 | 否 | 越早做越便宜（画布越多越贵），属多集群议题不在本次范围 |
| `docker-hub` 实例名接第二区域时撞 `uk_instance_name` | 否 | 写进上线清单 |

**告警规则那条的两个选项**（需产品决策，未执行）：

- **A. 收权限** —— 把 `/alert-rules/{add,put,del}` 从 Standard 删掉只留 admin。
  一条 SQL、零代码、零回归。现场 22 条规则全由 admin 建，今天无人受影响。
  代价：区域用户不能自建告警规则。
- **B. 求值时注入** —— 在 `alert/eval/eval.go` 按 `rule.GroupId` 注入，复用现成的
  `pkg/promql/inject.go` 与 `IdentsByBusiGroupIds`。是正解（动态查，不像「保存时
  注入」那样随机器归属变化而过期），但求值点有 **4 处**（`eval.go` 315/441/648/1305）、
  是核心路径，且**有一个必须先定的语义**：业务组无机器时注入空集合会让规则恒不触发 ——
  现场规则 id=1 就在组 2（「资源清单」，非机器组），一注入即失效。

建议 A 现在做、B 等接第二区域且确实需要区域用户自建规则时再做：
用一条权限配置换掉一次核心路径改造，今天的收益完全相同。

### 五、待办

1. **5 个 commit 未 push**。push 会连带另一会话的 room-monitor 改动一起上生产，须先协调。
2. **行为验证一次未跑**。权限判断只有真实的非 admin 会话能测，代码还在本地。
   部署后建临时账号（Standard + 加入区域用户组）重跑 8/27 那张表，
   预期全部翻成 403 或空集；**只测「应当被拒」的路径，不测 admin 成功路径**；测后全删、残留检查 0。
   同时回归 admin 与区域用户的正常出数 —— `appendTargetBgScope` 改的是查询构造，值得实测。
3. `Center.RegionIsolation.Enable` 仍为 **false**，即**指标层隔离在生产上尚未生效**，
   今天真正起作用的只有资源列表层的业务组过滤。打开时现场需先设
   `AllowIdentlessSeries=true`，否则 DeepFlow 相关页面对区域用户全空。
4. 告警规则权限（第四节 A/B）待决策。
5. 测试账号 `alert` 与 admin 共享密码 hash，确认为测试账号，待删。

---

## 2026-08-31　隔离改造上线与部署核验

08-30 条目第五节的待办 1、2 在本次闭合。5 个 commit 已 push，Jenkins 构建镜像
（`fuqiangleon/o9e:latest`，08-30 23:41）、08-31 14:00 重建容器完成部署。

**push 前核实：这 5 个 commit 不含 room-monitor 文件**，无需跨会话协调。
08-30 待办 1 写的「会连带另一会话的改动」是凭记忆写的，不准确，以本条为准。

### 一、部署核验（只读，未改任何配置）

| 检查项 | 结果 | 判据 |
|---|---|---|
| 容器健康 | o9e / o9e-nginx / o9e-topo-studio 全部 Up，o9e `healthy` | `docker ps` |
| 版本已换 | 启动日志出现 `center/center.go:67` 的 `metric isolation is DISABLED` WARNING | 该行是本次改动新增，旧版本不会打 |
| **判权收严无误伤** | **403 = 0**（1 小时真实流量，417 个 200） | `docker logs o9e-nginx` 状态码分布 |
| 无崩溃 | **panic = 0**，`forbidden` 计数 0 | `docker logs o9e` |
| `RegionIsolation.Enable` | false，符合预期 | 上述 WARNING |
| UI 功能验证 | **通过** | 人工点击：告警规则批量删除／批量改字段／克隆、屏蔽与订阅规则的编辑与批量删除、自愈脚本编辑与绑标签 |

**403 = 0 且 UI 点击全部正常，是本次最想要的结果。**`bgidMatchCheck` 的判据是
「必须等于 URL 的 `:id`」而非「有权限即可」，比原逻辑严，最大的风险就是挡到正常路径；
现在正反两侧都验证过了。

一个诊断教训：部署窗口期查容器状态会看到 `created`，那是 Jenkins 重建容器的
20 秒瞬时态，不是故障。**隔 30 秒复查再下结论。**

### 二、顺带定位的存量故障：31 个 502

502 全部是拓扑画布的 DeepFlow 查询（`flow_metrics.application_map.1m`），
打到 `proxy/1`，集中成批出现（22 个在 14:27、9 个在 15:05）。

**根因：**

```
VM-1 数据源 http.timeout = 10000ms   (10 秒)
该查询在 VM 上实测耗时              = 23.5 秒
→ ResponseHeaderTimeout 触发
→ router_proxy.go:225 的 ReverseProxy ErrorHandler
→ 502(body 仅 44 字节，且不写日志，所以 nginx 与 o9e 两侧日志都查不到成因)
```

排除过程逐环收窄：nginx 无 `[error]` 行（不是 nginx→upstream 失败）→ o9e 无 panic
（不是本次改动）→ 从 o9e 容器内直连 `http://victoriametrics:8428` 跑同一条查询，
**返回 200、9937 字节、23.5 秒**（查询本身是对的，只是慢）。

**与本次部署无关，是存量性能问题。**

**更正 08-28 的一条事实认定：** 之前记「deepflow 指标在 ClickHouse 不在 VM」，
据此判断这批查询「打错了后端」。**错了。** `flow_metrics.application_map.1m` 的数据
确实在 VM 里，上面那条查询返回了真实结果（PostgreSQL / HTTP 协议、一批 `ip4_1` ClusterIP）。
08-28 那句结论的成立范围仅限当时用 `{auto_service_id!=""}` 探测的那组指标。

处置选项（均未执行）：

| | 做法 | 评价 |
|---|---|---|
| A | VM-1 timeout 10s → 60s | 一条 SQL 止血。但用户仍要干等 23 秒 |
| B | 前端降基数（缩窗口 / `topk` / 拆查询），改 `fe/src/services/deepflow.ts` | 治本 |
| C | VM 侧调优或加资源 | 最重，收益不确定 |

建议 A 止血 + B 跟进。

**与隔离的关联**：DeepFlow 序列**没有 `ident`**，打开 `RegionIsolation.Enable` 后
这些图会对区域用户直接变空 —— 这正是 `AllowIdentlessSeries` 存在的理由，
开关打开时必须同时设 true。

### 三、顺带核对的配置（与文档一致）

```
VM-1  plugin_type=prometheus  busi_group_ids=[6]     ← 授权给 YJ
ES-1  plugin_type=elasticsearch  busi_group_ids=NULL ← 仅 admin
```

### 四、待办（更新 08-30 第五节）

已闭合：待办 1（已 push）、待办 2 的 UI 正向验证部分。

仍未做：

1. ~~**B 类越权验证**~~ —— **09-01 已完成**，见下一条目。
2. ~~**告警规则权限 A/B 待决策**~~ —— **09-01 已选 A 并执行**，见下一条目。
3. `Center.RegionIsolation.Enable` 仍为 **false**，指标层隔离在生产上未生效。
4. 测试账号 `alert` 待删。
5. ES 防呆守卫未加：非 prometheus 数据源被授权给业务组时启动打 WARNING。
6. VM-1 timeout 止血未做（第二节 A）。

---

## 2026-09-01　B 类越权验证 + 告警规则权限收回

### 一、越权验证（临时账号 `test-bj-tmp`，Standard 角色 + 用户组 2「BJ」→ 业务组 4）

方法沿用 8/27：**只测「应当被拒」的路径，不测 admin 的成功路径**；写路径把字段设成
**当前值**，即使拦截失效数据也不变。测后全删。

**读路径（目标组 6 = YJ，账号无权）**

| 请求 | 结果 | 判定 |
|---|---|---|
| `GET targets?gids=6` | 403 | ✅ `bgroCheck` |
| `GET busi-group/6/alert-rules` | 403 | ✅ `bgrw` |
| `GET busi-group/6` | 403 | ✅ |
| `GET cfgsync/instances?gids=6` | 200 `[]` | ✅ 过滤语义（不是判权端点） |
| `GET cfgsync/hosts?gids=6` | 200 `[]` | ✅ 同上 |
| `POST proxy/1`（VM-1，授权给 [6]） | 403 | ✅ `CanAccessDatasource` |
| `POST proxy/2`（ES-1，`busi_group_ids` NULL） | 403 | ✅ 空授权 = 代码强制拒绝 |
| `GET boards?bids=10,11,12`（组 1，`public=0`） | 200 `[]` | ✅ 已过滤 |
| `GET board/10` | 403 | ✅ |
| **对照组（自己的组 4）** `GET targets?gids=4` | 200 `{"total":0}` | ✅ 没挡错人 |
| **对照组** `GET busi-group/4/alert-rules` | 200 `[]` | ✅ |

**告警事件（本次改造新补的判权点，重点验证）**

| 请求 | 结果 | 判定 |
|---|---|---|
| `POST alert-cur-events/card/details` `ids=[182487,182483]`（组 6） | **403** | ✅ 逐 group_id 判权生效 |
| `GET alert-cur-event/182487` | **403** | ✅ |
| `GET alert-cur-events/list`（不带 gids） | 200 `[]` | ✅ 默认收窄到自己的组 |

> ⚠️ **踩过的坑：第一轮用了已恢复消失的事件 id（182340/182358），拿到 `200 {"dat":[]}`。**
> 那不是「未拦截」，而是**记录不存在、判权循环根本没执行** —— 等于没测到。
> 同理 `GET alert-cur-event/182340` 的 **500** 也是记录缺失导致，不是缺陷。
> **教训：测事件类判权必须先 `SELECT` 确认 id 当前存在**（告警会自动恢复，
> id 的有效期只有几小时）。

**写路径（`bgidMatchCheck`，本次新增）**

| 请求 | 结果 | 判定 |
|---|---|---|
| `PUT busi-group/4/alert-rules/fields` `ids=[3]`（规则 3 在组 6） | **403** | ✅ `bgidMatchCheck` 挡住「借自己有权的壳改别人的记录」 |
| `PUT busi-group/6/alert-rules/fields` `ids=[3]` | 403 | ✅ `bgrw` 在更外层就挡了 |
| `DELETE busi-group/4/alert-rules` `ids=[3]` | **200** | ⚠️ 见下 |

**`DELETE` 返回 200 是上游的另一种防护形态，不是漏洞。**
`models.AlertRuleDels`（`models/alert_rule.go:1010`）的 SQL 自带
`WHERE id = ? AND group_id = ?`（handler 注释原文 "param(busiGroupId) for protect"），
跨组删除**删 0 行**，`Delete` 不报错所以返回 200。已核验规则 3 仍在、组 6 仍 21 条。

所以现在库里并存两种防护：**判权型返 403**（`bgidMatchCheck`，本次加的）与
**WHERE 兜底型返 200**（上游原生）。**不动上游逻辑** —— 数据是安全的，改成 403
需要先查再判，是把一层防护换成另一层，不划算。但要知道这个差异：
**看到 200 不等于操作生效**，判断写路径是否被挡必须查数据，不能只看状态码。

**清理与核验**

```
DELETE FROM user_group_member WHERE user_id=18;
DELETE FROM users WHERE id=18 AND username='test-bj-tmp';
```

残留 0；数据未被改动：`alert_rule` 22 条 / 组 6 21 条 / `busi_group` 7 / `target` 13，
与测试前基线一致。

### 二、告警规则权限：选 A，已执行

08-30 摊开的 A/B 二选一，选 **A：收回 Standard 角色的建/改/删规则权**。
B（保存时按 `group_id` 持久化注入 PromQL）语义上会卡住 —— 规则 id=1 属于组 2
「资源清单」，那不是机器组，注不出 ident 集合。

```sql
DELETE FROM role_operation
 WHERE role_name='Standard'
   AND operation IN ('/alert-rules/add','/alert-rules/del','/alert-rules/put');
```

收回后 Standard 剩 `/alert-rules`、`/alert-rules-built-in` 两条**只读**；Guest 6 条未动。

**影响面为零**：全站只有 2 个用户 —— `admin`（Admin 角色，不受 `role_operation` 约束）
和 `alert`（Standard，测试账号）。现场规则本就全部由 admin 建立。

**回滚**：把上面三行 `INSERT` 回去即可。

**这条堵的是**：区域用户建的规则在求值时没有用户上下文、会对**全量数据**求值 ——
指标层隔离管不到告警规则这条路径。收回建规则权后，该缺口从「敞着」变成
「只有 admin 能碰」，与 ES / Jaeger / VictoriaLogs 的兜底方式一致。

**代价**：区域用户从此不能自建告警规则，加规则要走 admin。接入第二个区域、
区域方要自治时这条会变成痛点，届时再做 B。

### 三、待办（更新 08-31 第四节）

1. ~~`Center.RegionIsolation.Enable` 仍为 **false**~~ —— **同日已打开**，见下一条目。
2. 测试账号 `alert` 待删。
3. ES 防呆守卫未加。
4. VM-1 timeout 止血未做（08-31 第二节 A）。

---

## 2026-09-01（晚）　指标层隔离正式开启 + 四个区域账号

### 〇、触发原因：BJ 组有机器了

白天还是「13 台全在 YJ」，晚上发现新注册的 `cosl-bqj-10.185.226.14` 已从
`_待分配` 分到了 **BJ 组**。现场从此是 **YJ 13 台 + BJ 1 台**，
「授权即全量」不再是理论风险 —— VM-1 只要授权给 BJ，BJ 就能查 YJ 的全部指标。

### 一、配置怎么上服务器：先手工同步，后恢复成 git

改配置时 `git fetch` 报
`Failed to connect to 127.0.0.1 port 8080: Connection refused`，
于是当场判断「cosl-6456 连不上 GitHub，只能手工同步」，走了备份 + 传 /tmp + diff + 覆盖。
**这个判断是错的**：服务器**能**走 git，正常流程仍是 push 后到服务器 pull。

真正的原因当天稍后查清了（见本条目末尾「代理脚本合并」）：出网靠 `~/.gitconfig` 里的
`http.proxy = http://127.0.0.1:8080`，而这个 8080 由**两个要手工前台运行的脚本**撑着，
终端一关就死。所以它既不是「永久不通」也不是「已恢复」，而是**取决于当时有没有人
开着那两个终端**。已合并成一个后台常驻脚本根治。

手工同步本身没做错（配置确实按预期上线了），保留下来作为代理挂掉时的应急手段。
**其中「覆盖前必须先 diff」这一条与代理无关，永远要做**：服务器上那个文件当时带着
**未提交的手工改动**（8/27 关 `AnonymousAccess`、加 `EventHistoryGroupView` 是直接在
服务器上改的，从没提交），直接 cp 会丢现场配置。本次 diff 结果是「只多了
RegionIsolation 段、零其它差异」，确认手工改动与 git 版本已等价，才敢覆盖。

```bash
# 应急路径（代理挂了时用）
ssh cosl-6456 'cp .../config.toml.tpl .../config.toml.tpl.bak.$(date +%Y%m%d)'
cat etc/o9e/config.toml.tpl | ssh cosl-6456 'cat > /tmp/config.toml.tpl.new'
ssh cosl-6456 'diff .../config.toml.tpl /tmp/config.toml.tpl.new'   # ← 关键，别直接 cp
ssh cosl-6456 'cp /tmp/config.toml.tpl.new .../config.toml.tpl'
# 重启：compose 服务名是 n9e，容器名才是 o9e，`restart o9e` 会报 no such service
ssh cosl-6456 'cd /home/kylin/o9e-deploy && docker compose restart n9e'
```

#### ⚠️ 收尾时踩的坑：`git checkout --` 恢复的是 HEAD，不是 origin/main

代理恢复后想把服务器交回 git 管理，跑了
`git checkout -- etc/o9e/config.toml.tpl && git pull origin main`。
前半句执行了，后半句**失败**：

```
error: cannot pull with rebase: You have unstaged changes.
```

（服务器配了 `pull.rebase`，`deepflow/.../server.yaml` 的手工改动挡住了 pull。）
结果停在半截状态 —— 而服务器 HEAD 当时还是旧的 `09a3c20`，
所以 checkout 把文件**打回了旧版本**：`RegionIsolation` 段没了，
更糟的是 `PromQuerier = true` 回来了，等于 8/27 关匿名访问的加固被撤销。

三条教训：

1. **`git checkout -- <file>` 恢复到 HEAD，不是 `origin/main`。**
   fetch 过不等于 HEAD 前进了。要按远端内容恢复得写
   `git checkout origin/main -- <file>`。
2. **`&&` 串起来的两条命令，前一条的破坏性不会因为后一条失败而回滚。**
   涉及生产配置文件时拆开跑、逐条看结果。
3. **容器行为正常 ≠ 磁盘配置正确。** bind mount 绑的是 inode，
   `git checkout` 是「换掉整个文件」（新 inode），
   所以容器内 `/app/etc/config.toml.tpl` 仍是被换掉前那份正确内容、隔离照常生效，
   磁盘上却已经是错的。**这种故障只在下次重启时才爆发，中间毫无征兆。**
   核验必须是 `diff <(docker exec o9e cat /app/etc/config.toml.tpl) etc/o9e/config.toml.tpl`，
   不能只看功能是否正常。

恢复过程：重新把正确内容写回磁盘 → stash `server.yaml` → `git pull origin main`
（HEAD 到 `c12be82`，文件内容与手工版一致）→ 处理 stash 冲突（见下）。
终态：HEAD 与 `origin/main` 同步，两个容器的运行配置与磁盘一致。

#### 顺带清掉的历史悬挂：`server.yaml` 的手工改动

`deepflow/common/config/deepflow-server/server.yaml` 那处未提交改动
（把 remote-write 出口手改成 `http://192.169.219.215:17000/prometheus/v1/write`）
在这次 pull 里撞上了上游改动 —— 上游把它改成了
`server.yaml.tmpl` + `render-config.sh`，`server.yaml` 进 `.gitignore` 变成生成物，
正是为了根治「手改被 git 打回」这个坑。

按上游意图解的：冲突取模板侧，现场值挪进 `deepflow/.env` 的 `N9E_REMOTE_WRITE`
（该键是上游新加的，现场 `.env` 建于 8/3 还没有），再跑 `./deepflow/render-config.sh`
生成 `server.yaml`。生成物与 deepflow-server 容器内正在用的配置**非注释内容完全一致**，
无需重启。

以后改 deepflow 的 n9e 出口：改 `.env` → 重跑 `render-config.sh` →
`docker compose up -d deepflow-server`，**别再手改 `server.yaml`**。

`initsql/d-cfgsync.sql`、`initsql/e-topo-studio.sql` 两个未跟踪文件**仍然悬着**，本次没碰。

### 二、开启的配置

`etc/o9e/config.toml.tpl` 新增（提交 `7ff717d`）：

```toml
[Center.RegionIsolation]
Enable = true
AllowIdentlessSeries = true
```

启动守卫按预期输出：

```
WARNING center/center.go:80 metric isolation: AllowIdentlessSeries is true,
series without an ident label (e.g. DeepFlow) are visible to EVERY business group.
Turn it off before onboarding a second region
```

容器 healthy，**0 panic，0 个真实用户撞到的 403**。

### 三、数据源授权

`VM-1` 从 `[6]` 扩到 **`[4,5,6,7]`**（BJ/TJ/YJ/ZJ 四个区域组）。
`ES-1` 保持 `NULL` = 仅 admin。

**顺序很重要，本次是「先开开关，再扩授权」** —— 反过来的话，中间那段时间
BJ/TJ/ZJ 能查到 YJ 的全部指标。

### 四、四个区域账号

团队骨架早就搭好了（`user_group` 2=BJ / 3=TJ / 4=YJ / 5=ZJ，各自已 `rw` 授权对应业务组），
缺的只是成员。新建 4 个 `Standard` 账号并入对应团队：

| id | 账号 | 团队 | 业务组 | 机器数 |
|---|---|---|---|---|
| 19 | `bj-ops` | BJ | BJ | 1 |
| 20 | `tj-ops` | TJ | TJ | **0** |
| 21 | `yj-ops` | YJ | YJ | 13 |
| 22 | `zj-ops` | ZJ | ZJ | **0** |

统一初始密码，**约定各区域首次登录后自行修改**（n9e 的 `users` 表没有强制改密字段，
设成什么就是什么，改不改只能靠约定）。

密码 hash 用 MySQL 现算，避开手工拼接：

```sql
SET @salt = (SELECT cval FROM configs WHERE ckey='salt');
SET @pw   = MD5(CONCAT(@salt, '<-*Uk30^96eY*->', '<明文>'));
```

### 五、验证：隔离确实生效

用 `cpu_usage_idle`（12 台都有）做判据，直连 VM 拿基线对照：

| 账号 | 能看到的 ident | 判定 |
|---|---|---|
| `yj-ops` | 11 个（12 台减去 BJ 那台） | ✅ |
| `bj-ops` | 1 个（只有 `cosl-bqj-10.185.226.14`） | ✅ |
| `tj-ops` / `zj-ops` | **403 `no visible resource for the current user`** | ✅ 名下无机器，设计如此 |
| `bj-ops` 自写 `{ident="COSLOS-147..."}` | **空结果**（交集为空） | ✅ 越权拿不到 |
| `bj-ops` 自写 `{ident="cosl-bqj..."}` | **正常出数** | ✅ 没被放大成全部 |

最后一条是**纯追加语义**的关键回归：注入不剔用户自写的 filter，
两个 filter 天然 AND 取交集。若沿用第一版「先剔再注入」，这里会被放大成 BJ 的全部机器。

### 六、验证过程中差点误判的一次

第一轮用 `count(up)` 测，结果 `yj-ops` 拿到 **61 = 全量基线**，
且 `count(count by(ident)(up))` **= 1**。第一反应是「隔离没生效」。

实情相反：`up` 的 61 条序列**全部来自 k8s 联邦**（`source="k8s-federate"`），
ident 全是同一台采集机 `COSLOS-147-10.75.25.147` —— 它在 YJ 组，
所以 yj-ops 看到全部 61 条**正是正确行为**；`bj-ops` 对同一查询返回空，也是正确的。

**这是「`ident` 是采集者不是被监控资源」最直白的现场证据**：
一个 k8s 集群里 61 个联邦指标序列，在隔离视角下塌成 **1 台机器**。

**教训**：验证指标隔离**不能用 `up`**（它在本环境几乎全是联邦来源、ident 高度集中）。
要用 `cpu_usage_idle` 这种 categraf 直采、ident 分散的指标，
并且**必须直连 VM `:8428` 拿全量基线做对照** —— 只看单个账号的返回值判断不了收窄。

### 七、当前隔离全景

| 模块 | 机制 | 状态 |
|---|---|---|
| 机器 / 实例 / cfgsync 列表 | 业务组过滤 + `bgroCheck` | ✅ |
| 告警规则 / 事件 / 屏蔽 / 订阅 | `bgro`/`bgrw` + `bgidMatchCheck` | ✅ |
| 看板 / 大屏 | 业务组过滤 + 数据源授权 | ✅ |
| **指标查询（PromQL）** | **ident 注入** | ✅ **本次开启** |
| 告警规则**求值** | 无 | ⚠️ 靠收回 Standard 建规则权兜底 |
| ES / Jaeger / VictoriaLogs | 无 | ⚠️ 靠只授权 admin 兜底 |
| 无 ident 的序列（DeepFlow） | `AllowIdentlessSeries=true` | ⚠️ **对所有区域可见** |

### 八、待办

1. **UI 点击验证**：用 `yj-ops` / `bj-ops` 过一遍看板、大屏、业务服务、告警页，
   确认没有页面变空或报错。API 层已验证，**UI 层未验证**。
2. **`tj-ops` / `zj-ops` 登录后指标查询全部 403** —— 这是设计行为（名下无机器），
   但对使用者是困惑。给 TJ/ZJ 分配机器后自动恢复，不需要改配置。
3. **新发现的上游洞**：`GET /busi-groups?all=true` 对**任何登录用户**返回全部业务组
   （[models/user.go:1012](../../n9e/nightingale/models/user.go) 的
   `u.IsAdmin() || (len(all) > 0 && all[0])`）。前端 `BusinessGroupSelectWithAll`
   写死 `all: true`，被告警事件、历史告警、看板列表等 **9 个页面**使用 ——
   区域用户打开告警页就能看到全部区域的组名。
   **是元数据泄露不是数据泄露**（拿到 id 后 `busi-group/:id` 仍 403）。
   修法：`busiGroupGets` 把 `all` 限制成 admin-only。
4. **方案 X（未归组的第二道防线）**：删 `router_target.go:119` 的 `append(bgids, 0)`、
   把 `:105` 的 `gids=0` 免判权豁免限制成 admin。现在 `_待分配` 让未归组集合恒为空，
   但 `BindTargetsToUnassigned` 失败只记日志，失败即静默复活两个洞。
   在此之前，**`未归组 = 0` 应进巡检**：
   ```sql
   SELECT COUNT(*) FROM target t LEFT JOIN target_busi_group g
     ON g.target_ident = t.ident WHERE g.target_ident IS NULL;
   ```
5. 测试账号 `alert` 待删（它不属于任何团队，现在什么都看不到）。
6. ES 防呆守卫未加；VM-1 timeout 止血未做。
7. **接入第二个 DeepFlow 数据来源前，`AllowIdentlessSeries` 必须改回 `false`。**

### 九、附：代理脚本合并（根治「代理时有时无」）

查清了本条目第一节那个 `Connection refused` 的真正原因。cosl-6456 出网链路是：

```
git / curl → HTTP 代理 127.0.0.1:8080  (gost)
           → SOCKS5    127.0.0.1:1080  (ssh -N -D 动态转发)
           → aiapi → 外网
```

`~/.gitconfig` 里写死了 `http.proxy = http://127.0.0.1:8080`，而这两段原来是
**两个各自前台阻塞的脚本**，要开两个终端手工跑：

| 原脚本 | 内容 |
|---|---|
| `/home/kylin/proxy.sh` | `ssh -N -D 127.0.0.1:1080 aiapi` |
| `/home/kylin/gost/proxy.sh` | `./gost -L http://:8080 -F socks5://127.0.0.1:1080` |

终端一关进程就死，两段缺一整体不通，也没有任何东西保证它们同时在。
所以代理既不是「永久不通」也不是「已恢复」，**取决于当时有没有人开着那两个终端** ——
同一天里 `git pull` 一次失败一次成功就是这么来的。

已合并成 `/home/kylin/proxy.sh` 一个脚本，`{start|stop|restart|status|log}`，
后台常驻（`setsid`，脱离终端）+ 子进程退出自动重连（指数退避，60s 封顶）。
原 `gost/proxy.sh` 已删除，备份在 `gost/proxy.sh.bak.20260901`。

顺带修掉一个安全问题：原 gost 写的是 `-L http://:8080`，即**绑 0.0.0.0** ——
内网任何人都能拿这台生产机当跳板出外网。收窄成 `127.0.0.1:8080`。
收窄前已确认：8080 无任何外部活跃连接、无容器使用、唯一使用者是 `~/.gitconfig`。

**一个值得记下的坑**：守护进程不要把被守护命令的完整 argv 带在自己命令行上。
第一版写成 `proxy.sh __supervise tunnel ssh -N -D ...`，结果
`pgrep -f "ssh -N -D"` 会**同时命中 supervisor 和它守着的 ssh**，
随手一个 `pkill` 就把守护进程一起收掉、自愈静默失效（第一次自愈测试就是这么假失败的）。
改成 supervisor 只接服务名、命令在脚本内部查表决定。

验证：杀 ssh → 6s 内自动重连；杀 gost → 同；`status` 会实际经代理访问 github.com
（进程在、端口开不等于能出去，隧道对端挂了也是那个样子）；`git fetch` 实测正常。

**未做**：开机自启。重启后仍需手工 `start`。要的话加一行 crontab：

```bash
(crontab -l 2>/dev/null; echo '@reboot /home/kylin/proxy.sh start >/dev/null 2>&1') | crontab -
```

### 十、镜像更新到 09-01 构建版 + 一个会复发的权限坑

`fuqiangleon/o9e:latest` 从 `66d29dd01b23`（08-30 23:41 构建）更新到
`aaefbf915419`（09-01 16:12 构建）。代码侧无实质差异 ——
镜像后的两个 commit（`51422df6`、`21839d01`）只改 `agents/n9e-agents/` 下的
`install.sh` 和 categraf 的 `exec.toml`，而 `deploy/single-node/Dockerfile` 只 COPY
二进制、`nightingale/etc`、`integrations` 和 topo-studio 三件套，**不含 `agents/`**。

#### ⚠️ 更新后容器起不来：`Permission denied` 读配置模板

`docker compose up -d n9e` 之后容器进入 `restarting`，连续重启 11 次：

```
/docker-entrypoint.sh: line 11: can't open /app/etc/config.toml.tpl: Permission denied
main.go:39: failed to initialize: ... fail to found config file, config dir path: etc
```

（第二行是误导性的次生现象：entrypoint 的 envsubst 读不了模板 → 没生成
`config.toml` → n9e 报「配置目录里没有配置文件」。真正的错在第一行。）

根因是**文件权限**，不是镜像：

| | |
|---|---|
| 宿主文件 | `-rw-r----- kylin:kylin`（640） |
| 容器内用户 | `uid=100(n9e) gid=101(n9e)`（Dockerfile 里 `USER n9e`） |

uid 100 既不是 owner 也不在 group，读不了 640。

**为什么之前一直没暴露**：这台机器 `umask` 是 `0027`，而
**git 重建文件时按 umask 定权限**（git 只跟踪可执行位，不跟踪读写位）。
本条目第一节那轮 `git checkout` + `git pull` 重建了 `config.toml.tpl`，
把它从原来可读的权限打成了 640。但当时容器**没有重启**，
一直在用 bind mount 的旧 inode，所以毫无征兆 —— 直到这次更新镜像才引爆。

**这直接暴露了第一节那套核验方法的盲区**：

```bash
diff <(docker exec o9e cat /app/etc/config.toml.tpl) etc/o9e/config.toml.tpl   # ← 只比内容
```

内容一致不代表容器**下次**读得到。核验必须**同时看权限**：

```bash
ls -la etc/o9e/config.toml.tpl     # 必须 o+r（其它用户可读），容器 uid 100 才读得了
```

修复：`chmod 644 etc/o9e/config.toml.tpl`，容器自愈（40s 内 healthy）。
模板里数据库口令是 `${N9E_DB_PASSWORD}` 占位符、不是明文，644 不泄露秘密。

**这个坑会复发**：只要再有一次 `git checkout` / `git pull` / `git stash pop`
碰到这个文件，权限就会被 umask 027 打回 640，而且**要等到下次重启才发作**。
所以「改完配置」的收尾动作固定为两条，缺一不可：

```bash
chmod 644 etc/o9e/config.toml.tpl
diff <(docker exec o9e cat /app/etc/config.toml.tpl) etc/o9e/config.toml.tpl
```

#### 更新后回归

| 检查 | 结果 |
|---|---|
| 容器 | `running/healthy`，镜像 `aaefbf915419` |
| 启动日志 | 无 ERRO/panic；唯一 WARNING 是预期的 `AllowIdentlessSeries` |
| 容器内实际配置 | `RegionIsolation.Enable = true`、`PromQuerier = false` |
| `bj-ops` 可见 ident | 1 ✅ |
| `yj-ops` 可见 ident | 11 ✅ |
| VM 全量基线 | 12（= 1 + 11，收窄精确、无重叠无遗漏） |
| `tj-ops` | 403 `no visible resource for the current user` ✅ |
| nginx 异常 403 | 0 ✅ |

回滚锚点：旧镜像 `66d29dd01b23` 仍在本地，
`docker compose down n9e && docker run` 指定该 ID 即可退回。

（顺带：VM 没有宿主机端口映射，从宿主 `curl 127.0.0.1:8428` 拿不到基线，
要 `docker exec o9e-vm wget -qO- 'http://127.0.0.1:8428/...'`。）

---

## 2026-09-08　镜像更新：代理换对端 + 放弃 Docker Hub，改从构建机直灌

要上的是 Jenkins `OneIT-n9e-image` build 130（sha1 `19e757fa`，分支
`feat/cfgsync-mvp`）。常规路径 `docker compose pull n9e` **整条都走不通**，
最后靠「从构建机 `docker save | ssh | docker load`」落地。这次踩到的两件事
（代理对端死了、Docker Hub 全线不可达）都会复发，记全。

### 一、代理：上游主机没了，不是被墙

cosl-6456 出网链路是

```
git / curl / docker → HTTP 代理 127.0.0.1:8080 (gost)
                    → SOCKS5 127.0.0.1:1080 (ssh -N -D)
                    → 上游 → 公网
```

`proxy.sh` 里上游写死 `SSH_HOST=aiapi`（`aiapi.onestar.io` = 47.130.2.174，
经 `ProxyJump b` 出去）。这次起代理起不来，一路查下来：

| 探测 | 笔记本 | cosl-213 |
|---|---|---|
| `aiapi.onestar.io:22` | 拒绝 | 拒绝 |
| `:443` / `:2222` | 拒绝 | 拒绝 |
| ICMP | 100% 丢包 | 100% 丢包 |

**两个互不相干的网络同时打不通 = 那台主机没了**，不是 COSL 侧封锁、也不是
端口问题（中途试过把 `~/.ssh/config` 的 aiapi 端口改成 2222，无效）。

修复是一行——把隧道对端换成本来就有出网能力的 **cosl-213**：

```bash
# /home/kylin/proxy.sh:20    备份 proxy.sh.bak.20260908
-SSH_HOST=aiapi
+SSH_HOST=b        # b = 10.185.2.13 = cosl-213
```

改完 8080 正常，`git` / `curl` 恢复。

**`proxy.sh` 还有三个没修的毛病**，下次它「报成功但其实没通」时先看这里：

1. `alive()`（76-80 行）只检查 supervisor 进程的 PID，而 supervisor 是个
   `while :` 循环——**隧道一次都没建起来，`start` 也照样报成功**。
2. 退避重置（69 行）`(( SECONDS - t0 > 60 )) && delay=2` 用的是进程运行时长
   而不是隧道健康度；ssh 连接超时本身就要 ~2 分钟，所以退避**永远**被重置回 2s，
   等于没有退避。
3. `status` 的健康探测打 `github.com`，这条路上它不稳（`api.github.com` 反而通），
   现在会给假阴性。
4. 没有开机自启。

### 二、Docker Hub 这条路整条是死的

代理通了之后 `docker compose pull` 还是不行。逐个源实测
（在 cosl-213 上，12s 采样，拉同一个 blob `751c720dfccc`）：

| 源 | 结果 |
|---|---|
| `registry-1.docker.io`（官方） | **000**，连 cosl-213 直连都不通 |
| `docker.m.daocloud.io` | 401 有 token，但 blob **403** |
| `docker.1ms.run` | 200，blob 302 到 CloudFront，**9–46 KB/s** |
| `docker.actima.top` | 200 @ 109 KB/s，很快撞 `toomanyrequests`（纯透传，不是缓存） |
| `dockerpull.cn` | 200 @ 73 KB/s |
| `docker.xuanyuan.me` | 403 |
| `hub.rat.dev` | 401 |

对照组：cosl-213 拉 `mirrors.aliyun.com` 是 **32.7 MB/s**——链路本身没问题，
是 Docker Hub 侧（官方被墙 + 加速站限速/限流）。

顺带记两条：

- **cosl-6456 没有任何 HTTPS 出网**。`mirrors.aliyun.com`、`github.com`、
  `ghcr.io`、各镜像站，全部 000。注意 `/dev/tcp` 探 443 **会成功**——中间盒收了
  SYN 再丢包，TCP 层探测在这里是假信号，必须用 `curl` 打到 HTTPS 层才算数。
- `registry-mirrors` 改完 **`systemctl reload docker` 即可生效**（SIGHUP），
  容器不会重启。本次给 `/etc/docker/daemon.json` 加了 `docker.1ms.run`
  （备份 `daemon.json.bak.20260908`）；后来改走直灌，这条改动没派上用场，留着无害。

### 三、正解：从构建机直灌，全程不碰公网 registry

镜像本来就在 Jenkins 构建节点 `ubuntu-5092`（ssh 别名 `92`）上，`docker save`
出来管道推过去即可。**这是以后的首选路径，别再跟镜像站较劲。**

```bash
ssh 92 'sudo docker save fuqiangleon/o9e:latest | gzip -1' \
  | ssh cosl-6456 'docker load'
```

- 92 上 `ubuntu` **不在 docker 组**，`sudo` 也**要口令**（见密码本），
  所以命令里要带 `sudo`；想省事就 `usermod -aG docker ubuntu`。
- 实测 **133 KB/s**、约 30 分钟到位。对比走 1ms 站是 7 KB/s（3 小时）。
- 走笔记本中转，两段 ssh 都别在会话里裸跑——上一次 `docker compose pull` 就是
  因为持有它的 ssh 会话结束、被 SIGHUP 掉，在 32MB 处 `canceled`。

#### 校验：比 rootfs layer，别比 image ID

`docker load` 完两边 image ID **对不上**：92 是 `73ae733c4515`，
6456 是 `df532a83a3d2`。**这是正常的**——92 用 containerd image store（OCI config），
6456 用传统 docker（Docker v2 schema config），config JSON 序列化不同 → 配置 blob
的 sha256 不同 → image ID 不同。同理 92 显示 355MB、6456 显示 247MB，也是两种
存储的口径差异。

判断「灌过去的是不是同一个镜像」要比**文件系统内容**：

```bash
docker image inspect <id> --format 'created={{.Created}}'
docker image inspect <id> --format '{{range .RootFS.Layers}}{{.}}
{{end}}'
```

本次 11 层 digest 逐条相同，`created` 纳秒级一致
（`2026-09-08T07:17:09.074006777+08:00`），确认同一份。

### 四、上线与回归

上线前四项（`config.toml.tpl` 权限那条见上一节，**每次都要看**）：

| 检查 | 结果 |
|---|---|
| `etc/o9e/config.toml.tpl` | `-rw-r--r--` 644 ✅ |
| `.env` 的 `O9E_TAG` | `latest`，与 `docker load` 带进来的 tag 对得上 ✅ |
| compose 引用 | `docker-compose.yaml:177`(n9e) + `:217`(topo-studio)，共用同一镜像 |
| `/data` 剩余 | 202G ✅ |

```bash
cd /home/kylin/o9e-deploy && docker compose up -d n9e topo-studio
```

| 回归项 | 结果 |
|---|---|
| `o9e` / `o9e-topo-studio` | 均 **healthy**，都在 `df532a83a3d2` |
| `:17000/api/n9e/version` | 200 |
| 首页 `https://` | 200，bundle `/assets/index-9ef64b42.js` |
| 告警引擎 | 各 `alert_eval_*` 正常出值 |

回滚锚点：旧镜像 `aaefbf91541a`（9-01 构建）仍在本地（dangling），
`docker tag aaefbf91541a fuqiangleon/o9e:latest && docker compose up -d n9e topo-studio` 即可退回。

（本机 `fuqiangleon/o9e` 已积了 19 个 untagged 旧镜像 × 247MB ≈ 4.7G，
`/data` 还很宽裕，暂不清理；真要清只 `docker rmi` 明确的旧 ID，
**别用 `docker image prune -a`**，会连正在用的其它镜像一起端。）

## 2026-09-09　镜像更新：cfgsync 热补丁随发版自动收敛

按上一节的直灌路径又走一遍，**全程没有意外**（代理没用上，Docker Hub 没碰）。
这次的重点不在传输，而在**怎么确认「要灌的镜像里到底有没有那个 commit」**——
上一次 SQL Server 拨测上线时给 `net_response` 模板打了 DB 热补丁，
这次发版必须让磁盘和 DB 收敛，判错就会把修复冲掉。

### 一、背景：DB 与磁盘的分叉

9-08 晚给三台 SQL Server 建端口拨测时发现 `net_response/render.tmpl` 渲染了
**顶层 `interval`**，一台采集机绑 3 个实例时会串成上一个实例的假标签
（categraf 把同目录 toml 拼成一个文档解析）。修复走的是热补丁：
UPDATE `cfgsync_monitoring_plugin` 的 `render_tmpl` + `schema_json` + **`checksum`**
三列，零重启生效（`bundle.go` 的模板缓存 key = `plugin_key:checksum`）。

代价是留了一个分叉：**DB 是新模板，运行中镜像里的磁盘文件还是旧的**。
`loader.go` 启动时扫磁盘算 `contentChecksum`，与 DB 不等就 update ——
所以**下一次 n9e 重启，如果镜像里不含修复，DB 会被打回旧模板**。

收敛条件很干脆：写进 DB 的 checksum 当初就取的是本地新文件的
`sha256(schema.json ‖ 0x00 ‖ render.tmpl)`，只要镜像里带上同样内容，
loader 比对相等 → 跳过 update → 零动作收敛。

### 二、判断镜像含哪些 commit：别信时间戳，比文件内容

92 上 `fuqiangleon/o9e:latest` = `a68e9da3f452`，`created=2026-09-08T20:30:50`。
而要收的 5 个提交里，`d259941d`（模板修复）本地 git 显示 `09-08 22:32`，
最后一个 `4a0520f4` 显示 `09-08 23:57` —— **看上去都晚于镜像构建时间**，
差点据此判定「镜像是旧的」。

真相是**时区**：开发笔记本在 `NZST(+1200)`，构建机和现场都是 `CST(+0800)`，
差 4 小时。`4a0520f4` 的 23:57 NZST = 现场 **19:57**，早于 20:30。全部在内。

> **本地 `git log` 的时间戳和现场时间不在同一个时区，拿它跟镜像 `created` 直接比会得出反的结论。**
> 要判断就比**文件内容**：

```bash
# 灌之前先在 92 上验，省得白传 30 分钟
ssh 92 "sudo docker run --rm --entrypoint sha256sum <image> \
  /app/integrations/Net_Response/collect/net_response/render.tmpl \
  /app/integrations/Net_Response/collect/net_response/schema.json"
```

| 文件 | 本地（含 `d259941d`） | 旧镜像 `df532a83a3d2` | 新镜像 `a68e9da3f452` |
|---|---|---|---|
| `render.tmpl` | `d1e48651…` | `c8d21853…` ❌ | `d1e48651…` ✅ |
| `schema.json` | `72de4829…` | `5ea3824b…` ❌ | `72de4829…` ✅ |

前端是 embed 进二进制的，`/app/pub/assets` 不存在，**bundle 名只能启动后从
HTTP 首页拿**，没法在灌之前预检。

### 三、执行

```bash
ssh 92 "echo <pw> | sudo -S -p '' docker save fuqiangleon/o9e:latest | gzip -1" \
  | ssh cosl-6456 'docker load'
```

- **实测 ~10 分钟**（上一次记的是 30 分钟，链路当时更差）。
- 挂在后台跑、两段都加 `-o ServerAliveInterval=30`，别裸挂在交互会话里。
- `docker load` 会自动把同 tag 的旧镜像转成 dangling，**回滚锚点自己就有了**。
- **92 的 `sudo` 仍然要口令，`ubuntu` 仍然不在 docker 组** —— 上一节提的
  `usermod -aG docker ubuntu` 一直没做，每次发版都要现找密码本。建议补上。

校验（照上一节：比 rootfs layer，不比 image ID）：11 层 digest + `created`
与 92 逐条相同；image ID 不同是正常的（92 是 `a68e9da3f452` / containerd，
6456 是 `1d254f1dd968` / docker）。

### 四、上线与回归

上线前四项：`config.toml.tpl` 644 ✅、`O9E_TAG=latest` ✅、
compose 两处引用同一镜像 ✅、`/data` 剩 200G ✅。

```bash
cd /home/kylin/o9e-deploy && docker compose up -d n9e topo-studio
```

| 回归项 | 结果 |
|---|---|
| `o9e` / `o9e-topo-studio` | 均 healthy，都在 `1d254f1dd968` |
| `:17000/api/n9e/version` | 200 |
| 首页 `https://` | 200，bundle `index-9ef64b42.js` → **`index-c6531a0e.js`**（前端确有更新） |
| **cfgsync 插件 checksum** | 仍是 `dc087c53…`、1046/1352 字节，`source=builtin` —— **loader 跳过 update，收敛成功** |
| 容器内 `render.tmpl` | `d1e48651…`，与 DB 同源 |
| 拨测实例 385/386/387 | 均在，`enabled=1` |
| 三条 `net_response_result_code` | `code=0`，`host_ident=yjcollect2.13-10.185.2.13`，**无假标签 `interval`** |
| 拨测周期 | `count_over_time([2m])` = 24 = 3 × 8 → 15s ✅ |
| 告警规则 24 `sqlserver-port-down` | `disabled=0`，`datasource_queries` 非空 |
| 告警引擎 | `n9e_alert_eval_query_series_count` 覆盖 **30 条**规则；rule 24 = 0（端口全通，符合预期） |

> 查 VM 要注意：**`o9e-vm` 的 8428 没有映射到宿主机**，宿主机 `curl 127.0.0.1:8428`
> 会静默返回空。走同网络的容器：`docker exec o9e-nginx wget -qO- 'http://o9e-vm:8428/...'`。
> 另外告警引擎自监控指标叫 **`n9e_alert_eval_*`**（在 `:17000/metrics`，不在 VM 里），
> 上一节写的 `alert_eval_*` 少了前缀，照抄会查空。

回滚锚点：旧镜像 `df532a83a3d2`（9-08 构建）已转 dangling 留在本地，
`docker tag df532a83a3d2 fuqiangleon/o9e:latest && docker compose up -d n9e topo-studio`。
注意退回这个镜像会**同时把 `net_response` 模板打回旧版**（磁盘旧 → loader 覆盖 DB），
届时要重跑热补丁那条 UPDATE（备份 `/tmp/np_backup.txt`）。

遗留：36 个 cfgsync 模板里仍有 **31 个**渲染顶层 `interval`（含 `sqlserver`），
只有 `snmp` 和 `net_response` 修过；`render/e2e_integrations_test.go` 不校验顶层键。
下次要给一台采集机加第 2 个同插件实例前，先看该模板有没有顶层键。

---

## 2026-09-09（晚）　procstat 拆成「进程」/「Windows 服务」两个模板

### 起因

procstat 一个表单同时挂着 `search_exec_substring` / `search_cmdline_substring` /
`search_win_service` 三个搜索框，而 categraf 那边（`procstat.go:187-197`）是
**if / else-if 优先级链**：exec > cmdline > win_service。填两个以上时低优先级的被
**静默忽略**，UI 上完全看不出来。加上 win_service 在 Linux 上是空实现
（`win_service_notwindows.go` 固定返回错误 → `lookup_count = 0`），跟"服务真挂了"
在指标上一模一样，绑错平台会得到一条永远在响的假告警。

顺带发现一个自己埋的雷：上次热补丁时把 `interval_times` 写成了 `"type": "int"`，
而字段类型白名单（`center/configsync/types.go:42`）里**没有 int**。当时是直接 UPDATE
DB、绕过了 `schema.Validate`，所以没人拦。表现是前端把这个字段渲染成一条
「未知字段类型」告警条（`DynamicForm/index.tsx:111`），**字段根本没法填**；
而下次发版时 loader 会拒掉整个模板 —— 且 loader 里单个模板失败只记 warning、
不打断启动（`loader.go`），失败形态是"DB 里的旧版本一直不更新"，没有任何显眼报错。

### 改法

拆成两个 plugin，**共用 `input_type = input.procstat`**（landing 路径取的是
`plugin.InputType`，`bundle.go:281`，不是 plugin_key），所以 categraf 侧零改动、
两边渲染进同一个目录：

| plugin_key | 界面名 | 搜索方式 | service 标签 |
|---|---|---|---|
| `procstat` | 进程监控 | `match_by`(exec/cmdline) + `pattern`，二选一 | **永不渲染** |
| `procstat_winservice` | Windows 服务监控 | `service_name` | **恒渲染** |

- 三个搜索框合并成 `match_by` + `pattern` 两个字段：优先级链被静默忽略这件事
  从"靠人不填错"变成**结构上不可能同时出现**。
- `gather_more_metrics` 从 `string_list` 换成 `multiselect`（`string_list` 渲染的是
  裸 Input、**完全忽略 options**，等于让人手打指标名）。winservice 那份**故意不给
  limit / jvm**：gopsutil 在 Windows 上 `Rlimit` 未实现，而 `gatherLimit` 的汇总推送
  写在 err 判断**外面**，选了会产出两条恒为 0 的假指标。
- `service` 标签是拓扑画布区分「服务」/「进程」的唯一判据（procstat 自己不输出它）。
  拆之前它是模板里的一个 if，漏配就静默错栏；现在是常量。

### 关键约束：下发内容必须一个字节都不变

ym3（YJ-IMC-3）上跑着三个实例。bundle 内容哈希一变就 bump revision → 触发 apply，
**而 Windows 上的 apply 会停一次 categraf**。所以：

- 把现场 `cfgsync_host_bundle_cache`（revision 2）里的三份 TOML 原样抄成 golden 常量，
  写进 `center/configsync/render/procstat_test.go` 做**逐字节**断言
  （`search_win_service` 后面那串空格是历史对齐，**故意冻结**）。
- 补 `center/configsync/render/schema_validate_test.go`：对 `integrations/*/collect/*/`
  全量跑一遍 loader 启动时的三步（Parse → Validate → Compile）。既有的
  `e2e_integrations_test.go` 只做渲染不做 Validate，而且挂在 `integrations_e2e`
  build tag 后面默认不跑，所以那个 `int` 一路没被拦住。37 份全过，procstat 是唯一一个。

### 执行与核验

备份在 `/tmp/procstat-backup/{plugin,instance}-before-20260909.sql`（mysqldump）。
一个事务里做完：热更 plugin 23、INSERT plugin 37（`procstat_winservice`）、
迁 388/389/390 三条实例的 `plugin_key` + `params_json`。

| 核验项 | 结果 |
|---|---|
| `SHA2(CONCAT(schema_json,CHAR(0),render_tmpl),256) = checksum` | 两行都 **1** —— utf8mb4 round-trip 无损，下次发版 loader 会 skip、自动收敛 |
| 字段类型 | procstat 9 个 / winservice 7 个，**全部在白名单内**（`int` 已清除） |
| **手工置 dirty=1 触发重渲染** | 去抖窗口后 `dirty=0`、**`target_revision` 仍是 2**、`content_hash` 仍是 `8768be4f…` |
| 绑定关系 | 388/389/390 → YJ-IMC-3，未动 |

第三行是最强的证据：renderer 拿**新模板 + 新参数**跑了一遍，走进了
`state.TargetHash == hash` 那条"无变化"分支（`bundle.go:130`），
只清 dirty、不 bump revision。**ym3 无感，categraf 没有重启。**

### 遗留

- `agents/n9e-agents-windows/examples/input.procstat/sqlserver.toml` 还在描述拆分前的
  世界，且注释里"gopsutil 在 Windows 上读不到 fd/io"这句是**错的**（v3 成立，
  现场 categraf 用的是 v4.25.8，`NumFDs` / `IOCounters` 都有实现）。该文件已被用户
  从 ym3 baseline 移成 `.bak`。
- IMC-1 / IMC-2 的 procstat 仍是手工 TOML，没进 cfgsync。
- 绑定时**不校验 OS**：把 `procstat_winservice` 绑到 Linux 采集机上仍然绑得上，
  只会得到恒为 0 的假指标。`target.os` 是准的（5 windows / 9 linux），
  加白名单是廉价的，但本次没做。

---

## 2026-09-10　镜像更新：37 个模板文案返修 + nginx 上游 IP 缓存踩坑

这次要上的是**纯文案改动**（`07852126`，38 文件 +379/−168，全在
`nightingale/integrations/` 下）：把 37 个采集模板的 hint / description /
prerequisites 逐条对着 categraf 源码核了一遍，改掉 9 处与实现不符的说法。
镜像已由 Jenkins 构建好，只走直灌 + 重建。

**结果：模板侧一次到位、零意外，但重建容器时整站 502 了约 100 秒**，
根因与镜像和模板都无关，是 `deploy-o9e-image.sh` 的一个一直存在、这次才暴露的缺口。

### 一、DRIFT 预检报警是「假警」，但不能靠猜

`--check-only` 报：

```
⚠️  DB 里是手工改过的模板,新镜像不含该修改,上线后会被 loader 覆盖:procstat_winservice procstat
```

脚本的判据是「DB ≠ 旧镜像 **且** DB ≠ 新镜像」，它**分不出「新镜像是 DB 的超集」
这种情况**——而这次恰恰就是：DB 里那份是 9-09 给 procstat 打的热补丁，
新镜像不但含它，还在它之上加了文案。

判断方法是把 DB 里那两行**拉下来逐字节比**，不是看时间戳：

```bash
docker exec o9e-mysql mysql -uroot -p"$MP" n9e_v6 -N -B \
  -e "SELECT render_tmpl FROM cfgsync_monitoring_plugin WHERE plugin_key='procstat'" > /tmp/db.tmpl
```

| 对象 | DB → 新镜像的差异 |
|---|---|
| `procstat/render.tmpl` | **完全一致**（只差 mysql 附加的一个尾行空行） |
| `procstat_winservice/render.tmpl` | 同上 |
| `procstat/schema.json` | 新镜像**多**一条 `extra_labels` 提示 |
| `procstat_winservice/schema.json` | 多一条 `extra_labels`，且 `service_name` 提示改写得更通用 |

**只增不减，且 render.tmpl 逐字节相同** → 覆盖无损，且渲染产物不变
→ bundle hash 不变 → **不会给三台 Windows 下发 apply**（Windows 上 apply 要停起 categraf）。
确认到这一步才加 `-y` 放行。

> 判「新镜像含哪些 commit」这次仍是先比时间戳（本地 git 在 NZST+1200，
> 镜像 `created` 在 CST+0800，`07852126` 的 09-10 00:25 NZST = 现场 **09-09 20:25**，
> 早于镜像的 20:56）。**这条链有一环是推断的**：它假定「镜像 = 当时的 HEAD」。
> 真正闭环的是上线后那次全量 checksum 比对（见第四节），
> 上一节「别信时间戳，比文件内容」的教训这次只做到了一半。

### 二、整站 502：nginx 缓存的是它启动那天解析出的上游 IP

第 8 阶段回归直接失败：

```
/api/n9e/version=200   首页=502
```

`17000` 直连是 200 —— **n9e 本身完全正常**，问题在 nginx → 上游这一跳：

```
connect() failed (111: Connection refused) while connecting to upstream,
upstream: "http://172.20.0.6:17000/"
```

查容器 IP，是最坏的一种情况：

| 容器 | 重建后 IP |
|---|---|
| `o9e` | 172.20.0.**4** |
| `o9e-topo-studio` | 172.20.0.**6** |
| `o9e-nginx` | 172.20.0.11（`Up 9 days`） |

`o9e` 和 `topo-studio` 重建后**互换了地址**。`o9e-nginx` 不在 `$SERVICES` 里、
不参与重建，它的 upstream IP 是**九天前启动时解析并缓存**的 `172.20.0.6` ——
于是主 UI 的流量被送进了 topo-studio 的 17000，那里没人监听，连接被拒。

恢复只要让 nginx 重新解析（先 `-t`，配置有错时 nginx 保留旧 worker，不会更糟）：

```bash
ssh cosl-6456 'docker exec o9e-nginx nginx -t && docker exec o9e-nginx nginx -s reload'
```

**这是每次镜像更新都会命中的缺口**，以前没暴露只是因为重建后 IP 恰好没变。
已在 `deploy-o9e-image.sh` 第 7 阶段「等待 healthy」之后补上 `-t` + `-s reload`
（放在回归之前，否则回归必假失败）。

另外记一条读日志的经验：脚本 `die` 在回归那一步，**后面的漂移复查整段没跑**——
失败退出会跳过后续所有核验，事后得手工补齐，别以为日志到底了就是全做了。

### 三、这次镜像传输为什么只用了 1 分 17 秒

脚本注释写「10~30 分钟」，实测 `1 分 17 秒`。原因是本次改动只碰了
`/app/integrations/**` 的文本文件，**12 层 rootfs 里绝大多数层未变**，
`docker load` 侧已存在的层直接跳过，真正过网的只有变化的那层。
`docker save | gzip -1 | ssh | docker load` 这条路径本来就是按层去重的。
纯后端 / 前端改动仍应按 10~30 分钟预期。

### 四、核验

| 项 | 结果 |
|---|---|
| rootfs layer | created + 12 层 digest 与构建机全部一致 ✓ |
| 首页 / 版本接口 | 200 / 200，bundle = `assets/index-8af29f6f.js` |
| 告警引擎 | `n9e_alert_eval_query_series_count` **30** 条规则在评估 |
| `/topo-studio/` | 401（**预期**：需 n9e session，无 cookie 直连本就该 401） |
| cfgsync 模板 | **37/37** DB checksum == 仓库 `sha256(schema.json‖0x00‖render.tmpl)`，两个 procstat 已收敛 |
| 14 台采集机 | `target_revision == applied_revision`、`dirty=0`、`last_apply_status=applied` |
| **三台 Windows** | `last_apply_at` 停在 **2026-09-09 20:11**，**部署未触发任何 apply** |

最后一行是本次最想要的那条证据：模板行被 loader 覆盖了，
但渲染产物不变 → hash 不变 → 走「无变化」分支，**ym1/ym2/ym3 上的 categraf 没有重启**。

全量 checksum 比对的脚本（判「DB 与镜像是否收敛」，比脚本内置的复查更直接）：

```bash
# 本地按 loader 的算法算一遍仓库里的 37 个模板
python3 -c "
import hashlib,pathlib,json
for s in pathlib.Path('.').glob('*/collect/*/schema.json'):
    r=s.parent/'render.tmpl'
    if not r.exists(): continue
    h=hashlib.sha256(); h.update(s.read_bytes()); h.update(b'\x00'); h.update(r.read_bytes())
    print(json.loads(s.read_bytes())['plugin_key'], h.hexdigest())
"   # 再与 SELECT plugin_key, checksum FROM cfgsync_monitoring_plugin 对
```

### 遗留

- **`deploy-o9e-image.sh` 在此之前一直没进版本库**（`git status` 里是 `??`），
  等于关键运维脚本只存在于一台开发机上。本次连同 nginx reload 的修复一起提交。
  脚本内无硬编码凭据：MySQL 口令是运行时从容器 env 取，sudo 口令走 tty / `BUILDER_SUDO_PW`。
- 漂移预检**不区分「DB 是镜像的子集」**，超集情况仍会报 ⚠️ 要人工判。
  想自动化的话，判据应从「checksum 不等」换成「把 DB 内容与镜像内容做结构化 diff，
  只在 DB 有而镜像没有时才告警」。
- 回归失败即 `die`，**后续核验全部跳过**。可考虑把第 8 阶段各项改成收集失败、
  跑完再统一判定，避免第一个失败掩盖后面的问题。
- `o9e-nginx` 已连续运行 9 天且不参与重建，属于「不会被发版覆盖」的组件。
  它的配置若在这期间被改过，磁盘与运行态可能已经分叉，本次未核查。

---

## 2026-10-15　ecs1（生产）全新启动 DeepFlow server，9 台 agent 改指 ecs1

### 背景

生产已迁到 ecs1（网卡 `192.170.19.123`，对外 NAT `10.77.80.193`），DeepFlow server 一直没跟过去：
6456 上的 deepflow 容器早已删除，各机 deepflow-agent 仍指 6456 的 VIP，全部连不上控制端、反复重启。

### 变更前实测

```text
# ecs1:镜像与离线 deepflow-ctl 已就位,无容器
$ docker ps -a | grep deepflow          → (空)
$ ss -ltn | grep -E ':1700[12] '        → (空)
# 各 agent(例:2.13、COSLOS-116)
controller-ips: [10.77.64.56]           NRestarts=717 / 729,日志 Failed to dial controller 10.77.64.56:17001
# ecs1 VM 里 deepflow 写回的指标(以 new_flow 为代表)
min/max 时间 = 2026-09-13 / 2026-09-22，序列 20753   ← 9-22 之后 6456 上的 deepflow 已无产出
```

**不迁移 6456 的 deepflow 数据**：写回 n9e 的那部分已随 VM 30 天迁移进 ecs1；
deepflow 自身库（MySQL 元数据 + ClickHouse 原始流量）只剩历史，用户确认不需要。

### 变更内容

1. `deepflow/.env`（原样照搬自 6456）：`NODE_IP_FOR_DEEPFLOW=192.170.19.123`、
   `N9E_REMOTE_WRITE=http://192.170.19.123:17000/prometheus/v1/write`；`render-config.sh` 生成新的库口令。
2. ecs1 上 10-08 遗留的旧 MySQL 数据挪走（不删）：`/data/deepflow/mysql.bak-20261015-113414`。
3. `docker compose up -d --pull never`，再 `ADVERTISE_IP=10.77.80.193 ./deepflow-provision.sh`
   （远端 agent 只到得了 NAT 地址）。
4. 9 台 agent 的 `controller-ips` 改为 `10.77.80.193` 后重启 deepflow-agent（原配置均留 `.bak.20261015-*`）：

| 主机 | 配置位置 |
|---|---|
| 2.13 | `/etc/deepflow-agent.yaml`（独立安装的官方 agent，不在 n9e-agents 包里） |
| cosl-bqj、VoIP 10.185.92.18、COSLOS-116/IAM/18/124/188/147 | `/opt/n9e-agents/shared/deepflow-agent/deepflow-agent.yaml`（同步改 answers.env 的 `DEEPFLOW_CONTROLLER_IPS`） |

### 踩坑：provision 假成功

第一次跑 provision 打印「完成 ✓」，实际组和域都没建：

```text
curl (http://192.170.19.123:30417/v1/vtap-groups/) failed, (... connect: connection refused)
```

安全加固后 30417 只绑 127.0.0.1，而 `deepflow-ctl -i` 默认取本机网卡 IP；且 deepflow-ctl 连不上时**退出码仍是 0**，
就绪检查和各步骤全被当成成功。已修：`ctl()` 显式 `--ip 127.0.0.1`，就绪检查改看输出（见 `deepflow-provision.sh`）。

### 变更后验证

```text
$ deepflow-ctl --ip 127.0.0.1 --api-port 30417 agent list     → 9 台,STATE 全 NORMAL,GROUP legacy-host
$ (ClickHouse) select agent_id, count() from flow_metrics.`application_map.1m` where time > now()-300 group by agent_id
  1:209  2:79  3:102  4:266  5:1535  7:2156  8:1811  9:684      ← agent 6(COSLOS-18)为 0,见遗留
$ (ecs1 VM) time()-timestamp(count(new_flow))                   → 262s(9-22 之后首次有新数据,写回 n9e 正常)
$ docker stats  → deepflow 四容器合计约 2.3 GiB
```

### 回滚方法

- agent：`cp -p <配置>.bak.20261015-<时间> <配置> && systemctl restart deepflow-agent`（但旧目标 6456 已无 server，回滚即断）。
- server：`cd deepflow && docker compose down`；旧 MySQL 数据在 `mysql.bak-20261015-113414`，`.env` 原件在 `.env.bak.20261015-113414`。

### 遗留

- **COSLOS-18 无数据**：注册 NORMAL，但 EXCEPTIONS=`0x400000`（磁盘空间熔断），采集被 agent 自己停掉。
  老问题，此前决定保留；它是 pod 最多的节点，这些 pod 的调用关系在「业务服务」拓扑里看不到。
- server.yaml 的 `trisolaris.chrony.host` 仍是阿里云公网 NTP，ecs1 不出网连不上（不影响采集，agent 校时功能不可用）。
- 6456 上的 deepflow 数据目录（`/opt/deepflow`）与 6456 自身已停用的 agent 未清理。
- 本文件开头写的是「记录 cosl-6456 上的变更」，生产已迁 ecs1，标题说明待更新。

---

## 2026-10-30　ecs1（生产）开启登录页图形验证码

### 变更内容

ecs1 `etc/o9e/config.toml.tpl` 在 `[HTTP.RSA]` 后加 `[HTTP.ShowCaptcha] Enable = true`（与仓库 5c599a9 同内容），
`docker compose restart n9e`。模板是单文件 bind mount，用原地写入保持 inode（改前改后 inode 均为 38225965），
否则容器看不到新文件。备份 `config.toml.tpl.bak.20261030-074457`。ecs2 只跑 o9e-vm，无 n9e，不涉及。

### 变更后验证（当前镜像，不含 n9e 69de3e18）

```text
GET  /auth/ifshowcaptcha                        → {"show":true}
POST /auth/login 重启后、未取过验证码、不带字段 → HTTP 500(captchaStore 空指针,Recovery 兜住,日志 panic 2 次)
POST /auth/captcha                              → 返回图片
POST /auth/login 取过验证码后、不带字段         → "Username or password invalid"   ← 验证码被绕过,进了密码校验
POST /auth/login 带错误验证码                   → "incorrect verification code"
GET  /                                          → 200
```

### 遗留

- **当前镜像下验证码只挡页面登录，挡不住脚本**：不带 captchaid/verifyvalue 时上游把空值判为通过。
  修复在 n9e 69de3e18（空值拒绝 + 空指针），随下次镜像更新生效；更新后复测上面第 2、4 行应都返回
  "incorrect verification code"。
- 在此之前建议开启登录失败锁定（系统配置 `login_fail_count`，如 `300 5`），它不依赖镜像版本。
- 回滚：用备份覆盖模板（`cat` 原地写回）后 `docker compose restart n9e`。

---

## 2026-11-03　ecs1（生产）开启登录失败锁定

等保整改 5.6「web 登录账号锁定机制」。n9e 已有锁定逻辑（`models/user.go` PassLogin），读数据库配置项
`login_fail_count`，默认为空即关闭；界面没有设置入口。

- 变更：管理员登录后 `PUT /api/n9e/config {"ckey":"login_fail_count","cval":"300 5"}`（改前为空）。
  存在数据库 configs 表，每次登录实时读取，无需重启；不在本仓库里，重建库/迁移时需重新设置。
- 含义：同一用户名累计失败 5 次后拒绝登录，计数在最后一次失败 300 秒后清零（≈ 错 5 次锁 5 分钟）。
  只作用于用户名密码登录（LDAP 失败回落本地校验时也计数），SSO 不经过；不存在的用户名同样计数。
- 验证：用不存在的账号 lockout-probe 连续错误登录 7 次，前 5 次 "Username or password invalid"，
  第 6、7 次 "reach login fail count"。
- 回滚：同一接口把 cval 改为空串。
- 遗留：整改要求「配置截图」，目前无界面；密码复杂度 n9e 完全没有（仅限制长度 ≤31），均需开发。

---

## 2026-11-09　n9e 镜像更新到 9e5e23f4（6456 测试 → ecs1 生产，ecs2 只更新镜像）

- 镜像：Jenkins `OneIT-n9e-image-v911` #27，构建机 92，`fuqiangleon/o9e:v911-ci`，n9e 提交 9e5e23f4
  （含产品手册白屏修复、静态资源/内置帮助 404 修复、验证码空值绕过修复、SNMP 团体名走秘钥库、指标库 2301 条）。
  未推镜像仓库：92 `docker save | gzip` → 139（C:\deploy）→ 6456、ecs1；ecs1 → ecs2 走内网
  （ecs2 不认 139 的密钥，且 scp 报 `exec request failed`，改 `cat | ssh 'cat >'`）。三处 sha256 均为 b5f2d521…，
  加载后末层 3052c985e3f4 与构建机一致。
- 回滚：各机原镜像已打标签 `fuqiangleon/o9e:v911-ci-bak-20261109`；`docker tag` 回 v911-ci 后 `docker compose up -d --no-deps n9e`。
- 6456（测试，金仓测试库）：首次迁移团体名 → 生成 snmp-community-1，SNMP 354 / UPS 8 / 专线 14 全部改为秘钥引用；
  配置包占位符数 2.13=367、bqj=9 与实例数一致，无渲染错误。首次迁移时每个实例查一次秘钥名,
  gorm 把 not found 记成 ERROR（约 380 条，一次性）。
- ecs1（生产）：团体名在 11-06 08:58 的部署里已迁移（snmp-community-1/2，549 实例），本次 loader updated=0、无迁移。
  验证：首页/443/内置帮助 200，验证码 show=true，不带或空验证码登录均返回 incorrect verification code（绕过已修），
  指标库已设计 1350 条，58 台采集机 last_apply_status=applied。验证码开关与 ecs2 双写都在主机模板里，重建容器未丢。
- ecs2（温备）：只加载镜像，n9e 未启动。
- 2.13 的 config-sync 仍是 20260611 版：UPS/专线命令行里的嵌入占位符靠旧版整文件文本替换生效；
  若升级到 20261014 包（不支持 input.exec 嵌入）会被拒收，需用含 exec 转义支持的新包。

---

## 2026-11-11　n9e 镜像更新到 696f2c12（92 → 139 → ecs1 生产）

照 11-09 的三步 scp 路径又走一遍，**镜像侧零意外**；但重建容器后 nginx 打旧上游，
**全部 agent 的心跳与数据写入中断**，直到 reload 才恢复。这是同一个坑第三次出现，
而现场流程里至今没有这一步。

### 一、搬运与校验

构建来自 Jenkins `OneIT-n9e-image-v911` #29（构建机 92，`fuqiangleon/o9e:v911-ci`，
分支 sync/upstream-v9.1.1 的 696f2c12，含业务看板右栏收起、画布多链路与浮动锚点）。

```
92   docker save|gzip -1 → /tmp/o9e-v911-ci.tgz   136425038 字节  md5 d58d1052…
 ↓   139 主动 scp 拉（139→92 免密）
139  C:\Users\admin\                               md5 d58d1052…
 ↓   139 scp 推（139→ecs1 免密，kylin@10.77.80.193）
ecs1 /tmp/                                         md5 d58d1052…
 ↓   docker load
运行 5712aea69e6e   created 2026-11-11T15:37:18+08:00
```

校验仍是**比 rootfs layer + created，不比 image ID**：12 层 digest 与 92 逐行一致。

> **别从本地 Mac 桥接。** 本次一开始图省事走了 `92 → Mac → 139`，被用户当场纠正。
> 记忆 [[o9e-image-ship-from-builder]] 第 50-56 行早就写明了正确路径，是执行时没套用。
> Mac 远、aTrust 不稳，大镜像必断（历史上在 25MB 处 Broken pipe 过）。

### 二、两个把命令打断的坑

**compose 服务名是 `n9e`，不是 `o9e`。** 容器名才叫 `o9e`。
`docker compose up -d o9e topo-studio` 直接 `no such service: o9e`（空操作，未造成影响）。
正确：`docker compose up -d n9e topo-studio`。完整对照：

```
n9e → o9e          topo-studio → o9e-topo-studio      nginx → o9e-nginx
redis → o9e-redis  victoriametrics → o9e-vm           forecast-engine → n9e-single-forecast-engine-1
```

**Mac → 139(Windows cmd) → ecs1 三层嵌套里不能带管道/重定向。**
`| head -10` 会被 139 的 cmd 吃掉，报 `'head' is not recognized`。
`ssh -J cosl-vpn` 也走不通——免密关系是 **139→ecs1**（用 139 的密钥），Mac 没有 ecs1 的密钥，
ProxyJump 会退化成要 askpass。
**正解：把命令写成脚本文件 scp 过去，再用不含任何元字符的 `sh /tmp/x.sh` 执行**，口令走 stdin。

### 三、nginx 上游失效——这次打到了 agent 上报

重建后两个容器**互换了 IP**（`o9e` 拿到 172.18.0.7，172.18.0.6 变成了 `o9e-topo-studio`），
而 `o9e-nginx` 已连续运行 4 周、不参与重建，上游地址还是它启动时解析的那一份：

```
connect() failed (111: Connection refused) while connecting to upstream,
  upstream: "http://172.18.0.6:17000/v1/n9e/heartbeat",      client: 10.77.72.7
  upstream: "http://172.18.0.6:17000/prometheus/v1/write",   client: 10.77.72.140
```

**受影响的不是页面，是 `/v1/n9e/heartbeat` 和 `/prometheus/v1/write`** ——
客户端 IP 是现场采集机，也就是这段时间所有 agent 的心跳和写入全部被拒，数据有空洞。
在 6456/142 上同样的故障只表现为首页 502，在 ecs1 上后果重得多。

修复（先 `-t` 再 reload，配置有错时 nginx 保留旧 worker、不会更糟）：

```bash
docker exec o9e-nginx nginx -t && docker exec o9e-nginx nginx -s reload
```

> **这一步必须进现场部署流程。** 它已经在 2026-09-10（6456/142）和本次（ecs1）各踩一次，
> `deploy-o9e-image.sh` 里虽已内置，但**现场这套不走那个脚本**，是手工 `docker compose up`。
> 11-09 那节也没写。只要还靠手工 compose，每次重建都得跟一次 reload。

### 四、回归

```
首页                200          版本接口 200 → v911-ci
前端 bundle         assets/index-f5970abe.js
告警引擎            42 条规则在评估
运行镜像ID = 标签ID = 5712aea69e6e
```

**回归要走 443，不要走 17000** ——`/api/n9e/version` 打 17000 会被 nginx 白名单拦成 403，
那是预期行为不是故障（本次第一遍回归就因此误判）。
告警引擎的 `/metrics` 同理，要在容器内直取：`docker exec o9e sh -c "wget -qO- http://127.0.0.1:17000/metrics"`。

### 五、回滚锚点

```
fuqiangleon/o9e:v911-ci-bak-20261111   c669abee225b   ← 本次之前在跑的
fuqiangleon/o9e:v911-ci-bak-20261109   4115ab5f1e35
docker tag fuqiangleon/o9e:v911-ci-bak-20261111 fuqiangleon/o9e:v911-ci
cd /home/kylin/o9e-deploy && docker compose up -d n9e topo-studio
docker exec o9e-nginx nginx -s reload     # 回滚同样要 reload
```

### 遗留

- **本次不是跨版本升级**：现场 11-09 起就在 `v911-ci` 上，库结构早已迁过，
  日志无任何迁移错误（`fill event target error … doesn't exist in cache` 是 INFO 级存量噪音，与本次无关）。
  判断版本差异**必须比 image ID 或 created，不能比 tag 名**——`v911-ci` 是可变 tag，
  92 上每次构建都覆盖同名，现场与构建机"同 tag"完全不代表同物。
- 镜像线（`OneIT-n9e-image-v911`）与二进制线（`OneIT-n9e-v911`，部署 142）是两次独立构建，
  取的 commit 可能差几个，**142 上验过不等于现场同样生效**，前端改动要在现场界面实测。
- 139 上 `zjpkg.tgz`（221MB，湛江 agent 包）是他人暂存，本次未动。

---

## 2026-11-13　n9e 镜像更新到 8ef2ebc07（92 → 139 → ecs1 生产 + ecs2 温备，首次用脚本）

- 镜像：Jenkins `OneIT-n9e-image-v911` #35，构建机 92，`fuqiangleon/o9e:v911-ci`，n9e 提交 8ef2ebc07
  （含拓扑大屏：绑定节点结构先行即画六边形消除矩形→六边形翻转、交互暂停覆盖平移/缩放/拖拽/方向键、
  切换即时加载反馈、20s 轮询不再闪灰；告警按事件去重计数 + first_trigger_time；SNMP 端口 down 判定
  ifOperStatus==2；画布列表复制功能）。
- **首次改用脚本 `deploy-o9e-image-ecs.sh`**（参考 deploy-o9e-image.sh，封装 11-09/11-11 的三步路径）：
  92 `sudo docker save|gzip`（口令读 n9e/.local/.p92）→ 139(cosl-vpn) certutil 校 sha → scp 推 ecs1 →
  ecs1 `cat|ssh 192.170.19.27` 中转 ecs2。每跳 sha256=2cffbeb8…一致，load 后末层 9f20ab97… 与构建机一致。
  ecs1/ecs2 原镜像自动打标签 `v911-ci-bak-20261113`（ecs1 锚点=5712aea6）。
- ecs1（生产）：`compose up -d --no-deps n9e` 重建 o9e + **强制 nginx reload**；topo-studio 与 n9e 同镜像
  （compose 都是 `fuqiangleon/o9e:${O9E_TAG}`），单独 `--no-deps topo-studio` 刷到 v911-ci 并再次 reload。
  验证：o9e/topo-studio 均 Up healthy 跑 v911-ci，443 `/api/n9e/version`=200、首页 200、`/topo-studio/`=401（非 502）、
  新 bundle `index-79c5eddd.js`。
- ecs2（温备）：只加载镜像，n9e 未启动。
- 脚本两个坑当场修（o9e-deploy a7032fb→9e77ae5）：① 收尾 `$PKG。`（变量紧贴中文句号）非 UTF-8 locale 下
  `set -u` 报 unbound，改 `${PKG}`；② 回归照抄 6456 用 17000，**ecs1 加固后 17000 只放行 agent 白名单、
  `/api/n9e/version` 恒 403**，改走 443。
- 回滚：`docker tag fuqiangleon/o9e:v911-ci-bak-20261113 fuqiangleon/o9e:v911-ci` 后
  `docker compose up -d --no-deps n9e topo-studio` + `nginx -s reload`。

---

## 2026-11-20　ecs1 告警规则英文名改为中文（14 条）

- 背景：35 条规则里 14 条是英文名（net-port-down 等），恰是故障量最大的几条（net-port-down 24h 2148 次），
  告警列表、大屏、通知里用户看不懂。规则备注本已写了中文说明，只改名称。
- 做法：`PUT /api/n9e/busi-group/<bgid>/alert-rules/fields` 只传 `name` 一个字段，不整条写回
  （避开「顶层 prom_ql 会吞掉 event_relabel_config」的坑）。逐条读回核对：rule_config、append_tags、
  event_relabel_config、datasource_queries、通知、级别、启用、for 全部未变。
- 对照：net-port-down→网络设备端口断开、net-packet-loss→网络设备丢包率高、net-icmp-down→网络设备离线、
  net-port-flap→网络设备端口反复断开、net-port-errors→网络设备端口传输错误、net-port-discards→网络设备端口拥塞丢包、
  net-high-rtt→网络设备响应延迟高、net-port-bandwidth→网络设备端口流量接近满载、net-device-reboot→网络设备发生重启、
  net-snmp-down→网络设备监控数据中断、sqlserver-port-down→SQL Server 数据库端口不通、voip-mariadb-down→VoIP 数据库停止运行、
  voip-process-down→VoIP 业务进程停止、alert-1→主机 CPU 使用率过高（alert-1 关联通知规则 1，通知标题随之变化）。
- 影响：告警指纹不含规则名（Hash 只用 rule_id+序列标签+数据源+级别+查询），改名不会让活跃告警恢复再触发、不多发通知；
  活跃告警在下次重复通知（≤60 分钟）时换成新名称，历史告警保留旧名。
  采集类判定：4 条采集规则（网络设备离线、网络设备监控数据中断、UPS离线、动环采集中断）原本就带
  append_tags `signal=collect`，前端按标签判定，改名不影响业务墙/看板/拓扑大屏的计数。
- 回滚：完整规则备份在本地 `n9e/.local/rules-backup-20261120.json`（含全部 35 条），按 id 用同一接口把 name 改回即可。

---

## 2026-11-20（晚）　n9e 镜像更新到 9bf8bd559（92 → 139 → ecs1 生产，ecs2 本次未更新）

- 镜像：Jenkins `OneIT-n9e-image-v911` #46，构建机 92，`fuqiangleon/o9e:v911-ci`，n9e 提交 9bf8bd559。
  相对 11-18 现场镜像主要新增：大屏数字可点击下钻、告警行悬停显示规则说明、「在线」判据统一、
  拓扑大屏节点放大；监控资源抽屉指标显示中文名/单位/说明（ecs1 实际上报的 452 个指标全覆盖）、
  指标库 66 个乱码中文名修正、中文界面时长单位显示「周/天/小时/分钟」。
- 脚本 `TARGETS=cosl-ecs1 ./deploy-o9e-image-ecs.sh --deploy -y`：各跳 sha256 一致、load 后末层 digest 与构建机一致；
  原镜像打标签 `v911-ci-bak-20261120`。o9e 重建 + nginx reload，回归 version/首页 200。
- topo-studio（同镜像）另行更新：现场链路不稳，为避免「重建后、reload 前断线」，在 ecs1 本机 nohup 跑
  `compose up -d --no-deps topo-studio` → 等 healthy → `nginx -t && nginx -s reload`。
- 验证：o9e / o9e-topo-studio 均 Up healthy 跑 v911-ci；443 首页 200、`/api/n9e/version` 200、`/topo-studio/` 401（非 502）；
  nginx 近 60s 无上游错误；30 分钟前在写数据的主机在最近 3 分钟内全部仍在写（无掉线）；新 bundle `index-be979f17.js`。
- 回滚：`docker tag fuqiangleon/o9e:v911-ci-bak-20261120 fuqiangleon/o9e:v911-ci` 后
  `docker compose up -d --no-deps n9e topo-studio` + `nginx -s reload`。
- 遗留：ecs2 温备仍是旧镜像；ecs1 `/tmp` 下的传输包 `o9e-v911-ci-1a1aef4.tar.gz` 未删。

---

## 2026-11-21　n9e 镜像更新到 fee59fbfb（92 → 139 → ecs1 生产，ecs2 本次未更新）

- 镜像：Jenkins `OneIT-n9e-image-v911` #47，n9e 提交 fee59fbfb（相对 11-20 的 9bf8bd559 只多这一个提交）。
  内容：ecs1 页面实测发现的指标字典问题修正 —— 指标库 160 行「a / b * 100」类比率口径原被套到分子指标上，
  导致当前连接数、打开文件数、磁盘临时表数显示成百分比（如 5648203%）；进程加和指标误显示「累计」；
  MySQL 16 个内置名去掉英文前缀「Global Status / Global Variables」。
- 过程：139 的 aTrust 断线约 40 分钟（route 0、139→ecs1 ssh 超时），用户重连后由后台任务连续 3 次确认
  139→ecs1 可达才开跑。脚本 `--deploy` 重建 o9e + nginx reload；topo-studio 同镜像，在 ecs1 本机 nohup
  `/tmp/topo-up.sh`（compose up --no-deps topo-studio → 等 healthy → nginx -t && reload）。
- 原镜像打标签 `v911-ci-bak-20261121`。验证：o9e/topo-studio Up healthy；443 首页、`/api/n9e/version` 200，
  `/topo-studio/` 401；nginx 近 60s 无上游错误；最近 3 分钟 76 台主机在写数据、无掉线。传输包已删。
- 回滚：`docker tag fuqiangleon/o9e:v911-ci-bak-20261121 fuqiangleon/o9e:v911-ci` 后
  `docker compose up -d --no-deps n9e topo-studio` + `nginx -s reload`。

---

## 2026-11-25　ecs1 VictoriaMetrics 查询延迟偏移 30s → 1s（告警提速约 30 秒）

- 原因：VM 默认 `-search.latencyOffset=30s`，即时查询看不到最近 30 秒的样本，实测不带 nocache 的最新样本恒比当前早 30 秒，
  告警引擎因此每条告警固定晚约 30 秒。测试用例 F-ALM-06（告警及时性 ≤1.2×采集周期、≥90%）在此前提下无法达标。
- 改动：`docker-compose.yaml` 的 victoriametrics 加 `--search.latencyOffset=${VM_LATENCY_OFFSET:-1s}`（仓库与 ecs1 同步；
  ecs1 原文件备份 `docker-compose.yaml.bak.20261125`），`docker compose up -d --no-deps victoriametrics`，11:37:02→11:37:28 healthy。
- 验证：不带 nocache 的最新样本比当前早 0 秒；76 台主机正常写入；平台写 VM 报错只集中在 11:37 重启窗口（约 20 秒 connection refused，
  这段数据断档），之后为 0。nginx 不直连 VM，无需 reload。
- 回滚：去掉该行（或 `.env` 设 `VM_LATENCY_OFFSET=30s`）后同样 `up -d --no-deps victoriametrics`。

---

## 2026-11-25　6456 测试环境 17000 端口加拨测靶标 /dialtest/*

- 用途：测试用例 F-RES-04（四片区拨测）与 F-ALM-06（告警及时性）需要可控故障的拨测目标。四地采集机（燕郊 2.13、北七家、天津、湛江）
  实测只能访问 6456 VIP 10.77.64.56 的 17000 端口，故靶标放在 17000 的 server 块（`etc/nginx/templates/agent-api.conf.template`）。
- 路径：`/dialtest/ok` 恒 200；`/dialtest/fail` 恒 500；`/dialtest/slow` 连不可达上游约 10 秒后 504；
  `/dialtest/target` 受控靶标，宿主 `etc/nginx/conf.d/dialtest.down` 存在时 503、否则 200（切换无需 reload）。
  只新增 location，原有 agent 路径白名单不变（实测 `/api/n9e/version` 仍 403）。
- 6456 操作：模板备份 `agent-api.conf.template.bak.20261125`；容器内按官方入口方式 envsubst 重渲染 `/etc/nginx/agent-api.conf`，
  `nginx -t` 通过后 `nginx -s reload`（未重启容器）。验证 ok=200、fail=500、slow 超时、target 开关 503/200 切换正常。
- 说明：模板为 ecs1/6456 共用，ecs1 下次重渲染 nginx 模板时也会带上这几个静态路径（无副作用）。

---

## 2026-11-25　ecs1 四地 HTTP 拨测上线（实例 813 + 规则 40），并修正站点地址、新签装机 Token

- 拨测实例：配置同步 `http_response` 实例 id 813 `dialtest-4region`（resource_name/instance 标签「四地拨测靶标」），
  业务组 Default，目标 `http://10.77.64.56:17000/dialtest/target`、`/dialtest/ok`，GET，超时 5s，采集间隔 60s；
  绑定 yjcollect2.13、cosl-bqj、cosl-tj-collector、cosl-zj-collector（每台仅此 1 个 http_response 实例，避开模板顶层 interval 多实例冲突）。
  四地 8 条序列入库，result_code=0、response_code=200。
- 告警规则 id 40「HTTP 拨测失败」：`http_response_result_code{instance="四地拨测靶标"} != 0 or http_response_response_code{…} >= 400`，
  S2，执行频率 10 秒、持续时长 0，开恢复通知，不挂通知规则（按用户意见通知保持现状）。
- 端到端演练：6456 上 touch `dialtest.down`（t0 20:15:41）→ 四地 first_trigger_time 均为 20:16:25（44 秒，时限 1.2×60=72 秒）；
  删除开关后约 49 秒全部恢复。演练样本单独统计，不计入真实故障考核。
- 站点地址 site_info.site_url：`http://172.20.0.7:17000`（容器内网地址，通知详情链接不可访问）→ `https://10.77.80.193`，其余字段不变。
- 装机 Token：原 7 枚全部过期，新签 1 枚，有效期 90 天（2027-02-23 到期），明文仅存本地 `n9e/.local/enroll-token-20261125.json`。
- 校时：湛江、北七家采集机无可达 NTP 源，装 `/usr/local/sbin/httptime-sync.sh` + `/etc/cron.d/httptime-sync`（每 10 分钟取 ecs1 HTTP Date，
  偏差 ≥2 秒才调整并写硬件时钟），首次校正湛江 -14 秒、北七家 -99 秒；天津、10.185.92.18 改用内网 NTP 10.74.251.12（chrony）。

---

## 2026-11-26　n9e 镜像更新到 06f08475e（92 → 139 → ecs1 生产，ecs2 本次未更新）

- 镜像：Jenkins `OneIT-n9e-image-v911` #52，n9e 提交 06f08475e（相对 11-21 的 fee59fbfb 共 94 个提交）。
  主要内容：业务服务状态监控合入主干（业务状态/可用率/告警影响面/跨组引用/画布历史版本与回滚，新增 biz_status 相关表，
  启动时在金仓自动建表）、拓扑大屏与客户绘制一致、节点告警角标下钻、渗透 4.2 修复（/api/、/v1/ 方法不匹配返 404）。
- 上线前：142 已部署同版本（OneIT-n9e-v911 #68，SOURCE_BRANCH=sync/upstream-v9.1.1）并在 142 本机无头浏览器复测通过
  （9 个大屏/业务服务页面无页面异常、监控资源抽屉中文指标正常、4.2 接口 404）。
- 过程：第一次运行预检时 92 的 ssh 响应约 10 秒、撞脚本 15 秒超时退出（ecs1 未动）；重跑成功。各跳 sha256 一致、
  load 后末层 digest 一致；原镜像打标签 `v911-ci-bak-20261126`。o9e 重建 + nginx reload；topo-studio 在 ecs1 本机 nohup 重建 + 再次 reload。
- 验证：o9e/topo-studio Up healthy；首页、`/api/n9e/version` 200，`/topo-studio/` 401；nginx 近 60s 无上游错误；无掉线主机；
  金仓建表无报错。渗透 4.2：`/api/n9e/datasource/list` DELETE/PUT/PATCH → 404（原 200），TRACE → 405，静态资源 PUT → 405，
  SPA 路由 `/biz-service` 正常 200。传输包已删。
- 回滚：`docker tag fuqiangleon/o9e:v911-ci-bak-20261126 fuqiangleon/o9e:v911-ci` 后 `docker compose up -d --no-deps n9e topo-studio`
  + `nginx -s reload`（新增的业务状态表会保留，旧版本不读这些表，无影响）。

---

## 2026-11-26　ecs1 Guest 角色权限收回为浏览型只读（安全检查发现可提权）

- 发现：全面检查渗透 4.1 同类风险时发现，ecs1 的 Guest 角色（id 3）有 108 个权限（Admin 109、Standard 52；产品默认 Guest 仅 6 个），
  含 62 个写权限，其中 `/users/add|put|del`、`/roles/add|put|del` 等。用户与角色管理接口只校验权限点、不校验管理员，
  因此任何 Guest 账号可新建用户、改他人口令、给自己加权限 —— 可提权。Guest 账号：penetration（渗透测试用）、demotest。
  另因含 `/notification-channels`，Guest 可在通知媒介配置中看到 SMTP 明文口令。
- 处置：`PUT /api/n9e/role/3/ops` 改为 29 个浏览型只读权限（大屏、仪表盘、告警、监控资源、拓扑画布、趋势、报表、查询页等），
  去掉全部写权限及用户/团队/角色/数据源/通知媒介与模板/系统设置/大模型配置等敏感管理页。读回 29 个、无写权限残留；Admin/Standard 未动。
  原 108 个权限备份在本地 `n9e/.local/guest-ops-ecs1.bak.20261126.json`。
- 排查：7 个账号均由 admin 创建、角色仍为 3 个，未见 Guest 账号被利用的迹象（penetration 最近登录 11-04）。
- 遗留：① 数据源编辑接口 `/datasource/desc`（仅管理员）与通知媒介接口仍返回明文口令，待代码脱敏修复；
  ② 用户/角色管理接口建议加管理员校验做纵深防御；③ SMTP、ES 口令曾对 Guest 暴露，建议更换；④ 渗透复测结束后禁用 penetration。

---

## 2026-11-26（下午）　n9e 镜像更新到 48fda7bf6（镜像 #53，92 → 139 → ecs1 生产）

- 镜像：Jenkins `OneIT-n9e-image-v911` #53，n9e 提交 48fda7bf6。相对上午的 06f08475e 新增：渗透 4.1 闭环两项
  （f04501faa 通知媒介接口密钥脱敏并在保存时保留原值；73aefccfb 数据源编辑接口 `/datasource/desc` 不再明文返回口令）、
  网络拓扑大屏分区节点压框/标题遮挡/IP 截断修复。未含主干最新的 AI 对话框滚动修复（d8bfaaf59，在构建中的 #54 里）。
- 按用户要求先部署 #53：停掉原「等 #54 构建完自动部署」的后台任务；导出前核对 92 镜像 created=北京 11:35（早于 #54 开始构建的 14:16）确认是 #53。
- 插曲：本机 SOCKS 3334（`~/scripts/proxy_cosl.sh` 的 ssh -D）进程掉了，现场全部 ssh 失败而 aTrust 本身正常（139 直连 ecs1:22 通）；
  用 `ssh -f -N -D 3334 … cosl-vpn` 重新拉起后恢复。
- 部署：脚本 `--deploy` 各跳 sha256 一致、load 后末层 digest 一致；原镜像（06f08475e）打标签 `v911-ci-bak-20261126`（覆盖上午同名标签）；
  o9e 重建 + nginx reload；topo-studio 在 ecs1 本机 nohup 重建 + 再次 reload。
- 验证：o9e/topo-studio Up healthy；首页、`/api/n9e/version` 200，`/topo-studio/` 401；nginx 近 60s 无上游错误；无掉线主机；
  渗透 4.2 仍有效（DELETE/PUT/PATCH→404、TRACE→405）。4.1 两个接口的脱敏复验待管理员令牌。传输包已删。

## 2026-11-27 部署 #56（760000b7f）到 ecs1 —— 渗透 4.1 desc/通知媒介脱敏闭环
- 镜像 OneIT-n9e-image-v911 #56，源 760000b7f：含 P1 通知媒介密钥脱敏+保存保留（f04501faa）、P2 数据源 desc 闭环（73aefccfb）、阿里云 request.parameters 补遗（7dd1e5f20）、以及别人的拓扑大屏/AiChat 修复。构建节点 ubuntu-5092（=92 同机 192.168.50.92），镜像 created 北京 11-26 19:28。
- 坑：首跑预检卡 92 ssh ~10s 撞脚本 15s 超时，在 1/6 预检退出（exit 0 但只到预检）；先 `ssh 92 echo` 热身连接后重跑即过（n9e-57 记过的坑②）。
- 时区乌龙：92 镜像 created 是北京(+08)，本机是 NZ(+13)；19:28(+08) 对应 Jenkins #56 构建结束(北京 19:29)，一度误判成 #54，经 n9e-57 核对纠正。
- 部署：`TARGETS=cosl-ecs1 --deploy -y`，各跳 sha256 一致、load 末层 digest 一致 ✓；旧镜像(#53 48fda7bf6)打标签 `v911-ci-bak-20261127`；o9e 重建 healthy + nginx reload；topo-studio ecs1 本机 `compose up -d --no-deps topo-studio` + nginx -t && reload。
- 生产复验（管理员令牌）：4.2 /api/ DELETE/PUT/PATCH→404、TRACE→405、静态 PUT→405 ✓；4.1 list ES-1/VM-1 密码空 ✓；**desc ES-1 basic_auth(user=elastic) 密码脱敏成空 ✓（客户复测的点闭环）**；通知媒介 COSL-Email/Email SMTP password=******、**阿里云 Voice/SMS AccessKeyId/AccessKeySecret=****** ✓（补遗生效）**。
- 传输包已删；回滚锚点 `v911-ci-bak-20261127`。

## 2026-12-02　ecs1 业务状态补齐上线配置：VM-1 写地址 + 求值器心跳告警（DHCP 业务告警恢复生效）
- 现象：DHCP 业务服务「状态逻辑 → 业务告警」已开启并保存（通知规则「瑞禧测试」），但没有生成「业务状态·DHCP」托管规则，告警发不出。
- 根因：VM-1 数据源 `settings` 为空，**没有写地址**。求值器（alert/bizstatus/sched）写地址为空时只算状态、不写时序、不建托管规则，且**日志不报错**；
  `biz_service_status`、`biz_status_evaluator_heartbeat` 均 0 条。业务墙状态正常显示是前端实时计算，掩盖了问题。
  属上线配置遗漏：`n9e/docs/design/biz-func-monitor/05-上线与验收清单.md` 第 1 项（写地址）、第 6 项（心跳告警）当初未做。不是代码缺陷。
- 核对清单其余项：VM-1 查询地址 `http://victoriametrics:8428/` ✓；关联告警引擎集群 `default` 与在线引擎（4 个）一致 ✓；
  `[Center.BizStatus]` 未配，VM-1 id=1 用默认值即可 ✓。
- 处理（管理员令牌走 API）：
  1. VM-1 `settings.write_addr = http://victoriametrics:8428/api/v1/write`（与 `[[Pushgw.Writers]]` 同址），desc→upsert，其余字段不变；
     当前镜像不含 653e1f5c6（编辑数据源刷新 updated_at），手动 `UPDATE datasource SET updated_at=now() WHERE id=1` 让缓存重载；
  2. 新建告警规则 id=77「业务状态求值器心跳中断」：`absent_over_time(biz_status_evaluator_heartbeat[5m])`，1 级，Default 组，通知规则 1「alert」。
- 验证：1 分钟内心跳出现、`biz_service_status` 25 条（25 个业务服务）；托管规则 id=76「业务状态·DHCP」由 bizstatus 自动生成
  （严重 1 级 / 异常 2 级，通知规则 2，备注「测试一下」）。所有业务服务的状态历史（可用率曲线）从此开始记录。
- 后续：前端在「业务告警」开关处检测写入未开启并提示（n9e 代码改动，随下次镜像发版）。

## 2026-12-02　部署 #60（756d9e626）到 ecs1 —— 配置同步表单简化/时长输入、HTTP 拨测超时改时长、SNMP 模板去凭据
- 镜像 OneIT-n9e-image-v911 #60，源 756d9e626：含编辑页说明分层（一句话提示 + 「?」看全文、** 记号渲染）、短字段 320px 排版、时长字段改可选可输入（f47279c55/8aa4e1e96）、
  资源抽屉配置页防横向滚动、HTTP 拨测「超时」string→duration、SNMP v3 说明去掉现场凭据；另含 n9e-63 的 1cf5f84a2（k8s Pod 层错误日志/连接池超时两列）。
- 部署：`TARGETS=cosl-ecs1 --deploy -y`，ecs1 收包 sha256 一致、load 末层 digest 一致 ✓；回滚锚点 `v911-ci-bak-20261202`；o9e 重建 healthy + nginx reload；
  topo-studio 用 ecs1 `/tmp/topo-up.sh`（compose up -d --no-deps topo-studio + nginx -t && reload）更新到新镜像 healthy。
- kubernetes 插件：ecs1 DB 里 12-01 热补的 1.1.0 与本镜像文件 checksum 一致，loader 跳过不覆盖（n9e-63 核对）。**以后从不含 3d95a5ca6 的分支打镜像部署会把它覆盖回旧版，collect_app 静默失效。**
- 回归（改在 2.13 上跑，工具留存 `kylin@10.185.2.13:~/drilltest`，见其 README.txt；token 用完即删）：14 项全过 ——
  version 200；78 台主机 75 台 2 分钟内有心跳、3 台从未上报（部署前即如此）；模板 response_timeout=duration、SNMP 无凭据字样；
  首页/主机/当前告警/配置同步/监控资源页落地正常、零脚本异常；HTTP 拨测实例 813 编辑页「超时」为 320px 时长输入，500ms 合法、abc 提示（未保存）；无 ** 露出。
- 渗透 4.2：`/api/n9e/datasource/list` PUT/PATCH→404、TRACE→405、**DELETE→405**（nginx 现有临时合规规则「全局拦 DELETE」，会禁掉 UI 删除操作，非本次改动）。
- 坑：部署中途本地 3334 SOCKS 隧道静默断（端口仍在 LISTEN，curl 000），139 aTrust 与 139→ecs1:22 均正常；杀端口进程重开即恢复。
- 本次传输包已删；`o9e-v911-ci-be729bb.tar.gz`（11-27 遗留，173M）仍在 /home/kylin。

## 2026-12-02（下午）　ecs1 大屏数据补齐 + 告警规则/接收人整体上线（含一次邮件刷屏事故）
- 大屏数据：4 张业务画布 66 个只填 IP 的节点补 host 绑定（钻井 46、作业管理 13、油化 6、车辆 1，按 IP 对上已上报 target，key=ident）；
  36 台 `_待分配` 机器归入燕郊（追加 6、移出 8）；测试网络画布 T1(id73) 撤下大屏。VIP 汇聚 3 个节点（360 探针/沙箱、监控录像机）未纳入 SNMP，待现场开。
- 告警规则：「业务主机失联」(29) 由 6 台改为组 4/5/6/7 全部机器排除 IMC 三台（111 台）；新建专线 5 条（中断/拨测不通/丢包/时延/带宽，
  拨测类排除互联网专线——其拨测目标不回 ping，恒 100% 丢包）、业务主机 CPU>95% 1 条。
- 通知：新建通知规则 3 网络告警（刘欢、杜振坤、陈杨瑞禧）、4 系统告警（米长泊、尹晓曼、陈杨瑞禧）、5 机房动环告警（同系统，接收人待定），只发 1/2 级；
  78 条规则切到新版通知，重复 240 分钟、最多 3 次；68 台长期离线网络设备建「只屏蔽通知」（组 1/11/13，90 天）。四个 ex_ 账号尚无邮箱，实际只发陈杨瑞禧。
- **事故**：切换后 16:38–17:03 陈杨瑞禧收到 166 封「网络设备端口断开」（95 告警+70 恢复）。原因：该规则覆盖 2.8 万接口、判据是「10 分钟内刚断开」，
  接入口随开关机持续断开且 10 分钟后自动「恢复」；旧版通知从未真发过，问题被掩盖。处理：停用通知规则 3 止损 → 原 4 条端口断开降 3 级（只上大屏）
  → 新建 4 条「网络设备上联/聚合端口断开」2 级（Trunk/Aggregation/万兆以上，2793 口；判据改为「当前断开且 24h 内正常过」）→ 确认待发仅 2 条真实故障后重新启用。
  复测：重新启用后 10 分钟仅 1 封（天津 Eth-Trunk1，真实）。
- 仪表盘检查：26 个中 16 个全有数据；Oracle/Redis 无对应采集；NodeExporter 版机器常用指标与现场 Categraf 不符；燕郊组「网络交换机监控大盘」为坏副本；华为网络设备详情 2/14 待查。

## 2026-12-03　部署 #61（931dbf936）到 ecs1 —— 告警详情改版 + 机房监控 relabel/侧栏/bizstatus golden
- 镜像 OneIT-n9e-image-v911 #61，源 931dbf936：含 9707213b2（告警详情分三块+「更多信息」折叠、空字段不占行、标签精简、触发值翻译、状态中文；
  SNMP 告警规则 relabel 后不再把设备 IP 当采集机），以及 8042b3d08/2ba2ead76（机房监控）、0f0dbce64（侧栏）、50bc51fe7（bizstatus golden）。部署前已知会 n9e-63/n9e-1e，均无异议。
- 部署：前两次 `--deploy -y` 在 1/6 预检静默退出（92/139 ssh 偶发慢撞 ConnectTimeout=15 + pipefail，未触及 ecs1）；第三次成功。
  各跳 sha256 一致、load 末层 digest 一致 ✓；回滚锚点 `v911-ci-bak-20261203`；o9e 重建 healthy + nginx reload；topo-studio `/tmp/topo-up.sh` 更新 healthy。
  o9e-vm 未动（n9e-1e 同日加了 maxUniqueTimeseries，见 8735931）。传输包已删。
- 回归（2.13 `~/drilltest/regress-ecs1.mjs`，新增告警详情项）：19 项中 18 过 ——
  首页/version 200、/metrics 403、/topo-studio/ 401；nginx 2 分钟无上游错误；4.2 PUT/PATCH→404、TRACE/DELETE→405；
  告警详情（活跃 SNMP 告警 638631）分三块、更多信息折叠、无英文状态，识别对象「网络设备 YoujiXinlou-S23-D002(215)(10.188.233.213)、接口 GigabitEthernet1/0/20」不再带「采集机 <设备 IP>」，触发值 down（2.00）。
  未过 1 项：115 台主机 114 台在线，WIN-F1TIOGEVN31（燕郊）最后心跳 12-02 14:10 UTC，早于部署约 11.5h，与部署无关，待查该机 agent。
- n9e-1e 复核：VM 参数仍在、查询联通、快捷视图维度原样，无回退。
