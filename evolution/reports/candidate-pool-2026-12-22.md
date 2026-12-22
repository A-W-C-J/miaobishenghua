# 朱雀修订池数据优化报告（2026-12-22）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），近 14 天统计 + 自动判定
- 统计窗口：DB `now() = 2026-12-22 01:29:14 UTC`（即 12-08 01:29 UTC → 12-22 01:29 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.0（PR-C/D/F + 新铁律）、`zhuque-system` 数据口径
- **本期结论：history 新臂转为平局首期，无动作；PR-C 触发格子存在（scifi red），但运行手册与现行客户端已脱节——`V_CURRENT_INSTRUCTION` 已从 origin/main 删除，现行代码会弃用旧全章候选指令，故本期不起草、不下发。无写库、无收割。**

## 一、配置现状与人工干预核对

`updated_at = 2026-12-17 02:01:21 UTC`，与上期自动写入时点一致；自上期后未变动，**无人工干预**。配置 md5 `3e9791e84bd0663420a7ecfa4ae402e9`，候选 6 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.7 | true | [] | history 7 | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0 | false | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 12-17 平局退役 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |
| exp_history_texture_1214 | 0.3 | true | red | history 7 | `b16515911315d62cb2c18a813de4df12` | 12-14 下发，本期第二份数据 |

铁律检查：候选 6 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.7；telemetry_enabled=true。

## 二、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 714 / 91 | 0.7522 | 0.0674 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 344 / 43 | 0.7049 | 0.0843 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 两种达标路径均不成立；24h 残量比上期 0.6965 更差。

## 三、候选 × 档位统计（14 天累计）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_history_texture_1214 | red | 154 / 32 | 0.8167 | 0.0715 | 2.08 | 3 (1.9%) | 103 (66.9%) | 14 (9.1%) |
| exp_voice_urban_soft_1107 | red | 695 / 89 | 0.7968 | 0.0791 | 1.90 | 10 (1.4%) | 402 (57.8%) | 61 (8.8%) |
| exp_xianxia_texture_1123 | green | 34 / 6 | 0.4866 | 0.1413 | 2.18 | 4 (11.8%) | 3 (8.8%) | 5 (14.7%) |
| exp_xianxia_texture_1123 | yellow | 42 / 12 | 0.5335 | 0.1215 | 2.40 | 1 (2.4%) | 7 (16.7%) | 3 (7.1%) |
| exp_xianxia_texture_1123 | red | 24 / 8 | 0.9023 | 0.0464 | 2.42 | 0 | 19 (79.2%) | 3 (12.5%) |
| exp_xianxia_texture_1123 | null | 58 / 34 | 0.8294 | 0.0647 | 2.10 | 1 (1.7%) | 41 (70.7%) | 5 (8.6%) |
| v_current | green | 1213 / 159 | 0.5487 | 0.1582 | 1.74 | 55 (4.5%) | 222 (18.3%) | 160 (13.2%) |
| v_current | yellow | 2364 / 236 | 0.6438 | 0.1273 | 1.88 | 79 (3.3%) | 718 (30.4%) | 323 (13.7%) |
| v_current | red | 2920 / 266 | 0.8232 | 0.0626 | 2.00 | 24 (0.8%) | 1845 (63.2%) | 276 (9.5%) |
| v_current | null | 2461 / 1052 | 0.7469 | 0.0824 | 1.88 | 31 (1.3%) | 1219 (49.5%) | 252 (10.2%) |

`exp_voice_urban_1031`、`exp_voice_urban_soft_1107g` 近 14 天无遥测行；1107 与 1123 在退役后均无新增 run。

### 题材层统计

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| history | exp_history_texture_1214 | red | 154 / 32 | 0.8167 | 0.0715 |
| history | v_current | red | 553 / 56 | 0.8126 | 0.0681 |
| history | v_current | green | 228 / 24 | 0.5188 | 0.1745 |
| history | v_current | yellow | 317 / 41 | 0.6612 | 0.1340 |
| history | v_current | null | 547 / 223 | 0.7878 | 0.0718 |
| scifi | v_current | red | 388 / 39 | 0.8775 | 0.0475 |
| scifi | v_current | green | 173 / 24 | 0.5669 | 0.1471 |
| scifi | v_current | yellow | 201 / 25 | 0.6190 | 0.1298 |
| scifi | v_current | null | 423 / 179 | 0.7369 | 0.0793 |

## 四、判定与动作

### 1. exp_history_texture_1214（history red）：平局首期，不动

同层对比：Δavg_best = 0.8167 − 0.8126 = **+0.0041**；Δavg_drop = 0.0715 − 0.0681 = **+0.0034**。样本 154 / 32 本，基线 553 / 56 本，双过门槛。

- 熔断：未越线
- 轮换：净 Δbest +0.0041、净 Δdrop +0.0034，均未达轮换线
- 退役：本期 |Δ| 双 < 0.02，但上期（12-17）Δbest −0.0125、Δdrop +0.0293，drop 未落平局带；**连续两期平局不成立**
- 动作：weight 0.3、enabled=true 不动

### 2. 退役候选

