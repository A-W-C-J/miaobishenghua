# 朱雀候选池数据优化报告（2026-12-14）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），近 14 天统计 + PR-C 新候选自动下发
- 统计窗口：DB `now() = 2026-12-14 02:00:20 UTC`（即 12-07 02:00 UTC → 12-14 02:00 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.0（PR-C/D/F + 新铁律）、`zhuque-system` 数据口径
- **本期结论：history red 高残量格子解锁，按 PR-C 自动起草并下发 `exp_history_texture_1214`（red 档）；v_current 追加 history 7 词。1107 平局首期，继续观察；无熔断、无轮换、无退役、无收割。**

## 一、配置现状与人工干预核对

操作前 `updated_at = 2026-12-11 06:54:30 UTC`，与上期自动写入时点一致；自上期后未变动，**无人工干预**。操作前配置 md5 `8a91aa3ad27618a8cf3177a251b0af59`，候选 5 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.3 | true | [] | urban 8 | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0.7 | true | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | red 常驻臂 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |

操作前铁律：候选 5 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.3；telemetry_enabled=true。

**本期操作后**：`updated_at = 2026-12-14 02:03:08 UTC`，配置 md5 `9b487a5b614538877415e819a751b30b`，候选 6 个；v_current genres 15 词（urban 8 + history 7）；新候选 `exp_history_texture_1214` 已启用。

## 二、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 623 / 109 | 0.7148 | 0.0989 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 187 / 38 | 0.7262 | 0.0674 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 近窗 v_current 采用量充足，残量仍高于 0.65；两种达标路径均不成立。

## 三、候选 × 档位统计（14 天累计，操作前池态）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 | 1.40 | 0 | 1 (5.0%) | 3 (15.0%) |
| exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 | 1.17 | 0 | 0 | 0 |
| exp_voice_urban_soft_1107 | red | 1055 / 132 | 0.8134 | 0.0712 | 1.93 | 12 (1.1%) | 656 (62.2%) | 143 (13.6%) |
| exp_voice_urban_soft_1107 | null | 1 / 1 | 0.5550 | 0.2199 | 5.00 | 0 | 0 | 0 |
| exp_xianxia_texture_1123 | green | 47 / 11 | 0.4845 | 0.1504 | 2.02 | 6 (12.8%) | 4 (8.5%) | 7 (14.9%) |
| exp_xianxia_texture_1123 | yellow | 120 / 37 | 0.6386 | 0.1240 | 2.11 | 1 (0.8%) | 36 (30.0%) | 21 (17.5%) |
| exp_xianxia_texture_1123 | red | 290 / 31 | 0.8577 | 0.0756 | 1.87 | 0 | 215 (74.1%) | 44 (15.2%) |
| exp_xianxia_texture_1123 | null | 189 / 105 | 0.8029 | 0.0665 | 1.87 | 3 (1.6%) | 121 (64.0%) | 28 (14.8%) |
| v_current | green | 1187 / 156 | 0.5355 | 0.1736 | 2.01 | 71 (6.0%) | 201 (16.9%) | 219 (18.4%) |
| v_current | yellow | 2218 / 243 | 0.6440 | 0.1391 | 1.97 | 86 (3.9%) | 669 (30.2%) | 331 (14.9%) |
| v_current | red | 2525 / 244 | 0.8287 | 0.0628 | 2.00 | 18 (0.7%) | 1631 (64.6%) | 326 (12.9%) |
| v_current | null | 2099 / 964 | 0.7492 | 0.0881 | 1.85 | 31 (1.5%) | 1060 (50.5%) | 298 (14.2%) |

`exp_voice_urban_1031` 与 `exp_voice_urban_soft_1107g` 近 14 天无遥测行；`exp_xianxia_texture_1123` 12-11 后无新增 run。

### 题材层统计

