# 朱雀候选池数据优化报告（2026-12-11）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），近 14 天统计 + 自动判定
- 统计窗口：DB `now() = 2026-12-11 06:53:30 UTC`（即 11-27 06:53 UTC → 12-11 06:53 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.0（PR-C/D/F + 新铁律）、`zhuque-system` 数据口径
- **本期结论：1123 玄幻实验连续两期平局，自动退役；v_current 摘除 xianxia 8 词；无熔断、无轮换、无新候选、无收割。**

## 一、配置现状与人工干预核对

操作前 `updated_at = 2026-11-28 02:02:31 UTC`，与上期报告一致；自上期后未变动，**无人工干预**。操作前配置 md5 `19e53f3ae47f6f849967e48eeaf35851`。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.3 | true | [] | urban 8 + xianxia 8（共 16） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0.7 | true | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | red 常驻臂 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0.3 | true | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 本期认定平局，退役 |

操作前铁律检查：候选 5 ≤ 12；weight 均在 [0,1]；v_current 在池且 enabled=true、weight=0.3；telemetry_enabled=true。1123 指令 md5 与草案一致。

**本期操作后**：`updated_at = 2026-12-11 06:54:30 UTC`，配置 md5 `8a91aa3ad27618a8cf3177a251b0af59`，候选 5 个，v_current genres 8 个，1123 enabled=false、weight=0。

## 二、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 627 / 88 | 0.7138 | 0.1227 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 146 / 31 | 0.7157 | 0.1179 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 近窗 v_current 采用量充足，但残量仍高于 0.65；两种达标路径均不成立。

## 三、候选 × 档位统计（14 天累计，操作前池态）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 | 1.40 | 0 | 1 (5.0%) | 3 (15.0%) |
| exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 | 1.17 | 0 | 0 | 0 |
| exp_voice_urban_soft_1107 | red | 1049 / 133 | 0.8266 | 0.0633 | 1.94 | 11 (1.0%) | 677 (64.5%) | 181 (17.3%) |
| exp_voice_urban_soft_1107 | null | 2 / 2 | 0.7493 | 0.0964 | 3.50 | 0 | 1 (50.0%) | 1 (50.0%) |
| exp_voice_urban_soft_1107g | green | 1 / 1 | 0.5300 | 0.4699 | 2.00 | 0 | 0 | 0 |
| exp_xianxia_texture_1123 | green | 65 / 17 | 0.4836 | 0.1565 | 1.86 | 6 (9.2%) | 6 (9.2%) | 10 (15.4%) |
| exp_xianxia_texture_1123 | yellow | 132 / 41 | 0.6403 | 0.1246 | 2.08 | 1 (0.8%) | 39 (29.5%) | 25 (18.9%) |
| exp_xianxia_texture_1123 | red | 339 / 32 | 0.8525 | 0.0718 | 1.85 | 0 | 246 (72.6%) | 56 (16.5%) |
| exp_xianxia_texture_1123 | null | 246 / 136 | 0.8001 | 0.0712 | 1.85 | 3 (1.2%) | 153 (62.2%) | 36 (14.6%) |
| v_current | green | 1149 / 155 | 0.5448 | 0.1774 | 2.03 | 78 (6.8%) | 211 (18.4%) | 226 (19.7%) |
| v_current | yellow | 2214 / 236 | 0.6372 | 0.1421 | 2.00 | 89 (4.0%) | 652 (29.4%) | 399 (18.0%) |
| v_current | red | 2239 / 227 | 0.8312 | 0.0609 | 2.01 | 14 (0.6%) | 1470 (65.7%) | 339 (15.1%) |
| v_current | null | 2039 / 937 | 0.7494 | 0.0876 | 1.84 | 35 (1.7%) | 1024 (50.2%) | 332 (16.3%) |

`exp_voice_urban_1031` 近 14 天无遥测行；`exp_voice_urban_soft_1107g` 仅剩 11-27 的 1 条 green run。

### 题材层统计（候选 targeted genres × book_tier）

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| urban | exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 |
| urban | exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 |
| urban | exp_voice_urban_soft_1107 | red | 1049 / 133 | 0.8266 | 0.0633 |
| urban | exp_voice_urban_soft_1107 | null | 2 / 2 | 0.7493 | 0.0964 |
| urban | v_current | green | 438 / 70 | 0.5422 | 0.1707 |
| urban | v_current | yellow | 861 / 109 | 0.6412 | 0.1488 |
| urban | v_current | red | 414 / 95 | 0.8051 | 0.0725 |
| urban | v_current | null | 955 / 441 | 0.7590 | 0.0801 |
| xianxia | exp_xianxia_texture_1123 | green | 65 / 17 | 0.4836 | 0.1565 |
| xianxia | exp_xianxia_texture_1123 | yellow | 132 / 41 | 0.6403 | 0.1246 |
| xianxia | exp_xianxia_texture_1123 | red | 339 / 32 | 0.8525 | 0.0718 |
| xianxia | exp_xianxia_texture_1123 | null | 246 / 136 | 0.8001 | 0.0712 |
| xianxia | v_current | green | 47 / 10 | 0.5201 | 0.1495 |
| xianxia | v_current | yellow | 84 / 21 | 0.6319 | 0.1351 |
| xianxia | v_current | red | 90 / 20 | 0.8477 | 0.0445 |
| xianxia | v_current | null | 118 / 71 | 0.7899 | 0.0579 |

