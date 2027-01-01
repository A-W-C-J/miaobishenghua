# 朱雀修订候选池数据优化报告（2027-01-01）

- 运行环境：生产库 wordflower-cn（cn-hangzhou），v2.1 候选契约预检 + 近 14 天统计
- 统计窗口：DB `now() = 2027-01-01 02:00:40 UTC`（即 2026-12-18 02:00 UTC → 2027-01-01 02:00 UTC）
- 判据来源：`.agents/skills/zhuque-optimization` v2.1.0（候选兼容性预检 + PR-C/D/F）、`zhuque-system`
- **本期结论：兼容性预检无 incompatible；scifi/history 新臂仍样本不足，均不触发熔断；xianxia green 高残量格子触发 PR-C，已下发 321 字残留段增量 `exp_xianxia_texture_0101`。无 PR-D 动作，无收割。**

## 一、候选兼容性预检（v2.1）

当前配置导出到 `/tmp/zhuque-optimization-2027-01-01.json`，运行：

```bash
node apps/desktop/scripts/zhuque-candidate-contract.mjs audit /tmp/zhuque-optimization-2027-01-01.json
```

结果：`{"checked":8,"incompatible":[]}`。本期无兼容性退役动作；旧 `exp_history_texture_1214` 继续按 12-23 预检结果保持禁用，其历史 run 排除判定。

## 二、配置现状与人工干预核对

操作前 `updated_at = 2026-12-26 02:02:51 UTC`，与上期一致；自上期后未变动，**无人工干预**。操作前 md5 `bfb6e80b8b3a65eca663373e20d9ea44`。

操作后 `updated_at = 2027-01-01 02:01:52 UTC`，md5 `17d9c2fa39f2b285e3980371bde7ad23`，候选 9 个。

| 候选 | weight | enabled | tiers | genres | instruction md5 | 状态 |
|---|---:|---|---|---|---|---|
| v_current | 0.7 | true | [] | scifi 6 + history 7 + xianxia 8（21） | `d41d8cd98f00b204e9800998ecf8427e` | 基线臂 |
| exp_history_texture_1214 | 0 | false | red | history 7 | `b16515911315d62cb2c18a813de4df12` | 12-23 预检退役 |
| exp_history_texture_1226 | 0.3 | true | red | history 7 | `02643dcec427f36b50e171de81f5d3f2` | 12-26 下发，样本不足 |
| exp_scifi_texture_1223 | 0.3 | true | red | scifi 6 | `5e8bd4bc5ac22b91a6bd01ba17d2a40b` | 12-23 下发，样本不足 |
| exp_xianxia_texture_0101 | 0.3 | true | green | xianxia 8 | `d73889694f6a8dce0ec444d34127bfb3` | 本期下发 |
| exp_voice_urban_1031 | 0 | false | green, yellow | urban 8 | `10345524e6ae81f5e9e981a047ed1725` | 退役存档 |
| exp_voice_urban_soft_1107 | 0 | false | red | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 12-17 平局退役 |
| exp_voice_urban_soft_1107g | 0 | false | green | urban 8 | `59635690a2b9a6514e3e97f3fbb1ad07` | 已熔断退役 |
| exp_xianxia_texture_1123 | 0 | false | [] | xianxia 8 | `e1b84d4cf410d03d62d570451c16c78e` | 12-11 平局退役 |

铁律：候选 9 ≤ 12；weight 均在 [0,1]；v_current enabled=true、weight=0.7；telemetry_enabled=true；最终 audit 无 incompatible。

## 三、采用信号（发版读数）

| 窗口 | 候选 | runs / books | avg_best | avg_drop | 判定 |
|---|---|---:|---:|---:|---|
| 24h | v_current | 584 / 89 | 0.7920 | 0.0594 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 12h | v_current | 245 / 36 | 0.8496 | 0.0384 | runs ≥100，但 avg_best > 0.65，条件①未达标 |
| 24h / 12h | exp_texture_1029 | 0 / 0 | — | — | 近窗无 run，条件② N/A |

