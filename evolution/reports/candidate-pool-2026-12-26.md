# 朱雀修订候选池数据优化报告（2026-12-26）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），v2.1 候选契约预检 + 近 14 天统计
- 统计窗口：DB `now() = 2026-12-26 02:01:37 UTC`（即 12-12 02:01 UTC → 12-26 02:01 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.1.0（候选兼容性预检 + PR-C/D/F）、`zhuque-system`
- **本期结论：兼容性预检无 incompatible；scifi 新臂方向危险但样本不足（16 run / 4 本），不触发熔断；history red 高残量格子触发 PR-C，已下发 338 字残留段增量 `exp_history_texture_1226`。无 PR-D 动作，无收割。**

## 一、候选兼容性预检（v2.1）

当前配置导出到 `/tmp/zhuque-optimization-2026-12-26.json`，运行：

```bash
node apps/desktop/scripts/zhuque-candidate-contract.mjs audit /tmp/zhuque-optimization-2026-12-26.json
```

结果：`{"checked":7,"incompatible":[]}`。本期无兼容性退役动作；旧 `exp_history_texture_1214` 仍按 12-23 预检结果保持禁用，其历史 run 继续排除判定。

## 二、配置现状与人工干预核对

操作前 `updated_at = 2026-12-23 02:03:28 UTC`，与上期一致；自上期后未变动，**无人工干预**。操作前 md5 `169e7cc804ce0c772a8e7d5165fc5d83`。

操作后 `updated_at = 2026-12-26 02:02:51 UTC`，md5 `bfb6e80b8b3a65eca663373e20d9ea44`，候选 8 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.7 | true | [] | scifi 6 + history 7（13） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_history_texture_1214 | 0 | false | red | history 7 | `b16515911315d62cb2c18a813de4df12` | 12-23 预检退役 |
| exp_history_texture_1226 | 0.3 | true | red | history 7 | `02643dcec427f36b50e171de81f5d3f2` | 本期下发 |
| exp_scifi_texture_1223 | 0.3 | true | red | scifi 6 | `5e8bd4bc5ac22b91a6bd01ba17d2a40b` | 12-23 下发，样本不足 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0 | false | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 12-17 平局退役 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |

铁律：候选 8 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.7；telemetry_enabled=true；最终 audit 无 incompatible。

## 三、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 441 / 92 | 0.7367 | 0.0724 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 116 / 31 | 0.7681 | 0.0696 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 两种达标路径均不成立。

## 四、有效候选遥测统计（近 14 天，排除旧契约 history 候选）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_scifi_texture_1223 | red | 16 / 4 | 0.9811 | 0.0048 | 1.38 | 0 | 16 (100%) | 1 (6.3%) |
| exp_voice_urban_soft_1107 | red | 378 / 56 | 0.7817 | 0.0918 | 1.93 | 7 (1.9%) | 205 (54.2%) | 30 (7.9%) |
| v_current | green | 1061 / 129 | 0.5629 | 0.1443 | 1.75 | 48 (4.5%) | 205 (19.3%) | 148 (13.9%) |
| v_current | yellow | 2029 / 187 | 0.6407 | 0.1228 | 1.83 | 49 (2.4%) | 577 (28.4%) | 278 (13.7%) |
| v_current | red | 2609 / 223 | 0.8295 | 0.0584 | 2.01 | 24 (0.9%) | 1680 (64.4%) | 257 (9.9%) |
| v_current | null | 3373 / 1032 | 0.7318 | 0.0790 | 1.81 | 47 (1.4%) | 1558 (46.2%) | 385 (11.4%) |

`exp_history_texture_1214` 历史 run 继续排除；`exp_history_texture_1226` 刚下发，无 run。

### 题材层统计

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| scifi | exp_scifi_texture_1223 | red | 16 / 4 | 0.9811 | 0.0048 |
| scifi | v_current | red | 370 / 32 | 0.8790 | 0.0479 |
| scifi | v_current | green | 179 / 19 | 0.6161 | 0.1122 |
| scifi | v_current | yellow | 209 / 21 | 0.6198 | 0.1321 |
| scifi | v_current | null | 570 / 169 | 0.7309 | 0.0768 |
| history | 全池（有效） | red | 583 / 46 | 0.8347 | 0.0598 |
| history | v_current | red | 523 / 44 | 0.8358 | 0.0570 |
| history | v_current | green | 251 / 20 | 0.5463 | 0.1601 |
| history | v_current | yellow | 271 / 31 | 0.6450 | 0.1143 |
| history | v_current | null | 724 / 215 | 0.7896 | 0.0611 |

## 五、判定与动作

### 1. exp_scifi_texture_1223（scifi red）：方向危险，但样本不足，不动作

同层对比：Δavg_best = 0.9811 − 0.8790 = **+0.1021**；Δavg_drop = 0.0048 − 0.0479 = **−0.0431**。方向已同时越过熔断双线（+0.05 / −0.03），但实验臂仅 16 run / 4 本，未达到 50 run / 8 本门槛；基线 370 / 32 本已达标。

- 熔断：**不执行**，样本不足只报告
- 轮换 / 退役：不适用
- 动作：weight 0.3、enabled=true 不动
- 距离门槛：实验臂还差 34 run、4 本；若样本补足后方向保持，将直接触发保护性熔断

### 2. 退役候选

- `exp_history_texture_1214`：12-23 预检退役，历史 run 无效，不参与判定
- `exp_voice_urban_soft_1107`、`exp_voice_urban_soft_1107g`、`exp_xianxia_texture_1123`、`exp_voice_urban_1031`：保持退役存档，无新增 run

