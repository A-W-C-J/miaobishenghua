# 朱雀候选池数据优化报告（2026-12-08）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），只读统计 + 按规则判定；本期无写库动作
- 统计窗口：近 14 天，DB `now() = 2026-12-08 05:25:10 UTC`（即 11-24 05:25 UTC → 12-08 05:25 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.0（PR-C/D/F + 新铁律）、`zhuque-system` 数据口径
- **本期结论：无熔断、无轮换、无退役、无新候选、无收割。1123 green 方向已双越熔断线但基线样本不足（vc 25 run / 7 本），下期优先复核；1123 red 本期由改善转为轻微不利，进一步说明不能按单层轮换。**

## 一、配置现状与人工干预核对

`updated_at = 2026-11-28 02:02:31 UTC`，与上期报告一致；自上期（12-01）后未变动，**无人工干预**。配置全文 md5 `19e53f3ae47f6f849967e48eeaf35851`。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.3 | true | [] | urban 8 + xianxia 8（共 16） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂，指令为空 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0.7 | true | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | red 常驻臂 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 上期熔断退役 |
| exp_xianxia_texture_1123 | 0.3 | true | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 玄幻实验臂 |

完整性：候选 5 ≤ 12；weight 均在 [0,1]；v_current 在池且 enabled=true、weight=0.3 ≥ 0.1；telemetry_enabled=true。1123 指令 md5 与 `candidate-draft-exp_xianxia_texture_1123.md` 一致。`public.get_zhuque_optimization()` 与 `app_settings` 读回一致。

## 二、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 574 / 88 | 0.6963 | 0.1104 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 191 / 39 | 0.7826 | 0.0722 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 近窗 v_current 采用量足够，但残量高于 0.65；12h 窗口比 24h 更差，暂不解读为趋势，只作读数记录。

## 三、候选 × 档位统计（14 天累计）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 | 1.40 | 0 | 1 (5.0%) | 3 (15.0%) |
| exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 | 1.17 | 0 | 0 | 0 |
| exp_voice_urban_soft_1107 | red | 1057 / 145 | 0.8267 | 0.0647 | 1.91 | 13 (1.2%) | 691 (65.4%) | 220 (20.8%) |
| exp_voice_urban_soft_1107 | null | 2 / 2 | 0.7493 | 0.0964 | 3.50 | 0 | 1 (50.0%) | 1 (50.0%) |
| exp_voice_urban_soft_1107g | green | 60 / 24 | 0.6374 | 0.1519 | 1.73 | 5 (8.3%) | 16 (26.7%) | 13 (21.7%) |
| exp_voice_urban_soft_1107g | red | 6 / 1 | 0.9999 | 0.0000 | 1.00 | 0 | 6 (100%) | 0 |
| exp_xianxia_texture_1123 | green | 50 / 15 | 0.6017 | 0.1294 | 1.70 | 2 (4.0%) | 15 (30.0%) | 10 (20.0%) |
| exp_xianxia_texture_1123 | yellow | 152 / 41 | 0.6848 | 0.1271 | 1.78 | 1 (0.7%) | 56 (36.8%) | 33 (21.7%) |
| exp_xianxia_texture_1123 | red | 354 / 38 | 0.8401 | 0.0732 | 1.82 | 0 | 249 (70.3%) | 63 (17.8%) |
| exp_xianxia_texture_1123 | null | 241 / 125 | 0.7903 | 0.0722 | 1.76 | 2 (0.8%) | 144 (59.8%) | 42 (17.4%) |
| v_current | green | 1231 / 157 | 0.5486 | 0.1710 | 2.01 | 95 (7.7%) | 240 (19.5%) | 271 (22.0%) |
| v_current | yellow | 2212 / 240 | 0.6445 | 0.1384 | 1.97 | 78 (3.5%) | 666 (30.1%) | 464 (21.0%) |
| v_current | red | 2227 / 233 | 0.8444 | 0.0542 | 1.97 | 16 (0.7%) | 1528 (68.6%) | 394 (17.7%) |
| v_current | null | 2039 / 931 | 0.7494 | 0.0860 | 1.81 | 36 (1.8%) | 1029 (50.5%) | 390 (19.1%) |

`exp_voice_urban_1031` 近 14 天无遥测行。`exp_voice_urban_soft_1107g` 全部 run 都在 urban 组，数值同总表。

