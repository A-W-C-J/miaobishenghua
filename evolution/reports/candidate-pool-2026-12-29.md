# 朱雀修订候选池数据优化报告（2026-12-29）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），v2.1 候选契约预检 + 近 14 天统计
- 统计窗口：DB `now() = 2026-12-29 02:00:53 UTC`（即 12-15 02:00 UTC → 12-29 02:00 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.1.0（候选兼容性预检 + PR-C/D/F）、`zhuque-system`
- **本期结论：兼容性预检无 incompatible；scifi 与 history 新臂方向仍不利但样本不足，均不触发熔断；PR-C 无新格子，PR-F 无胜者。生产配置未改动。**

## 一、候选兼容性预检（v2.1）

当前配置导出到 `/tmp/zhuque-optimization-2026-12-29.json`，运行：

```bash
node apps/desktop/scripts/zhuque-candidate-contract.mjs audit /tmp/zhuque-optimization-2026-12-29.json
```

结果：`{"checked":8,"incompatible":[]}`。本期无兼容性退役动作；旧 `exp_history_texture_1214` 继续按 12-23 预检结果保持禁用，其历史 run 排除判定。

## 二、配置现状与人工干预核对

`updated_at = 2026-12-26 02:02:51 UTC`，与上期一致；自上期后未变动，**无人工干预**。配置 md5 `bfb6e80b8b3a65eca663373e20d9ea44`，候选 8 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.7 | true | [] | scifi 6 + history 7（13） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_history_texture_1214 | 0 | false | red | history 7 | `b16515911315d62cb2c18a813de4df12` | 12-23 预检退役 |
| exp_history_texture_1226 | 0.3 | true | red | history 7 | `02643dcec427f36b50e171de81f5d3f2` | 12-26 下发，样本不足 |
| exp_scifi_texture_1223 | 0.3 | true | red | scifi 6 | `5e8bd4bc5ac22b91a6bd01ba17d2a40b` | 12-23 下发，样本不足 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0 | false | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 12-17 平局退役 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |

铁律：候选 8 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.7；telemetry_enabled=true；audit 无 incompatible。

## 三、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 582 / 110 | 0.7536 | 0.0541 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 230 / 32 | 0.7575 | 0.0488 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 两种达标路径均不成立。

## 四、有效候选遥测统计（近 14 天，排除旧契约 history 候选）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_history_texture_1226 | red | 11 / 2 | 0.8929 | 0.0255 | 1.64 | 0 | 9 (81.8%) | 0 |
| exp_history_texture_1226 | null | 1 / 1 | 0.9999 | 0.0000 | 2.00 | 0 | 1 (100%) | 0 |
| exp_scifi_texture_1223 | red | 27 / 6 | 0.9656 | 0.0026 | 1.44 | 0 | 26 (96.3%) | 2 (7.4%) |
| exp_voice_urban_soft_1107 | red | 131 / 30 | 0.7752 | 0.0878 | 2.11 | 3 (2.3%) | 68 (51.9%) | 9 (6.9%) |
| v_current | green | 1023 / 99 | 0.5688 | 0.1486 | 1.70 | 56 (5.5%) | 209 (20.4%) | 129 (12.6%) |
| v_current | yellow | 1750 / 150 | 0.6328 | 0.1231 | 1.85 | 48 (2.7%) | 487 (27.8%) | 246 (14.1%) |
| v_current | red | 2127 / 180 | 0.8321 | 0.0558 | 2.01 | 21 (1.0%) | 1392 (65.4%) | 205 (9.6%) |
| v_current | null | 4581 / 972 | 0.7447 | 0.0680 | 1.66 | 52 (1.1%) | 2207 (48.2%) | 495 (10.8%) |

`exp_history_texture_1214` 历史 run 继续排除；其余退役候选近窗无新增 run。

### 题材层统计

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| history | exp_history_texture_1226 | red | 11 / 2 | 0.8929 | 0.0255 |
| history | v_current | red | 434 / 34 | 0.8441 | 0.0494 |
| history | 全池（有效） | red | 452 / 35 | 0.8458 | 0.0484 |
| history | v_current | green | 304 / 16 | 0.5642 | 0.1444 |
| history | v_current | yellow | 203 / 25 | 0.6318 | 0.1076 |
| history | v_current | null | 942 / 185 | 0.7985 | 0.0533 |
| scifi | exp_scifi_texture_1223 | red | 27 / 6 | 0.9656 | 0.0026 |
| scifi | v_current | red | 356 / 28 | 0.8905 | 0.0462 |
| scifi | 全池（有效） | red | 387 / 28 | 0.8932 | 0.0430 |
| scifi | v_current | green | 239 / 16 | 0.6355 | 0.0995 |
| scifi | v_current | yellow | 186 / 16 | 0.6102 | 0.1340 |
| scifi | v_current | null | 782 / 156 | 0.7611 | 0.0614 |
| urban | 全池（有效） | red | 1014 / 83 | 0.8381 | 0.0621 |

## 五、判定与动作

### 1. exp_scifi_texture_1223（scifi red）：方向仍危险，样本不足，不动作

同层对比：Δavg_best = 0.9656 − 0.8905 = **+0.0751**；Δavg_drop = 0.0026 − 0.0462 = **−0.0436**。方向继续同时越过熔断双线（+0.05 / −0.03），但实验臂仅 27 run / 6 本，未达到 50 run / 8 本门槛；基线 356 / 28 本已达标。