books 列为 `distinct project_id`。新候选刚下发，无 run。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| urban | exp_voice_urban_soft_1107 | green | 20 / 1 | 0.4499 | 0.1624 |
| urban | exp_voice_urban_soft_1107 | yellow | 6 / 2 | 0.4900 | 0.1843 |
| urban | exp_voice_urban_soft_1107 | red | 1055 / 132 | 0.8134 | 0.0712 |
| urban | exp_voice_urban_soft_1107 | null | 1 / 1 | 0.5550 | 0.2199 |
| urban | v_current | green | 546 / 78 | 0.5429 | 0.1507 |
| urban | v_current | yellow | 921 / 110 | 0.6451 | 0.1407 |
| urban | v_current | red | 421 / 96 | 0.7957 | 0.0739 |
| urban | v_current | null | 954 / 446 | 0.7463 | 0.0864 |
| history（新候选目标组） | 全池 | green | 280 / 30 | 0.5159 | 0.1897 |
| history（新候选目标组） | 全池 | yellow | 602 / 57 | 0.6431 | 0.1573 |
| history（新候选目标组） | 全池 | red | **772 / 63** | **0.8161** | 0.0715 |
| history（新候选目标组） | 全池 | null | 488 / 226 | 0.7718 | 0.0825 |

## 四、判定与动作

### 1. exp_voice_urban_soft_1107（urban red）：平局首期，不动

同层对比：Δavg_best = 0.8134 − 0.7957 = **+0.0177**；Δavg_drop = 0.0712 − 0.0739 = **−0.0027**。样本 1055 / 132 本，基线 421 / 96 本，均过门槛。

- 熔断：+0.0177 < +0.05；−0.0027 > −0.03，未越线
- 轮换：候选不占优，不轮换
- 退役：本期 |Δbest| = 0.0177、|Δdrop| = 0.0027，均 < 0.02；但上期（12-11）Δbest +0.0215 > 0.02，**连续两期平局不成立**，本期仅为平局首期
- 动作：weight 0.7、enabled=true 不动

### 2. exp_xianxia_texture_1123：已退役，无动作

12-11 已按连续两期平局退役（enabled=false、weight=0）；本期无新增 run，不重新判定。其文本留池记账，不参与任何动作。

### 3. 新候选 `exp_history_texture_1214`（PR-C，已下发）

**触发格子**：history 组 × red，近 14 天 772 run / 63 本，avg_best **0.8161** ≥ 0.70，且该组无 enabled 的非 v_current 候选。

**受试群体检查**：
- 当时活跃实验仅 1107（urban red）1 个；新候选 history red 与它仅在 red 档相交，相交活跃数 = 1 < 2
- 全局活跃 1 → 2，≤3
- 群体：history 与 urban 不相交，仅档位 red 重叠，符合「群体不相交可并行」

**证据摘要**：
- 低分侧：`fewshot_lowconf.jsonl` 中 history 相关 genre 共 1377 篇 / 103 本，样本如「走马荐诸葛」0.1986、「屋顶不漏了，账也算了」0.1921、「分头」0.0977；对白多带事务目的（问信从哪来、垫层多厚、手续怎么走），信息在争执与动作里给出
- 高分侧：历史书 chapters 中 conf≥0.8 抽样 300 篇，样本如「旨意进冯府」0.8785、「验房」0.9999、「押契」0.9999、「闻九安的银子」0.8963；名物/礼制/时序密度高，对白常被磨成可摘出的金句，段落以「酉时」「辰时」「三更」等时序起笔，工笔动作连续铺陈
- 叠加方向：只写历史题材特有的三种形式——金句化对白、名物礼制连排、史传式时序起场；不重复基座已有的「多写对白」等通用项

**装配**：
- 基座：仓库 `V_CURRENT_INSTRUCTION`，1209 字，md5 `4fe1b84140f83bbac3ae46cec9bca102`
- 全文：**1595 字**，md5 `b16515911315d62cb2c18a813de4df12`（1300-1600 内）
- 第四节三条全部取向性，与基座五条冲突时让位
- 稿面：`~/wf-zhuque-export-20261028/candidate-draft-exp_history_texture_1214.md`

**配置变更**（一次 RPC）：
- `v_current`：genres 追加 history 7 词（历史、权谋、宫斗、古言、三国、穿越、争霸），共 15 词；weight 0.3、enabled=true 不变
- 新候选：id `exp_history_texture_1214`，tiers `["red"]`，genres 同 7 词，weight 0.3、enabled=true
- 其他候选 instruction 逐字节透传，md5 全部核对一致

### 4. 自动收割（PR-F）：无