## 四、判定与动作

### 1. exp_xianxia_texture_1123：连续两期平局，自动退役

| 档位 | exp / vc runs | exp / vc books | Δbest | Δdrop | 样本门槛 |
|---|---:|---:|---:|---:|---|
| green | 65 / 47 | 17 / 10 | −0.0365 | +0.0070 | vc runs 47 <50，不可判定 |
| yellow | 132 / 84 | 41 / 21 | +0.0084 | −0.0105 | 双过 |
| red | 339 / 90 | 32 / 20 | +0.0048 | +0.0273 | 双过 |
| null | 246 / 118 | 136 / 71 | +0.0102 | +0.0133 | 双过 |

可判定层（yellow/red/null，共 717 个 exp run）按 runs 加权：

- 净 Δavg_best = (132×0.0084 + 339×0.0048 + 246×0.0102) / 717 = **+0.0073**
- 净 Δavg_drop = (132×−0.0105 + 339×0.0273 + 246×0.0133) / 717 = **+0.0155**

无任何可判定层越熔断线；净效应 |Δbest| = 0.0073、|Δdrop| = 0.0155，均 < 0.02，属于平局。上期（12-08）同候选净效应为 +0.0137 / +0.0009，同样 < 0.02 且无触发——**连续两期「样本足 + 无触发 + 平局」成立，执行退役**。

动作（一次 RPC）：
- `exp_xianxia_texture_1123`：enabled=false、weight=0，条目保留
- `v_current`：摘除 xianxia 8 词（玄幻、修仙、仙侠、练气、筑基、宗门、剑修、逆天），只保留 urban 8 词；weight = max(0.1, 1 − 0.7) = 0.3，enabled=true
- 其他候选 instruction 逐字节透传，md5 全部核对一致

### 2. exp_voice_urban_soft_1107（urban red）：轻微不利，继续观察

同层对比：Δavg_best = 0.8266 − 0.8051 = **+0.0215**；Δavg_drop = 0.0633 − 0.0725 = **−0.0092**。样本 1049 / 133 本，基线 414 / 95 本，均过门槛。

- 熔断：+0.0215 < +0.05；−0.0092 > −0.03，未越线
- 轮换：候选不占优，不轮换
- 退役：本期 |Δbest| = 0.0215 > 0.02，不是平局；上期 |Δbest| = 0.0217 也不是平局，**连续两期平局条件不成立**
- 动作：weight 0.7、enabled=true 不动

### 3. 已退役候选

- `exp_voice_urban_soft_1107g`：保持 enabled=false、weight=0；窗口内仅剩 1 条 green run。
- `exp_voice_urban_1031`：保持退役存档；近 14 天无 run。

### 4. 新候选发起（PR-C）：检查时仍被受试群体上限阻断

PR-C 检查发生在退役之前，当时活跃实验 2 个：1107（urban red）与 1123（xianxia 全档）。

| 格子 | 14 天 runs / books | avg_best | 活跃实验覆盖 | 新候选会相交的活跃实验 | 结论 |
|---|---:|---:|---|---|---|
| urban red | 1544 / 155（urban 组） | 0.8219 | 1107 | — | 已有实验 |
| xianxia red | 630 / 44（xianxia 组） | 0.8255 | 1123 | — | 已有实验 |
| history red | 754 / 59 | 0.8503 | 无 | 1107（red 重叠）+ 1123（全档重叠）= 2 | 高残量，但相交活跃数 2，不满足 <2 |
| history null | 465 / 222 | 0.7577 | 无 | 默认全档与 2 个活跃实验相交 | 同上，null 不能单独定向 |
| scifi red | 402 / 31 | 0.8602 | 无 | 1107 + 1123 = 2 | 高残量，但相交活跃数 2，不满足 <2 |
| scifi null | 198 / 100 | 0.7498 | 无 | 默认全档与 2 个活跃实验相交 | 同上 |
| history yellow | 455 / 52 | 0.6435 | 无 | 1（1123） | avg_best < 0.70 |
| scifi yellow | 225 / 32 | 0.6574 | 无 | 1（1123） | avg_best < 0.70 |