**采用信号未达标。** 两种达标路径均不成立；近窗残量明显高于 0.65。

## 四、有效候选遥测统计（近 14 天，排除旧契约 history 候选）

`avg_drop = round_trace[0].pre − best_conf`；`pass02 = best_conf < 0.2`；`still80 = best_conf ≥ 0.8`；`worse_after = best_conf > round_trace[0].pre`。括号内为占比。

| 候选 | 档位 | runs / books | avg_best | avg_drop | avg_rounds | pass02 | still80 | worse_after |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| exp_history_texture_1226 | red | 28 / 6 | 0.8196 | 0.0567 | 1.75 | 0 | 18 (64.3%) | 3 (10.7%) |
| exp_history_texture_1226 | null | 1 / 1 | 0.9999 | 0.0000 | 2.00 | 0 | 1 (100%) | 0 |
| exp_scifi_texture_1223 | red | 30 / 7 | 0.9690 | 0.0024 | 1.50 | 0 | 29 (96.7%) | 2 (6.7%) |
| v_current | green | 808 / 62 | 0.5781 | 0.1469 | 1.65 | 54 (6.7%) | 182 (22.5%) | 91 (11.3%) |
| v_current | yellow | 1390 / 111 | 0.6500 | 0.1062 | 1.85 | 29 (2.1%) | 415 (29.9%) | 183 (13.2%) |
| v_current | red | 1592 / 130 | 0.8446 | 0.0511 | 1.96 | 11 (0.7%) | 1077 (67.7%) | 135 (8.5%) |
| v_current | null | 5257 / 900 | 0.7460 | 0.0654 | 1.59 | 59 (1.1%) | 2556 (48.6%) | 544 (10.3%) |

`exp_history_texture_1214` 历史 run 继续排除；`exp_xianxia_texture_0101` 刚下发，无 run。

### 题材层统计

books 列为 `distinct project_id`。

| 题材组 | 候选 | 档位 | runs / books | avg_best | avg_drop |
|---|---|---|---:|---:|---:|
| history | exp_history_texture_1226 | red | 28 / 6 | 0.8196 | 0.0567 |
| history | v_current | red | 313 / 30 | 0.8550 | 0.0480 |
| history | 全池（有效） | red | 341 / 30 | 0.8521 | 0.0487 |
| history | v_current | green | 252 / 13 | 0.5910 | 0.1317 |
| history | v_current | yellow | 189 / 19 | 0.6386 | 0.1060 |
| history | v_current | null | 1130 / 174 | 0.8058 | 0.0493 |
| scifi | exp_scifi_texture_1223 | red | 30 / 7 | 0.9690 | 0.0024 |
| scifi | v_current | red | 247 / 19 | 0.9104 | 0.0470 |
| scifi | 全池（有效） | red | 277 / 20 | 0.9167 | 0.0422 |
| scifi | v_current | green | 282 / 11 | 0.6599 | 0.0933 |
| scifi | v_current | yellow | 76 / 13 | 0.6561 | 0.0953 |
| scifi | v_current | null | 829 / 137 | 0.7670 | 0.0572 |
| xianxia | 全池（有效） | green | 176 / 6 | 0.7470 | 0.0594 |
| xianxia | 全池（有效） | red | 336 / 22 | 0.8182 | 0.0503 |
| xianxia | 全池（有效） | yellow | 234 / 14 | 0.6998 | 0.0742 |
| xianxia | 全池（有效） | null | 865 / 163 | 0.7544 | 0.0564 |
| urban | 全池（有效） | red | 794 / 59 | 0.8542 | 0.0546 |

## 五、判定与动作

### 1. exp_scifi_texture_1223（scifi red）：方向仍危险，样本不足，不动作

同层对比：Δavg_best = 0.9690 − 0.9104 = **+0.0586**；Δavg_drop = 0.0024 − 0.0470 = **−0.0446**。方向继续同时越过熔断双线（+0.05 / −0.03），但实验臂仅 30 run / 7 本，未达到 50 run / 8 本门槛；基线 247 / 19 本已达标。