- 1107 urban red 本期平局首期，未越轮换线
- 1123 已退役，不是胜者
- 新候选刚下发无数据
- 本期无收割 PR

## 五、写库验证

本期一次 `admin_set_zhuque_optimization` 写入（新候选 + v_current 追加 genres），读回验证：

- `updated_at = 2026-12-14 02:03:08 UTC`，配置 md5 `9b487a5b614538877415e819a751b30b`
- `app_settings` 与 `public.get_zhuque_optimization()` 一致
- 候选 6 个、telemetry_enabled=true、weight 全部在 [0,1]
- `v_current`：weight 0.3、enabled=true、genres 15 词、instruction 空
- `exp_history_texture_1214`：weight 0.3、enabled=true、tiers=["red"]、genres 7 词、instruction md5 `b16515911315d62cb2c18a813de4df12`
- 既有 5 条候选的 instruction md5 全部未变：v_current `d41d8cd9…`、1107/1107g `59635690…`、1031 `10345524…`、1123 `e1b84d4c…`

## 六、与上期对比（2026-12-11 → 2026-12-14）

1. **池态从 5 → 6**：history 实验臂首次上线，v_current genres 从 urban 8 → 15；1123 保持退役。
2. **1107 red 由轻微不利转为平局**：上期 Δbest +0.0215 / Δdrop −0.0092，本期 +0.0177 / −0.0027；绝对值首次双落 0.02 内，但仍需下一期确认平局。
3. **1123 退役后无新增 run**，其历史数据不再参与判定。
4. **采用信号仍不达标**：24h v_current avg_best 0.7148（上期 0.7138，基本持平），12h 0.7262（上期 0.7157，略差）。
5. **新候选按 PR-C 自动下发**：history red 是 12-11 退役腾出格子后的首个新实验；scifi red 同样高残量（0.8677 / 40 本），但本期受「每期新发起 ≤1」限制留待下期。

## 七、提示性待办

- 最近一期三天复盘（`analysis_summary.json`，12-14 09:11 刷新）：chapters clean **28584**、screenplay episodes clean **8029**、fewshot **3441**。
- **下期第一优先级：`exp_history_texture_1214` 的起量核对**：确认 history red 有同群 v_current 对照，样本不足时只报告不判定；同时看是否出现「实验臂 100%、无基线」的异常。
- **1107 red** 下期若继续 |Δbest| < 0.02 且 |Δdrop| < 0.02，将满足连续两期平局退役；若 Δbest 回到 ≥ +0.05 或 Δdrop ≤ −0.03，则触发熔断。当前距熔断线：Δbest 差 0.0323、Δdrop 差 0.0273。
- **scifi red 仍高残量**（0.8677 / 40 本），但受每期新发起 ≤1 与受试群体上限约束；等 history 或 1107 退役后再发起。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-14",
  "pool": [
    { "id": "v_current", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0.7, "enabled": true },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false },
    { "id": "exp_history_texture_1214", "weight": 0.3, "enabled": true }
  ],
  "telemetry": [
    { "candidate": "exp_voice_urban_soft_1107", "tier": "green", "runs": 20, "avgBest": 0.4499, "avgDrop": 0.1624 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "yellow", "runs": 6, "avgBest": 0.49, "avgDrop": 0.1843 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 1055, "avgBest": 0.8134, "avgDrop": 0.0712 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": null, "runs": 1, "avgBest": 0.555, "avgDrop": 0.2199 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 47, "avgBest": 0.4845, "avgDrop": 0.1504 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 120, "avgBest": 0.6386, "avgDrop": 0.124 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 290, "avgBest": 0.8577, "avgDrop": 0.0756 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 189, "avgBest": 0.8029, "avgDrop": 0.0665 },
    { "candidate": "v_current", "tier": "green", "runs": 1187, "avgBest": 0.5355, "avgDrop": 0.1736 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2218, "avgBest": 0.644, "avgDrop": 0.1391 },
    { "candidate": "v_current", "tier": "red", "runs": 2525, "avgBest": 0.8287, "avgDrop": 0.0628 },
    { "candidate": "v_current", "tier": null, "runs": 2099, "avgBest": 0.7492, "avgDrop": 0.0881 }
  ]
}
```