- `exp_voice_urban_soft_1107`：12-17 已退役，本期无新增 run，保持 enabled=false、weight=0。
- `exp_xianxia_texture_1123`：12-11 已退役，本期无新增 run，保持 enabled=false、weight=0。
- `exp_voice_urban_1031`、`exp_voice_urban_soft_1107g`：保持退役存档。

### 3. 新候选发起（PR-C）：触发条件成立，但基座与现行客户端脱节，阻断

**格子检查**：scifi red 近 14 天 466 run / 44 本，avg_best **0.8716** ≥ 0.70；scifi 组无 enabled 的非 v_current 候选。当前活跃实验仅 history red 1 个，新 scifi red 与它仅在 red 档相交，相交活跃数 = 1 < 2；全局活跃 1 → 2，≤3。**a/b 条件成立。**

**阻断原因（仓库事实）**：
- `origin/main:apps/desktop/src/services/zhuque-revise.ts` 已不存在 `V_CURRENT_INSTRUCTION`，PR-C 指定的基座无法提取。
- 现行 `buildZhuqueRevisionNotesWithStrategy` 只做残留段修订，并用正则 `/全章|全文|每段|统一文风|重写引擎|纹理改造|首段|章末|推倒重写/` 弃用旧版全章候选指令。
- 当前 history 候选文本含「深度重写引擎」「每段」「全章」「纹理改造」等词，按现行代码会被**整段弃用**，只保留公共残留段基底。因此 history 候选的 candidate_id 遥测不再等于候选文本 A/B；继续按旧手册起草 scifi 候选会重蹈覆辙。

动作：**本期不起草、不下发 scifi 候选，不修改生产配置。** 这是运行手册与客户端实现脱节导致的硬阻断，不是触发条件不足。

### 4. 自动收割（PR-F）：无

- history 新臂未越轮换线，且只有一期可判定数据
- 其余候选已退役或无新增数据
- 本期无收割 PR

## 五、写库验证

本期无 PR-D 动作、PR-C 被实现脱节阻断、PR-F 无胜者，**未调用 `admin_set_zhuque_optimization`，生产配置保持不变**。

只读核验：`updated_at` 仍为 2026-12-17 02:01:21 UTC，配置 md5 `3e9791e84bd0663420a7ecfa4ae402e9`；候选 6 个、v_current weight 0.7、history 候选 weight 0.3、其余四条退役、telemetry_enabled=true。

## 六、与上期对比（2026-12-17 → 2026-12-22）

1. **history 新臂由上期「接近轮换」转为平局**：上期 Δbest −0.0125 / Δdrop +0.0293，本期 +0.0041 / +0.0034；连续两期平局不成立，不退役。
2. **采用信号变差**：24h v_current avg_best 0.7522（上期 0.6965），12h 0.7049（上期 0.6899）；仍高于 0.65。
3. **PR-C 从「下期可发起」变为「实现脱节阻断」**：scifi red 残量升高到 0.8716 / 44 本，但旧基座已删除、旧候选文本会被现行客户端弃用。
4. **配置无变化**：updated_at 与 md5 均与上期相同。
5. **三天复盘已在本期刷新**（12-22 09:29 本地时间）：chapters clean 33182、episodes clean 8924、fewshot 3885。

## 七、提示性待办

- **最高优先级：修正运行手册与客户端实现的一致性**。现行客户端只接受残留段策略，PR-C 仍按已删除的全章基座起草；在手册更新前，任何新候选都可能被静默弃用。建议下一步把 PR-C 基座改为 `TARGETED_RESIDUAL_INSTRUCTION`，并增加「候选文本必须通过弃用正则」的装配校验；这属于规则修订，需先更新手册再恢复自动起草。
- history 新臂下期若继续平局，将满足连续两期平局退役；但鉴于现行客户端会弃用其文本，建议在手册修复前暂不把该数据当作候选文本有效性的证据。
- scifi red 仍为最高残量格子（0.8716 / 44 本），手册修复后优先发起。
- 1107 退役后的 urban red 残量（约 0.80）仍无活跃实验，优先级低于 scifi red。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-22",
  "pool": [
    { "id": "v_current", "weight": 0.7, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false },
    { "id": "exp_history_texture_1214", "weight": 0.3, "enabled": true }
  ],
  "telemetry": [
    { "candidate": "exp_history_texture_1214", "tier": "red", "runs": 154, "avgBest": 0.8167, "avgDrop": 0.0715 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 695, "avgBest": 0.7968, "avgDrop": 0.0791 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 34, "avgBest": 0.4866, "avgDrop": 0.1413 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 42, "avgBest": 0.5335, "avgDrop": 0.1215 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 24, "avgBest": 0.9023, "avgDrop": 0.0464 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 58, "avgBest": 0.8294, "avgDrop": 0.0647 },
    { "candidate": "v_current", "tier": "green", "runs": 1213, "avgBest": 0.5487, "avgDrop": 0.1582 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2364, "avgBest": 0.6438, "avgDrop": 0.1273 },
    { "candidate": "v_current", "tier": "red", "runs": 2920, "avgBest": 0.8232, "avgDrop": 0.0626 },
    { "candidate": "v_current", "tier": null, "runs": 2461, "avgBest": 0.7469, "avgDrop": 0.0824 }
  ]
}
```