- 熔断：**不执行**，样本不足只报告
- 轮换 / 退役：不适用
- 动作：weight 0.3、enabled=true 不动
- 距离门槛：还差 20 run、1 本；若样本补足后方向保持，将直接触发保护性熔断

### 2. exp_history_texture_1226（history red）：方向改善，样本不足，不动作

同层对比：Δavg_best = 0.8196 − 0.8550 = **−0.0354**；Δavg_drop = 0.0567 − 0.0480 = **+0.0087**。实验臂 28 run / 6 本，基线 313 / 30 本；两侧门槛均未满足。

- 熔断 / 轮换 / 退役：不执行
- 动作：weight 0.3、enabled=true 不动
- 距离门槛：还差 22 run、2 本；当前方向改善但样本量不足以判定

### 3. 退役候选

- `exp_history_texture_1214`：12-23 预检退役，历史 run 无效，不参与判定
- `exp_voice_urban_soft_1107`、`exp_voice_urban_soft_1107g`、`exp_xianxia_texture_1123`、`exp_voice_urban_1031`：保持退役存档，无新增 run

### 4. PR-C：xianxia green 触发并下发

**触发格子**：xianxia × green，176 run / 6 本，avg_best **0.7470** ≥ 0.70；xianxia 组无 enabled 非 v_current 候选（旧 1123 已退役）。

**受试群体**：当前活跃实验为 scifi red 与 history red；新 xianxia green 与两者题材不相交、档位 green 与 red 不相交，相交活跃数 = 0 < 2；全局活跃 2 → 3，达到上限。

**基座契约**：
- `node apps/desktop/scripts/zhuque-candidate-contract.mjs base`
- 基座 md5 `ac0808cbbe8fa261cba1c7a5841cad3d`
- 弃用词表：全章、全文、每段、统一文风、重写引擎、纹理改造、首段、章末、推倒重写、整章、通篇、逐段重写、所有段落

**证据摘要**：
- 低分侧：xianxia 相关 genre 582 篇 / 85 本，样本如「凿声第三下」0.1970、「玄幻,都市」0.1802、「修仙」0.1466；信息在训练、动作、身体反馈与眼前选择里给出
- 高分侧：conf≥0.8 抽样 300 篇，样本如「天没亮透」0.8176、「第三遍铃」0.8545、「第三天上午」0.9999、「发黄从文书角上」0.9178；境界/规则/契约信息连排，对白呈宣讲或推演式，修炼与异能常被抽象成光效、气势与设定说明
- 增量只写三条：境界面板减量、规则契约对白去宣讲化、修炼异能过程身体化；不复制基座、不要求处理未命中内容、不设固定配额

**机械校验**：
- 纯文本：`/tmp/candidate-exp_xianxia_texture_0101.txt`
- `validate` 结果：`ok=true`、`hits=[]`、`length=321`、退出码 0
- 候选 md5 `d73889694f6a8dce0ec444d34127bfb3`
- 稿面：`~/wf-zhuque-export-20261028/candidate-draft-exp_xianxia_texture_0101.md`

**配置变更**（一次 RPC）：
- `v_current`：genres 追加 xianxia 8 词（玄幻、修仙、仙侠、练气、筑基、宗门、剑修、逆天），共 21 词；weight 0.7、enabled=true 不变
- 新候选：id `exp_xianxia_texture_0101`，instruction 只存 321 字增量，tiers `["green"]`，genres 同 8 词，weight 0.3、enabled=true
- 其他候选 instruction 逐字节透传，md5 全部核对一致

### 5. PR-F：无

- scifi 未过样本门槛，不能判定胜者
- history 未过样本门槛，不能判定胜者
- xianxia 刚下发无数据
- 本期无收割 PR

## 六、写库验证

本期一次 `admin_set_zhuque_optimization` 写入（xianxia 增量 + v_current 追加 xianxia genres），读回验证：

