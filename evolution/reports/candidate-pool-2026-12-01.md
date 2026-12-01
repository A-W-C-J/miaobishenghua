# 朱雀候选池数据优化报告（2026-12-01）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），只读统计 + 按规则判定；本期无写库动作
- 统计窗口：近 14 天，DB `now() = 2026-12-01 02:02:41 UTC`（即 11-17 02:02 UTC → 12-01 02:02 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.0（PR-C/D/F + 新铁律）、`zhuque-system` 数据口径
- **本期结论：无熔断、无轮换、无退役、无新候选、无收割。玄幻基线臂已恢复；1123 red 单层越轮换线但池级净效应未达；1123 green 方向危险但样本不足，下期优先复核。**

## 一、配置现状与人工干预核对

`updated_at = 2026-11-28 02:02:31 UTC`，与上期报告记录的自动熔断写入时点一致；自上期报告后未变动，**无人工干预**。配置全文 md5 `19e53f3ae47f6f849967e48eeaf35851`。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.3 | true | [] | urban 8 + xianxia 8（共 16） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂，指令为空 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0.7 | true | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | red 常驻臂 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 上期熔断退役 |
| exp_xianxia_texture_1123 | 0.3 | true | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 玄幻实验臂 |

完整性：候选 5 ≤ 12；weight 均在 [0,1]；v_current 在池且 enabled=true、weight=0.3 ≥ 0.1；telemetry_enabled=true。1123 指令 md5 与 `candidate-draft-exp_xianxia_texture_1123.md` 记录一致。`public.get_zhuque_optimization()` 与 `app_settings` 读回一致。

## 二、采用信号（发版读数）

| 窗口 | 候选 | runs/books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 635 / 87 | 0.6967 | 0.1289 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 281 / 37 | 0.6928 | 0.1275 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 近窗 v_current 已有足够采用量，但残量仍高于 0.65；texture_1029 已无近窗样本，不做差值判断。

## 三、候选 × 档位统计（14 天累计）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_voice_urban_soft_1107 | green | 24 / 5 | 0.4088 | 0.3478 | 1.38 | 5 (20.8%) | 2 (8.3%) | 2 (8.3%) |
| exp_voice_urban_soft_1107 | yellow | 37 / 4 | 0.6077 | 0.1650 | 1.70 | 1 (2.7%) | 11 (29.7%) | 5 (13.5%) |
| exp_voice_urban_soft_1107 | red | 1093 / 145 | 0.8412 | 0.0551 | 1.84 | 11 (1.0%) | 736 (67.3%) | 248 (22.7%) |
| exp_voice_urban_soft_1107 | null | 5 / 4 | 0.8642 | −0.0053 | 2.00 | 0 | 3 (60.0%) | 2 (40.0%) |
| exp_voice_urban_soft_1107g | green | 72 / 27 | 0.6094 | 0.1781 | 1.69 | 5 (6.9%) | 16 (22.2%) | 15 (20.8%) |
| exp_voice_urban_soft_1107g | red | 6 / 1 | 0.9999 | 0.0000 | 1.00 | 0 | 6 (100%) | 0 |
| exp_xianxia_texture_1123 | green | 33 / 10 | 0.6508 | 0.1125 | 1.67 | 1 (3.0%) | 14 (42.4%) | 7 (21.2%) |
| exp_xianxia_texture_1123 | yellow | 78 / 15 | 0.6756 | 0.1258 | 1.62 | 1 (1.3%) | 28 (35.9%) | 17 (21.8%) |
| exp_xianxia_texture_1123 | red | 108 / 19 | 0.8186 | 0.0509 | 1.78 | 0 | 70 (64.8%) | 25 (23.1%) |
| exp_xianxia_texture_1123 | null | 141 / 69 | 0.8019 | 0.0628 | 1.72 | 0 | 85 (60.3%) | 27 (19.1%) |
| v_current | green | 1479 / 188 | 0.5435 | 0.1975 | 1.81 | 153 (10.3%) | 295 (19.9%) | 259 (17.5%) |
| v_current | yellow | 2408 / 244 | 0.6539 | 0.1310 | 1.88 | 68 (2.8%) | 790 (32.8%) | 563 (23.4%) |
| v_current | red | 2832 / 254 | 0.8596 | 0.0497 | 1.86 | 19 (0.7%) | 2023 (71.4%) | 509 (18.0%) |
| v_current | null | 2171 / 958 | 0.7431 | 0.0962 | 1.78 | 54 (2.5%) | 1096 (50.5%) | 419 (19.3%) |

`exp_voice_urban_1031` 近 14 天无遥测行。