- 熔断：**不执行**，样本不足只报告
- 轮换 / 退役：不适用
- 动作：weight 0.3、enabled=true 不动
- 距离门槛：还差 23 run、2 本；若样本补足后方向保持，将直接触发保护性熔断

### 2. exp_history_texture_1226（history red）：方向不利，样本不足，不动作

同层对比：Δavg_best = 0.8929 − 0.8441 = **+0.0488**；Δavg_drop = 0.0255 − 0.0494 = **−0.0239**。实验臂 11 run / 2 本，基线 434 / 34 本；两侧门槛均未满足。

- 熔断 / 轮换 / 退役：不执行
- 动作：weight 0.3、enabled=true 不动
- 距离门槛：还差 39 run、6 本；当前方向不利但样本量不足以判定

### 3. 退役候选

- `exp_history_texture_1214`：12-23 预检退役，历史 run 无效，不参与判定
- `exp_voice_urban_soft_1107`、`exp_voice_urban_soft_1107g`、`exp_xianxia_texture_1123`、`exp_voice_urban_1031`：保持退役存档，无新增 run

### 4. 新候选发起（PR-C）：无新格子

当前活跃实验 2 个：scifi red 与 history red。

- history red：已有 enabled 候选，不触发。
- scifi red：已有 enabled 候选，不触发。
- urban red：1014 run / 83 本，avg_best 0.8381，无 enabled urban 候选；但新 urban red 会与 scifi red、history red 两个活跃实验按 red 档相交，相交活跃数 = 2，不满足 <2。
- 其他高残量 red 题材（修仙、悬疑、灵异、末世、权谋、重生等）同样会与两个 red 活跃实验相交，均被阻断。
- green/yellow 中 avg_best ≥0.70 的单元格要么落在已覆盖的 history/scifi 组内（争霸、历史、军事、惊悚、末世、游戏、科幻），要么样本极小，不满足「高残量无实验格子」的组级条件。

**本期不起草、不下发新候选。**

### 5. 自动收割（PR-F）：无

- scifi 未过样本门槛，不能判定胜者
- history 未过样本门槛，不能判定胜者
- 本期无收割 PR

## 六、写库验证

本期无 PR-D 动作、PR-C 无新格子、PR-F 无胜者，**未调用 `admin_set_zhuque_optimization`，生产配置保持不变**。

只读核验：`updated_at` 仍为 2026-12-26 02:02:51 UTC，配置 md5 `bfb6e80b8b3a65eca663373e20d9ea44`；候选 8 个、v_current weight 0.7、scifi/history 两臂各 0.3、其余退役、telemetry_enabled=true；audit 无 incompatible。

## 七、与上期对比（2026-12-26 → 2026-12-29）

1. **scifi 方向继续不利但仍未过门槛**：上期 16 run/4 本，本期 27/6；Δbest +0.1021 → +0.0751，Δdrop −0.0431 → −0.0436。还差 23 run/2 本。
2. **history 新臂首份数据方向不利**：11 run/2 本，Δbest +0.0488、Δdrop −0.0239；样本不足，不动作。
3. **PR-C 无新格子**：两个 red 活跃实验阻断所有高残量 red 题材；green/yellow 高残量单元格已被现有组覆盖或样本极小。
4. **配置无变化**：updated_at 与 md5 均与上期相同。
5. **采用信号仍未达标**：24h v_current 0.7536（上期 0.7367，变差），12h 0.7575（上期 0.7681，略改善但仍 >0.65）。
6. **三天复盘已刷新**（12-29 09:15）：chapters clean 37213、episodes clean 9544、fewshot 4267。

## 八、提示性待办

- **第一优先级：scifi 新臂样本补足后的熔断复核**。当前方向已双越熔断线；还差 23 run / 2 本，若方向保持，下期按保护性熔断立即停用，不等确认期。
- history 新臂还差 39 run / 6 本；当前方向不利，补足后重点看是否触发熔断。
- 两个 red 活跃实验同时存在期间，新候选只能考虑与 history/scifi 都不相交且非 red 的题材格子；当前没有满足条件的组级高残量格子。
- 采用信号近窗仍高于 0.65，继续观察。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-29",
  "pool": [
    { "id": "v_current", "weight": 0.7, "enabled": true },
    { "id": "exp_history_texture_1214", "weight": 0, "enabled": false },
    { "id": "exp_history_texture_1226", "weight": 0.3, "enabled": true },
    { "id": "exp_scifi_texture_1223", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false }
  ],
  "telemetry": [
    { "candidate": "exp_history_texture_1226", "tier": "red", "runs": 11, "avgBest": 0.8929, "avgDrop": 0.0255 },
    { "candidate": "exp_history_texture_1226", "tier": null, "runs": 1, "avgBest": 0.9999, "avgDrop": 0 },
    { "candidate": "exp_scifi_texture_1223", "tier": "red", "runs": 27, "avgBest": 0.9656, "avgDrop": 0.0026 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 131, "avgBest": 0.7752, "avgDrop": 0.0878 },
    { "candidate": "v_current", "tier": "green", "runs": 1023, "avgBest": 0.5688, "avgDrop": 0.1486 },
    { "candidate": "v_current", "tier": "yellow", "runs": 1750, "avgBest": 0.6328, "avgDrop": 0.1231 },
    { "candidate": "v_current", "tier": "red", "runs": 2127, "avgBest": 0.8321, "avgDrop": 0.0558 },
    { "candidate": "v_current", "tier": null, "runs": 4581, "avgBest": 0.7447, "avgDrop": 0.068 }
  ]
}
```