- `updated_at = 2027-01-01 02:01:52 UTC`，配置 md5 `17d9c2fa39f2b285e3980371bde7ad23`
- `app_settings` 与 `public.get_zhuque_optimization()` 一致
- 候选 9 个、telemetry_enabled=true、weight 全部在 [0,1]
- `v_current`：weight 0.7、enabled=true、genres 21 词、instruction 空
- `exp_xianxia_texture_0101`：weight 0.3、enabled=true、tiers=["green"]、genres 8 词、instruction md5 `d73889694f6a8dce0ec444d34127bfb3`
- scifi/history 两臂保持 weight 0.3、enabled=true
- 其余候选 instruction md5 全未变
- 最终 `audit`：`{"checked":9,"incompatible":[]}`

## 七、与上期对比（2026-12-29 → 2027-01-01）

1. **scifi 方向继续不利但仍未过门槛**：上期 27 run/6 本，本期 30/7；Δbest +0.0751 → +0.0586，Δdrop −0.0436 → −0.0446。还差 20 run/1 本。
2. **history 方向转为改善但样本不足**：上期 11 run/2 本，本期 28/6；Δbest +0.0488 → −0.0354，Δdrop −0.0239 → +0.0087。还差 22 run/2 本。
3. **xianxia green 新候选上线**：176 run/6 本，avg_best 0.7470；与 scifi/history 的 red 档和题材均不相交，活跃实验升至 3。
4. **配置从 8 → 9**：新增 xianxia green 候选；v_current genres 13 → 21。
5. **采用信号明显变差**：24h v_current 0.7920（上期 0.7536），12h 0.8496（上期 0.7575）；均远高于 0.65。
6. **三天复盘已刷新**（01-01 09:16）：chapters clean 38819、episodes clean 9740、fewshot 4452。

## 八、提示性待办

- **第一优先级：scifi 新臂样本补足后的熔断复核**。当前方向已双越熔断线；还差 20 run / 1 本，若方向保持，下期按保护性熔断立即停用，不等确认期。
- history 新臂还差 22 run / 6 本；当前方向改善，补足后重点看是否达到轮换线或落入平局带。
- xianxia green 新臂下期看起量；v_current 已追加 xianxia 8 词，三组题材合计 21 词。
- 当前活跃实验 3 个（scifi red、history red、xianxia green），达到全局上限；在任一实验退役前不再发起新候选。
- 采用信号近窗显著高于 0.65，需关注发版采用与基线混合情况。
- 全池回退：无需。

## 机读数据

```json
{
  "reportDate": "2027-01-01",
  "pool": [
    { "id": "v_current", "weight": 0.7, "enabled": true },
    { "id": "exp_history_texture_1214", "weight": 0, "enabled": false },
    { "id": "exp_history_texture_1226", "weight": 0.3, "enabled": true },
    { "id": "exp_scifi_texture_1223", "weight": 0.3, "enabled": true },
    { "id": "exp_xianxia_texture_0101", "weight": 0.3, "enabled": true },
    { "id": "exp_voice_urban_1031", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107", "weight": 0, "enabled": false },
    { "id": "exp_voice_urban_soft_1107g", "weight": 0, "enabled": false },
    { "id": "exp_xianxia_texture_1123", "weight": 0, "enabled": false }
  ],
  "telemetry": [
    { "candidate": "exp_history_texture_1226", "tier": "red", "runs": 28, "avgBest": 0.8196, "avgDrop": 0.0567 },
    { "candidate": "exp_history_texture_1226", "tier": null, "runs": 1, "avgBest": 0.9999, "avgDrop": 0 },
    { "candidate": "exp_scifi_texture_1223", "tier": "red", "runs": 30, "avgBest": 0.969, "avgDrop": 0.0024 },
    { "candidate": "v_current", "tier": "green", "runs": 808, "avgBest": 0.5781, "avgDrop": 0.1469 },
    { "candidate": "v_current", "tier": "yellow", "runs": 1390, "avgBest": 0.65, "avgDrop": 0.1062 },
    { "candidate": "v_current", "tier": "red", "runs": 1592, "avgBest": 0.8446, "avgDrop": 0.0511 },
    { "candidate": "v_current", "tier": null, "runs": 5257, "avgBest": 0.746, "avgDrop": 0.0654 }
  ]
}
```