### 题材层统计（候选 targeted genres × book_tier）

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| urban | exp_voice_urban_soft_1107 | green | 24 / 5 | 0.4088 | 0.3478 |
| urban | exp_voice_urban_soft_1107 | yellow | 37 / 4 | 0.6077 | 0.1650 |
| urban | exp_voice_urban_soft_1107 | red | 1093 / 145 | 0.8412 | 0.0551 |
| urban | exp_voice_urban_soft_1107 | null | 5 / 4 | 0.8642 | −0.0053 |
| urban | v_current | green | 512 / 84 | 0.5500 | 0.2013 |
| urban | v_current | yellow | 1115 / 120 | 0.6645 | 0.1296 |
| urban | v_current | red | 648 / 116 | 0.8422 | 0.0586 |
| urban | v_current | null | 974 / 441 | 0.7631 | 0.0819 |
| xianxia | exp_xianxia_texture_1123 | green | 33 / 10 | 0.6508 | 0.1125 |
| xianxia | exp_xianxia_texture_1123 | yellow | 78 / 15 | 0.6756 | 0.1258 |
| xianxia | exp_xianxia_texture_1123 | red | 108 / 19 | 0.8186 | 0.0509 |
| xianxia | exp_xianxia_texture_1123 | null | 141 / 69 | 0.8019 | 0.0628 |
| xianxia | v_current | green | 46 / 9 | 0.5607 | 0.2156 |
| xianxia | v_current | yellow | 169 / 22 | 0.7017 | 0.1084 |
| xianxia | v_current | red | 253 / 25 | 0.8805 | 0.0390 |
| xianxia | v_current | null | 185 / 92 | 0.8162 | 0.0700 |

## 四、判定与动作

### 1. exp_voice_urban_soft_1107（urban red）：平局，第一个平局期

同层对比：Δavg_best = 0.8412 − 0.8422 = **−0.0010**；Δavg_drop = 0.0551 − 0.0586 = **−0.0035**。样本 1093 run / 145 本，基线 648 run / 116 本，均过门槛。

- 熔断：未越线（|Δ| 远小于 0.05 / 0.03）
- 轮换：未越线（−0.0010 > −0.05；−0.0035 < +0.03）
- 退役：本期「样本足 + 无触发 + 净效应 |Δ| < 0.02」成立，但上期同层 Δbest = −0.030，不满足平局；**连续两期条件尚未满足**
- 动作：weight 0.7、enabled=true 不动

### 2. exp_xianxia_texture_1123：red 单层越线，池级净效应未达

| 档位 | exp / vc runs | exp / vc books | Δbest | Δdrop | 样本门槛 | 单层结论 |
|---|---:|---:|---:|---:|---|---|
| green | 33 / 46 | 10 / 9 | +0.0901 | −0.1031 | 两侧 runs 均 <50 | 方向已达双熔断线，但样本不足，不执行 |
| yellow | 78 / 169 | 15 / 22 | −0.0261 | +0.0174 | 双过 | 改善但未越线 |
| red | 108 / 253 | 19 / 25 | **−0.0619** | +0.0119 | 双过 | Δbest 越轮换线，Δdrop 未越 |
| null | 141 / 185 | 69 / 92 | −0.0143 | −0.0072 | 双过 | 小幅改善 |

可判定层（yellow/red/null，共 327 个 exp run）按 runs 加权：

- 净 Δavg_best = (78×−0.0261 + 108×−0.0619 + 141×−0.0143) / 327 = **−0.0328**
- 净 Δavg_drop = (78×0.0174 + 108×0.0119 + 141×−0.0072) / 327 = **+0.0050**

轮换线为净 Δbest ≤ −0.05 或净 Δdrop ≥ +0.03，两项均未达；因此**不轮换**。red 单层越线属于层间分歧，保留观察，不能拿 red 一层替代池级净效应。

green 层是最接近动作的层：方向已同时越过双熔断线，但 exp 33 run、vc 46 run，均未到 50；下期若样本补足且方向保持，将触发保护性熔断。

### 3. 已退役候选

- `exp_voice_urban_soft_1107g`：保持 enabled=false、weight=0；近窗最后 run 为 11-27，无新增信号。
- `exp_voice_urban_1031`：保持退役存档；近 14 天无 run。

### 4. 新候选发起（PR-C）：有高残量格子，但受试群体上限阻断

全局活跃实验 2 / 3：urban red（1107）与 xianxia 全档（1123）。

