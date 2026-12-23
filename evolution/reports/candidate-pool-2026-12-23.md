# 朱雀修订候选池数据优化报告（2026-12-23）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），v2.1 候选契约预检 + 近 14 天统计
- 统计窗口：DB `now() = 2026-12-23 02:01:45 UTC`（即 12-09 02:01 UTC → 12-23 02:01 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.1.0（候选兼容性预检 + PR-C/D/F）、`zhuque-system`
- **本期结论：旧 history 候选命中 v2.1 弃用词，已自动退役并清理 history genres；scifi red 高残量格子触发 PR-C，已起草并下发 320 字残留段增量 `exp_scifi_texture_1223`。无 PR-D 熔断/轮换，无收割。**

## 一、候选兼容性预检（v2.1 新增，先于遥测判定）

当前配置导出到 `/tmp/zhuque-optimization-2026-12-23.json`，运行：

```bash
node apps/desktop/scripts/zhuque-candidate-contract.mjs audit /tmp/zhuque-optimization-2026-12-23.json
```

首次结果：

```json
{"checked":6,"incompatible":[{"id":"exp_history_texture_1214","reason":"forbidden","hits":["全章","每段","重写引擎","纹理改造","首段","章末","推倒重写","通篇"]}]}
```

处置（一次 RPC）：
- `exp_history_texture_1214`：enabled=false、weight=0，条目保留记账
- `v_current`：摘除 history 7 词（历史/权谋/宫斗/古言/三国/穿越/争霸），恢复空 genres；weight 0.7、enabled=true 不变
- history 候选全部历史 run 标注「旧契约候选，非有效实验」，从本期判定与 PR-C 统计中排除

复跑 audit：`{"checked":6,"incompatible":[]}`。

## 二、配置现状与人工干预核对

操作前 `updated_at = 2026-12-17 02:01:21 UTC`，与上期一致；自上期后未变动，**无人工干预**。操作前 md5 `3e9791e84bd0663420a7ecfa4ae402e9`。

操作后 `updated_at = 2026-12-23 02:03:28 UTC`，md5 `169e7cc804ce0c772a8e7d5165fc5d83`，候选 7 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.7 | true | [] | scifi 6 | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_history_texture_1214 | 0 | false | red | history 7 | `b16515911315d62cb2c18a813de4df12` | v2.1 预检退役 |
| exp_scifi_texture_1223 | 0.3 | true | red | scifi 6 | `5e8bd4bc5ac22b91a6bd01ba17d2a40b` | 本期下发 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0 | false | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 12-17 平局退役 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |

铁律：候选 7 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.7；telemetry_enabled=true；最终 audit 无 incompatible。

## 三、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 759 / 109 | 0.7303 | 0.0835 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 360 / 39 | 0.7504 | 0.0655 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 两种达标路径均不成立。

## 四、有效候选遥测统计（近 14 天，已排除旧契约 history 候选）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_voice_urban_soft_1107 | red | 619 / 81 | 0.7897 | 0.0820 | 1.91 | 8 (1.3%) | 346 (55.9%) | 56 (9.0%) |
| exp_xianxia_texture_1123 | green | 13 / 3 | 0.4320 | 0.1656 | 2.85 | 2 (15.4%) | 1 (7.7%) | 1 (7.7%) |
| exp_xianxia_texture_1123 | yellow | 29 / 7 | 0.5200 | 0.1161 | 2.79 | 1 (3.4%) | 4 (13.8%) | 2 (6.9%) |
| exp_xianxia_texture_1123 | red | 21 / 5 | 0.9012 | 0.0402 | 2.48 | 0 | 17 (81.0%) | 3 (14.3%) |
| exp_xianxia_texture_1123 | null | 29 / 19 | 0.8741 | 0.0384 | 2.34 | 0 | 23 (79.3%) | 2 (6.9%) |
| v_current | green | 1208 / 154 | 0.5524 | 0.1564 | 1.75 | 56 (4.6%) | 224 (18.5%) | 160 (13.2%) |
| v_current | yellow | 2331 / 224 | 0.6410 | 0.1292 | 1.89 | 79 (3.4%) | 691 (29.6%) | 316 (13.6%) |
| v_current | red | 2967 / 253 | 0.8265 | 0.0621 | 1.99 | 26 (0.9%) | 1894 (63.8%) | 278 (9.4%) |
| v_current | null | 2802 / 1044 | 0.7415 | 0.0809 | 1.86 | 36 (1.3%) | 1344 (48.0%) | 295 (10.5%) |