### 题材层统计（候选 targeted genres × book_tier）

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| urban | exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 |
| urban | exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 |
| urban | exp_voice_urban_soft_1107 | red | 1057 / 145 | 0.8267 | 0.0647 |
| urban | exp_voice_urban_soft_1107 | null | 2 / 2 | 0.7493 | 0.0964 |
| urban | v_current | green | 431 / 74 | 0.5376 | 0.1681 |
| urban | v_current | yellow | 985 / 118 | 0.6469 | 0.1414 |
| urban | v_current | red | 412 / 102 | 0.8050 | 0.0739 |
| urban | v_current | null | 982 / 453 | 0.7586 | 0.0763 |
| xianxia | exp_xianxia_texture_1123 | green | 50 / 15 | 0.6017 | 0.1294 |
| xianxia | exp_xianxia_texture_1123 | yellow | 152 / 41 | 0.6848 | 0.1271 |
| xianxia | exp_xianxia_texture_1123 | red | 354 / 38 | 0.8401 | 0.0732 |
| xianxia | exp_xianxia_texture_1123 | null | 241 / 125 | 0.7903 | 0.0722 |
| xianxia | v_current | green | 25 / 7 | 0.4615 | 0.1646 |
| xianxia | v_current | yellow | 66 / 16 | 0.7111 | 0.1102 |
| xianxia | v_current | red | 87 / 17 | 0.8159 | 0.0748 |
| xianxia | v_current | null | 82 / 49 | 0.7669 | 0.0778 |

## 四、判定与动作

### 1. exp_voice_urban_soft_1107（urban red）：轻微不利，未越熔断线

同层对比：Δavg_best = 0.8267 − 0.8050 = **+0.0217**；Δavg_drop = 0.0647 − 0.0739 = **−0.0092**。样本 1057 run / 145 本，基线 412 run / 102 本，均过门槛。

- 熔断：Δbest +0.0217 < +0.05；Δdrop −0.0092 > −0.03，未越线
- 轮换：候选不占优，不轮换
- 退役：本期 |Δbest| = 0.0217 > 0.02，**不算平局**；上期的平局不计入连续两期
- 动作：weight 0.7、enabled=true 不动

### 2. exp_xianxia_texture_1123：green 方向已双越熔断线，但基线样本不足

| 档位 | exp / vc runs | exp / vc books | Δbest | Δdrop | 样本门槛 | 单层结论 |
|---|---:|---:|---:|---:|---|---|
| green | 50 / 25 | 15 / 7 | **+0.1402** | **−0.0352** | exp 过；vc runs 25 <50、books 7 <8 | 方向双越熔断线，但对照样本不足，**不执行** |
| yellow | 152 / 66 | 41 / 16 | −0.0263 | +0.0169 | 双过 | 改善，未越轮换线 |
| red | 354 / 87 | 38 / 17 | +0.0242 | −0.0016 | 双过 | 轻微不利，未越熔断线 |
| null | 241 / 82 | 125 / 49 | +0.0234 | −0.0056 | 双过 | 轻微不利，未越熔断线 |

可判定层（yellow/red/null，共 747 个 exp run）按 runs 加权：

- 净 Δavg_best = (152×−0.0263 + 354×0.0242 + 241×0.0234) / 747 = **+0.0137**
- 净 Δavg_drop = (152×0.0169 + 354×−0.0016 + 241×−0.0056) / 747 = **+0.0009**

净效应未达轮换线（best ≤ −0.05 / drop ≥ +0.03），也无任何可判定层越熔断线，故**不动权重、不退役**。green 层是最危险的一层：一旦 vc 样本补到 50 run / 8 本且方向保持，将直接触发熔断（当前 Δbest 已超线 0.0902、Δdrop 已超线 0.0052）。

### 3. 已退役候选

- `exp_voice_urban_soft_1107g`：保持 enabled=false、weight=0；最后 run 11-27，无新增信号。
- `exp_voice_urban_1031`：保持退役存档；近 14 天无 run。

### 4. 新候选发起（PR-C）：有高残量格子，仍受受试群体上限阻断

全局活跃实验 2 / 3：urban red（1107）与 xianxia 全档（1123）。

| 格子 | 14 天 runs / books | avg_best | 活跃实验覆盖 | 新候选会相交的活跃实验 | 结论 |
|---|---:|---:|---|---|---|
| urban red | 1544 / 155（urban 组） | 0.8219 | 1107 | — | 已有实验，不发起 |
| xianxia red | 630 / 44（xianxia 组） | 0.8255 | 1123 | — | 已有实验，不发起 |
| history red | 754 / 59 | 0.8503 | 无 | 1107（red 重叠）+ 1123（全档重叠）= 2 | 触发残量条件，但相交活跃数 2，不满足 <2 |
| history null | 465 / 222 | 0.7577 | 无 | 默认全档会与 2 个活跃实验相交 | 同上，且 null 不能单独定向 |
| scifi red | 402 / 31 | 0.8602 | 无 | 1107 + 1123 = 2 | 触发残量条件，但相交活跃数 2，不满足 <2 |
| scifi null | 198 / 100 | 0.7498 | 无 | 默认全档会与 2 个活跃实验相交 | 同上 |
| history yellow | 455 / 52 | 0.6435 | 无 | 1（1123） | avg_best < 0.70，不触发 |
| scifi yellow | 225 / 32 | 0.6574 | 无 | 1（1123） | avg_best < 0.70，不触发 |