### 3. PR-C：history red 触发并下发

**触发格子**：history × red，583 run / 46 本，avg_best **0.8347** ≥ 0.70；history 组无 enabled 非 v_current 候选。

**受试群体**：当前活跃实验仅 scifi red 1 个；新 history red 与它仅在 red 档相交，相交活跃数 = 1 < 2；全局活跃 1 → 2，≤3。

**基座契约**：
- `node apps/desktop/scripts/zhuque-candidate-contract.mjs base`
- 基座 md5 `ac0808cbbe8fa261cba1c7a5841cad3d`
- 弃用词表：全章、全文、每段、统一文风、重写引擎、纹理改造、首段、章末、推倒重写、整章、通篇、逐段重写、所有段落

**证据摘要**：
- 低分侧：history 相关 genre 1573 篇 / 119 本，样本如「凿声第三下」0.1970、「走马荐诸葛」0.1986、「屋顶不漏了，账也算了」0.1921；对白多带事务目的，信息在争执与动作里给出
- 高分侧：conf≥0.8 抽样 300 篇，样本如「旨意进冯府」0.8785、「验房」0.9999、「左肩这儿」0.9999、「军报到中军帐」0.9999；对白常被磨成金句，名物/礼制/时序细节密度高，常以「酉时」「辰时」「第二天」起笔
- 增量只写三条：对白去金句化、名物礼制减量、场景切换用动作与声音锚定；不复制基座、不要求处理未命中内容、不设固定配额

**机械校验**：
- 纯文本：`/tmp/candidate-exp_history_texture_1226.txt`
- `validate` 结果：`ok=true`、`hits=[]`、`length=338`、退出码 0
- 候选 md5 `02643dcec427f36b50e171de81f5d3f2`
- 稿面：`~/wf-zhuque-export-20261028/candidate-draft-exp_history_texture_1226.md`

**配置变更**（一次 RPC）：
- `v_current`：genres 追加 history 7 词（历史、权谋、宫斗、古言、三国、穿越、争霸），共 13 词；weight 0.7、enabled=true 不变
- 新候选：id `exp_history_texture_1226`，instruction 只存 338 字增量，tiers `["red"]`，genres 同 7 词，weight 0.3、enabled=true
- 其他候选 instruction 逐字节透传，md5 全部核对一致

### 4. PR-F：无

- scifi 新臂未过样本门槛，不能判定胜者
- history 新臂刚下发无数据
- 本期无收割 PR

## 六、写库验证

本期一次 `admin_set_zhuque_optimization` 写入（history 增量 + v_current 追加 history genres），读回验证：

- `updated_at = 2026-12-26 02:02:51 UTC`，配置 md5 `bfb6e80b8b3a65eca663373e20d9ea44`
- `app_settings` 与 `public.get_zhuque_optimization()` 一致
- 候选 8 个、telemetry_enabled=true、weight 全部在 [0,1]
- `v_current`：weight 0.7、enabled=true、genres 13 词、instruction 空
- `exp_history_texture_1226`：weight 0.3、enabled=true、tiers=["red"]、genres 7 词、instruction md5 `02643dcec427f36b50e171de81f5d3f2`
- `exp_scifi_texture_1223`：weight 0.3、enabled=true，保持原样
- 其余候选 instruction md5 全未变
- 最终 `audit`：`{"checked":8,"incompatible":[]}`

## 七、与上期对比（2026-12-23 → 2026-12-26）

1. **兼容性预检继续为零 incompatible**：v2.1 契约下的 scifi 增量通过 audit；旧 history 候选保持退役。
2. **scifi 新臂首份数据方向危险但样本不足**：16 run / 4 本，Δbest +0.1021、Δdrop −0.0431；未触发熔断，需补 34 run / 4 本。
3. **history red 重新发起**：583 run / 46 本，avg_best 0.8347；使用 v2.1 338 字增量，不再复用旧全文。
4. **配置从 7 → 8**：新增 history 候选；活跃实验从 1 → 2（scifi red + history red）。
5. **采用信号仍未达标**：24h v_current 0.7367（上期 0.7303，略差），12h 0.7681（上期 0.7504，更差）。
6. **三天复盘已刷新**（12-26 09:15）：chapters clean 35106、episodes clean 9402、fewshot 4096。

## 八、提示性待办

- **第一优先级：scifi 新臂样本补足后的熔断复核**。当前方向已双越熔断线；还差 34 run / 4 本，若方向保持，下期按保护性熔断立即停用，不等确认期。
- history 新臂下期看起量与同群对照；v_current 已追加 history 7 词，scifi 6 词仍在，合计 13 词。
- 当前活跃实验 2 个（scifi red + history red）；任何默认全档新候选都会与两者相交，后续新发起需限定 disjoint 题材或等待退役腾位。
- 采用信号近窗仍高于 0.65，继续观察。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-26",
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
    { "candidate": "exp_scifi_texture_1223", "tier": "red", "runs": 16, "avgBest": 0.9811, "avgDrop": 0.0048 },
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 378, "avgBest": 0.7817, "avgDrop": 0.0918 },
    { "candidate": "v_current", "tier": "green", "runs": 1061, "avgBest": 0.5629, "avgDrop": 0.1443 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2029, "avgBest": 0.6407, "avgDrop": 0.1228 },
    { "candidate": "v_current", "tier": "red", "runs": 2609, "avgBest": 0.8295, "avgDrop": 0.0584 },
    { "candidate": "v_current", "tier": null, "runs": 3373, "avgBest": 0.7318, "avgDrop": 0.079 }
  ]
}
```