`exp_history_texture_1214` 的 154 run / 32 本全部排除，不参与熔断、轮换、退役或胜者判断；`exp_scifi_texture_1223` 刚下发，无 run。

### 题材层统计

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| scifi | 全池（有效） | red | **452 / 43** | **0.8748** | 0.0459 |
| scifi | v_current | red | 402 / 39 | 0.8766 | 0.0495 |
| scifi | v_current | green | 169 / 23 | 0.5625 | 0.1470 |
| scifi | v_current | yellow | 200 / 23 | 0.6168 | 0.1297 |
| scifi | v_current | null | 465 / 181 | 0.7274 | 0.0815 |
| history | 全池（有效） | red | 696 / 53 | 0.8150 | 0.0702 |
| history | v_current | red | 616 / 52 | 0.8146 | 0.0681 |
| history | v_current | yellow | 363 / 42 | 0.6500 | 0.1394 |
| history | v_current | null | 669 / 221 | 0.7823 | 0.0693 |

## 五、判定与动作

### 1. PR-D：无有效活跃实验需要判定

- history 候选已在第 1.5 步按旧契约退役，历史 run 无效，不参与 PR-D。
- 1107、1107g、1123、1031 均为退役存档，无新增 run。
- scifi 新候选刚下发，无样本。
- 本期无熔断、无轮换、无 PR-D 退役。

### 2. PR-C：scifi red 触发并下发

**触发格子**：scifi × red，452 run / 43 本，avg_best **0.8748** ≥ 0.70；scifi 组无 enabled 非 v_current 候选。

**受试群体**：兼容性预检后活跃实验为 0；新 scifi red 相交活跃数 0 < 2，全局活跃 0 → 1，≤3。

**基座契约**：
- `node apps/desktop/scripts/zhuque-candidate-contract.mjs base`
- 基座 md5 `ac0808cbbe8fa261cba1c7a5841cad3d`
- 弃用词：全章、全文、每段、统一文风、重写引擎、纹理改造、首段、章末、推倒重写、整章、通篇、逐段重写、所有段落

**证据摘要**：
- 低分侧：scifi 相关 genre 326 篇 / 50 本，样本如「缆绳再放半米」0.1631、「系统,游戏」0.1961、「燃料单」0.0357；信息在操作、核对、故障与代价里给出
- 高分侧：conf≥0.8 抽样 300 篇，样本如「坡底下没人应声」0.8497、「黑市摊板」0.8083、「爆裂箭」0.9999、「账本」0.8605；形态为系统/技能/数值连排、战术对白简报化、设定直接解释
- 增量只写三条：系统信息减量、战术对白去简报化、科幻与末世设定后果化；不复制基座、不要求处理未命中内容、不设固定配额

**机械校验**：
- 纯文本：`/tmp/candidate-exp_scifi_texture_1223.txt`
- `validate` 结果：`ok=true`、`hits=[]`、`length=320`、退出码 0
- 候选 md5 `5e8bd4bc5ac22b91a6bd01ba17d2a40b`
- 稿面：`~/wf-zhuque-export-20261028/candidate-draft-exp_scifi_texture_1223.md`

**配置变更**（一次 RPC）：
- `v_current`：genres 追加 scifi 6 词（科幻、末世、游戏、灵异、军事、惊悚），weight 0.7、enabled=true 不变
- 新候选：id `exp_scifi_texture_1223`，instruction 只存 320 字增量，tiers `["red"]`，genres 同 6 词，weight 0.3、enabled=true
- 其他候选 instruction 逐字节透传，md5 全部核对一致