history / scifi 的 green 层分别为 0.5165 / 0.5130，也不触发。单题材里灵异 yellow 已到 0.7055，但同组 red 已高残量，且新候选默认全档会与两个活跃实验相交，仍不满足上限。**本期不起草、不下发新候选。**

### 5. 自动收割（PR-F）：无

- 1107 urban red 本期轻微不利，未越轮换线。
- 1123 池级净 Δbest +0.0137、净 Δdrop +0.0009，未越轮换线；red 由上期 −0.0619 转为 +0.0242，单层不稳定，不构成连续两期胜者。
- 本期无收割 PR。

## 五、写库验证

本期判定无任何熔断、轮换、退役、新候选或收割动作，**未调用 `admin_set_zhuque_optimization`，未修改生产配置**。只读核验：

- `app_settings.value` 与 `public.get_zhuque_optimization()` 返回一致；
- v_current enabled=true、weight=0.3、instruction 为空；
- 5 个候选、weight/enabled/tiers/genres 均满足铁律；
- telemetry_enabled=true；
- 1123 instruction md5 与草案审计记录一致。

## 六、与上期对比（2026-12-01 → 2026-12-08）

1. **配置连续第三期未变**：updated_at 仍为 11-28，无人工干预，池态与上期相同。
2. **1107 red 由平局转为轻微不利**：上期 Δbest −0.0010 / Δdrop −0.0035，本期 +0.0217 / −0.0092；方向不利但未越熔断线，退役连续期重新起算。
3. **1123 red 大幅翻转**：上期 Δbest −0.0619（单层越轮换线），本期 +0.0242；池级净效应由上期 −0.0328 转为 +0.0137。窗口滚动使基线样本结构变化，单层结论不稳定，不能据此轮换。
4. **1123 green 危险度上升**：上期 exp 33 / vc 46，本期 exp 50 / vc 25（旧基线样本滚出窗口），Δbest 从 +0.0901 扩大到 +0.1402；仍因 vc 样本不足不触发熔断。
5. **采用信号仍不达标**：24h v_current avg_best 0.6963（上期 0.6967，基本持平）；12h 0.7826（上期 0.6928，变差）。
6. **新候选继续被活跃上限阻断**：history/scifi 红档残量高，但与 1107 red、1123 全档两个活跃实验均相交。

## 七、提示性待办

- 最近一期三天复盘（`analysis_summary.json`，12-08 13:00 刷新）：chapters clean **25761**、screenplay episodes clean **7174**、fewshot **3205**。
- **下期第一优先级：1123 green**。exp 已 50 run / 15 本；vc 仅 25 run / 7 本，距样本门槛差 25 run、1 本。方向已双越熔断线，补足即触发自动熔断，需在报告中标明。
- 1123 red 本期轻微不利、单层翻转大，继续按池级净效应判定，不按单层动作。
- 1107 red 本期 |Δbest| 0.0217 刚越过平局线；若下期回到 0.02 内，需重新累计连续两期才可退役。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-08",
  "pool": [
    { "id": "v_current", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0.7, "enabled": true },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0.3, "enabled": true }
  ],
  "telemetry": [
    { "candidate": "exp_voice_urban_soft_1107", "tier": "green", "runs": 20, "avgBest": 0.4499, "avgDrop": 0.1624 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "yellow", "runs": 6, "avgBest": 0.49, "avgDrop": 0.1843 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 1057, "avgBest": 0.8267, "avgDrop": 0.0647 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": null, "runs": 2, "avgBest": 0.7493, "avgDrop": 0.0964 },
    { "candidate": "exp_voice_urban_soft_1107g", "tier": "green", "runs": 60, "avgBest": 0.6374, "avgDrop": 0.1519 },
    { "candidate": "exp_voice_urban_soft_1107g", "tier": "red", "runs": 6, "avgBest": 0.9999, "avgDrop": 0 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 50, "avgBest": 0.6017, "avgDrop": 0.1294 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 152, "avgBest": 0.6848, "avgDrop": 0.1271 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 354, "avgBest": 0.8401, "avgDrop": 0.0732 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 241, "avgBest": 0.7903, "avgDrop": 0.0722 },
    { "candidate": "v_current", "tier": "green", "runs": 1231, "avgBest": 0.5486, "avgDrop": 0.171 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2212, "avgBest": 0.6445, "avgDrop": 0.1384 },
    { "candidate": "v_current", "tier": "red", "runs": 2227, "avgBest": 0.8444, "avgDrop": 0.0542 },
    { "candidate": "v_current", "tier": null, "runs": 2039, "avgBest": 0.7494, "avgDrop": 0.086 }
  ]
}
```