按步骤顺序，PR-C 在 PR-D 之前检查，当时活跃仍为 2，故**本期不起草、不下发**。1123 退役后活跃降至 1，容量已腾出；下一期（12-14）优先从 history red / scifi red 中选一个发起，届时按 PR-C 起草管线补证据与基座。

### 5. 自动收割（PR-F）：无

- 1123 两期均为平局，不是胜者，不收割。
- 1107 urban red 轻微不利，未越轮换线。
- 本期无收割 PR。

## 五、写库验证

本期执行一次逻辑变更（1123 退役 + v_current 摘词），共两次 `admin_set_zhuque_optimization` 调用：

1. 第一次写入完成退役与摘词；`v_current` 权重按公式算得 `0.30000000000000004`（JS 浮点噪声，数值等价但不够干净）。
2. 第二次写入仅把 `v_current.weight` 归整为 `0.3`，其余字段逐字节不变。

读回验证（`app_settings` 与 `public.get_zhuque_optimization()` 一致）：

- `exp_xianxia_texture_1123`：weight=0、enabled=false、tiers=[]、genres 8 词保留、instruction md5 `e1b84d4cf410d03d62d570451c16c78e`
- `v_current`：weight=0.3、enabled=true、genres 8 词（urban）、instruction 为空、md5 `d41d8cd98f00b204e9800998ecf8427e`
- 其他候选 weight/enabled/tiers/genres 与 instruction md5 均未变
- 候选 5 个、telemetry_enabled=true、weight 全部在 [0,1]

## 六、与上期对比（2026-12-08 → 2026-12-11）

1. **1123 从上期「green 危险」转为本期「green 改善」**：上期 green Δbest +0.1402 / Δdrop −0.0352；本期 −0.0365 / +0.0070。窗口滚动后方向反转，说明该层极不稳定；本期按可判定层净效应连续两期平局退役。
2. **1123 池级净效应连续两期落在平局带**：上期 +0.0137 / +0.0009，本期 +0.0073 / +0.0155，均 <0.02。
3. **1107 red 连续两期轻微不利**：上期 +0.0217 / −0.0092，本期 +0.0215 / −0.0092；未越熔断线，继续观察。
4. **采用信号仍不达标**：24h v_current avg_best 0.7138（上期 0.6963，变差），12h 0.7157（上期 0.7826，改善但仍高于 0.65）。
5. **池态变化**：1123 退役、v_current 摘除 xianxia 8 词，池内活跃实验从 2 降至 1（1107 urban red）。

## 七、提示性待办

- 最近一期三天复盘（`analysis_summary.json`，12-11 14:30 刷新）：chapters clean **26846**、screenplay episodes clean **7745**、fewshot **3359**。
- **下一期优先发起新候选**：1123 退役后活跃实验仅 1 个，history red（0.8503 / 59 本）与 scifi red（0.8602 / 31 本）的高残量格子均已解锁；按 PR-C 管线从两者中选一个，预计 id `exp_history_*_1214` 或 `exp_scifi_*_1214`，需同步给 v_current 追加对应 genres。
- 1107 red 连续两期略微不利（+0.0215 / +0.0217），距熔断线 Δbest 还差 0.0285、Δdrop 还差 0.0208；若继续恶化，优先按熔断处理。
- 1123 文本保留在池内作退役记账；其玄幻声口结论已记录为「两期平局」，未达收割条件。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-11",
  "pool": [
    { "id": "v_current", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0.7, "enabled": true },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false }
  ],
  "telemetry": [
    { "candidate": "exp_voice_urban_soft_1107", "tier": "green", "runs": 20, "avgBest": 0.4499, "avgDrop": 0.1624 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "yellow", "runs": 6, "avgBest": 0.49, "avgDrop": 0.1843 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 1049, "avgBest": 0.8266, "avgDrop": 0.0633 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": null, "runs": 2, "avgBest": 0.7493, "avgDrop": 0.0964 },
    { "candidate": "exp_voice_urban_soft_1107g", "tier": "green", "runs": 1, "avgBest": 0.53, "avgDrop": 0.4699 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 65, "avgBest": 0.4836, "avgDrop": 0.1565 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 132, "avgBest": 0.6403, "avgDrop": 0.1246 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 339, "avgBest": 0.8525, "avgDrop": 0.0718 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 246, "avgBest": 0.8001, "avgDrop": 0.0712 },
    { "candidate": "v_current", "tier": "green", "runs": 1149, "avgBest": 0.5448, "avgDrop": 0.1774 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2214, "avgBest": 0.6372, "avgDrop": 0.1421 },
    { "candidate": "v_current", "tier": "red", "runs": 2239, "avgBest": 0.8312, "avgDrop": 0.0609 },
    { "candidate": "v_current", "tier": null, "runs": 2039, "avgBest": 0.7494, "avgDrop": 0.0876 }
  ]
}
```