### 3. PR-F：无

- 无有效候选净效应越轮换线，更无连续两期确认
- 本期无收割 PR

## 六、写库验证

本期两次 `admin_set_zhuque_optimization` 写入：

1. v2.1 兼容性预检退役 history + 清理 v_current history genres；
2. 下发 scifi 增量 + v_current 追加 scifi genres。

最终读回（`app_settings` 与 `public.get_zhuque_optimization()` 一致）：
- `updated_at = 2026-12-23 02:03:28 UTC`，配置 md5 `169e7cc804ce0c772a8e7d5165fc5d83`
- 候选 7 个、telemetry_enabled=true、weight 全部在 [0,1]
- `v_current`：weight 0.7、enabled=true、genres 6 词、instruction 空
- `exp_history_texture_1214`：weight 0、enabled=false，条目保留
- `exp_scifi_texture_1223`：weight 0.3、enabled=true、tiers=["red"]、genres 6 词、instruction md5 `5e8bd4bc5ac22b91a6bd01ba17d2a40b`
- 其余候选 instruction md5 全未变
- 最终 `audit`：`{"checked":7,"incompatible":[]}`

## 七、与上期对比（2026-12-22 → 2026-12-23）

1. **v2.1 契约预检落地**：history 旧候选从「运行时被弃用但池内仍启用」改为显式退役，历史 run 退出判定；v_current history genres 清理。
2. **scifi 新候选恢复上线**：12-22 因基座/契约脱节阻断，12-23 用 v2.1 残留段增量契约完成起草、validate、下发。
3. **采用信号仍不达标**：24h v_current 0.7303（上期 0.7522，略改善），12h 0.7504（上期 0.7049，变差）；均 >0.65。
4. **配置从 6 → 7**：新增 scifi 候选；活跃实验从 0 → 1。
5. **三天复盘已刷新**（12-23 09:20）：chapters clean 33671、episodes clean 9154、fewshot 3938。

## 八、提示性待办

- **下期优先看 scifi 新臂起量**：确认 scifi red 有同群 v_current 对照（v_current 已追加 6 词），样本不足只报告不判定。
- history red 仍有高残量（696 run / 53 本，0.8150），但旧 history 候选已作废；若下期重新起草，必须使用 v2.1 增量契约，不得复用旧全文。
- 当前活跃实验仅 scifi red 1 个；history red 与它仅 red 档相交，下一期在「每期新发起 ≤1」约束下可优先评估 history red。
- 采用信号近窗仍高于 0.65，继续观察发版采用与基线混合情况。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2026-12-23",
  "pool": [
    { "id": "v_current", "weight": 0.7, "enabled": true },
    { "id": "exp_history_texture_1214", "weight": 0, "enabled": false },
    { "id": "exp_scifi_texture_1223", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false }
  ],
  "telemetry": [
    { "candidate": "exp_voice_urban_soft_1107", "tier": "red", "runs": 619, "avgBest": 0.7897, "avgDrop": 0.082 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "green", "runs": 13, "avgBest": 0.432, "avgDrop": 0.1656 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "yellow", "runs": 29, "avgBest": 0.52, "avgDrop": 0.1161 },
    { "candidate": "exp_xianxia_texture_1123", "tier": "red", "runs": 21, "avgBest": 0.9012, "avgDrop": 0.0402 },
    { "candidate": "exp_xianxia_texture_1123", "tier": null, "runs": 29, "avgBest": 0.8741, "avgDrop": 0.0384 },
    { "candidate": "v_current", "tier": "green", "runs": 1208, "avgBest": 0.5524, "avgDrop": 0.1564 },
    { "candidate": "v_current", "tier": "yellow", "runs": 2331, "avgBest": 0.641, "avgDrop": 0.1292 },
    { "candidate": "v_current", "tier": "red", "runs": 2967, "avgBest": 0.8265, "avgDrop": 0.0621 },
    { "candidate": "v_current", "tier": null, "runs": 2802, "avgBest": 0.7415, "avgDrop": 0.0809 }
  ]
}
```