| 格子 | 14 天 runs / books | avg_best | 活跃实验覆盖 | 新候选会相交的活跃实验 | 结论 |
|---|---:|---:|---|---|---|
| urban red | 1208 / 95（都市关键词） | 0.8563 | 1107 | — | 已有实验，不发起 |
| xianxia 全档 | 338 / 27（玄幻关键词，red）等 | 0.8515（red） | 1123 | — | 已有实验，不发起 |
| history red | 839 / 61 | 0.8507 | 无 | 1107（red 重叠）+ 1123（全档重叠）= 2 | 触发残量条件，但相交活跃数 2，不满足 <2 |
| history null | 495 / 223 | 0.7834 | 无 | 默认全档会与 2 个活跃实验相交 | 同上，且 null 不能单独定向 |
| scifi red | 723 / 44 | 0.8879 | 无 | 1107 + 1123 = 2 | 触发残量条件，但相交活跃数 2，不满足 <2 |
| scifi null | 240 / 111 | 0.7490 | 无 | 默认全档会与 2 个活跃实验相交 | 同上 |
| history yellow | 411 / 45 | 0.6606 | 无 | 1（1123） | avg_best < 0.70，不触发 |
| scifi yellow | 327 / 39 | 0.6478 | 无 | 1（1123） | avg_best < 0.70，不触发 |

history / scifi 的 green 层分别为 0.5279 / 0.5820，也不触发。**本期不起草、不下发新候选。**

### 5. 自动收割（PR-F）：无

- 1107 urban red 净效应平局，未越轮换线。
- 1123 池级净 Δbest −0.0328、净 Δdrop +0.0050，未越轮换线；red 单层越线不构成池级胜者，且此前一期无基线不可判定，连续两期确认不成立。
- 本期无收割 PR。

## 五、写库验证

本期判定无任何熔断、轮换、退役、新候选或收割动作，**未调用 `admin_set_zhuque_optimization`，未修改生产配置**。只读核验：

- `app_settings.value` 与 `public.get_zhuque_optimization()` 返回一致；
- v_current enabled=true、weight=0.3、instruction 为空；
- 5 个候选、weight/enabled/tiers/genres 均满足铁律；
- telemetry_enabled=true；
- 1123 instruction md5 与 drafts 审计记录一致。

## 六、与上期对比（2026-11-28 → 2026-12-01）

1. **#3258 已合并并发版**：v_current 的 16 个 genres 恢复全量匹配；xianxia 组 v_current 本期已有 green/yellow/red/null = 46/169/253/185 run，基线臂缺失 bug 已自愈，1123 进入同层判定。
2. **1107 red 效应走平**：上期同层 Δbest −0.030，本期 −0.0010；轮换线距离拉大，权重 0.7 保持。若下期仍平局，将满足「连续两期平局」退役条件。
3. **1123 首次可判定**：red 单层 Δbest −0.0619 越线，但池级净 −0.0328 未达；green 样本不足但方向危险。
4. **采用信号未达标**：24h / 12h v_current avg_best 0.6967 / 0.6928，均高于 0.65。
5. **新候选仍受活跃上限阻断**：history/scifi 红档残量高，但与 1107 red、1123 全档两个活跃实验均相交，不能违反「相交活跃 <2」。

## 七、提示性待办

- 最近一期三天复盘（`analysis_summary.json`，12-01 09:09 刷新）：chapters clean **23235**、screenplay episodes clean **6336**、fewshot **2813**。
- **下期优先看 1123 green**：exp 33 run / 10 本、vc 46 run / 9 本；样本补足前不动作，但当前方向已双越熔断线。
- 1123 red 单层轮换线已越，继续看池级净效应是否向 −0.05 / +0.03 收敛；不要按单层直接加权。
- 1107 red 若下期继续平局，将进入连续两期平局退役评估。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-01",
  "pool": [
    { "id": "v_current", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0.7, "enabled": true },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0.3, "enabled": true }
  ],
  "telemetry": [
    { "candidate": "exp_voice_urban_soft_1107", "tier": "green", "runs": 24, "avgBest": 0.4088, "avgDrop": 0.3478 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "yellow", "runs": 37, "avgBest": 0.6077, "avgDrop": 0.165 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 1093, "avgBest": 0.8412, "avgDrop": 0.0551 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": null, "runs": 5, "avgBest": 0.8642, "avgDrop": -0.0053 },
    { "candidate": "exp_voice_urban_soft_1107g", "tier": "green", "runs": 72, "avgBest": 0.6094, "avgDrop": 0.1781 },
    { "candidate": "exp_voice_urban_soft_1107g", "tier": "red", "runs": 6, "avgBest": 0.9999, "avgDrop": 0 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 33, "avgBest": 0.6508, "avgDrop": 0.1125 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 78, "avgBest": 0.6756, "avgDrop": 0.1258 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 108, "avgBest": 0.8186, "avgDrop": 0.0509 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 141, "avgBest": 0.8019, "avgDrop": 0.0628 },
    { "candidate": "v_current", "tier": "green", "runs": 1479, "avgBest": 0.5435, "avgDrop": 0.1975 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2408, "avgBest": 0.6539, "avgDrop": 0.131 },
    { "candidate": "v_current", "tier": "red", "runs": 2832, "avgBest": 0.8596, "avgDrop": 0.0497 },
    { "candidate": "v_current", "tier": null, "runs": 2171, "avgBest": 0.7431, "avgDrop": 0.0962 }
  ]
}
```
