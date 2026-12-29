# 游戏血蓝状态检测 (GameHudStatus)

`GameHudStatus` 是 `xy_game` 中面向《流放之路 2 (PoE2)》《暗黑破坏神 4》《最后纪元》及各类 ARPG / MMO / 手游打造的工业级 HUD 状态感知动作，底层由 `StatusHudDetector` 与高频常驻抓帧池 `CaptureSessionPool`（单帧多 ROI 原子批量切图）驱动。

与 `GameCombatLoop` 彻底解耦后：
- **默认后台非阻塞守护模式（`monitor_mode = "Background"`，`AsyncCallback` / `SyncCallback` 事件监听）**：节点立即采首帧返回并拉起独立后台高频守护线程（默认 `40ms` / 25Hz），**不阻塞后续 `GameCombatLoop` / `GameFrontierExplore` / `GameNavigateTo` 主流程**，单节点即可独立持续运行直至手动停止或达到 `duration_sec` 上限；
- **默认纯感知 / 可选双模自动触发（`enable_auto_trigger = true`）**：支持为血量、魔力、护盾分别配置 **直接按键**（软件 / KMBox 硬件）或 **子流程调用（`subflow:子流程名`）**，自带独立非阻塞冷却与突发急降快通；
- **挂载子节点回调分支（`AsyncCallback` / `SyncCallback`）**：按 `callback_event`（`OnTriggerOrDeath` / `OnStateChange` / `EveryTick`）向挂载的子节点自动推送 `hud`（`xy.GameHudStatus` 对象）与 `hud_event`、`hud_trigger_channel`、`hp_percent`、`is_dead` 等变量；
- **单次快照模式（`monitor_mode = "SingleShot"`）**：不启后台线程，适合临时单次查询或配合外部手动循环与 `Post Script`。

---

## 核心机制与工业级稳定性保障

1. **单帧多 ROI 原子批量取图**：
   - 基于 `CaptureSessionPool` 常驻实时流（Windows WGC / Linux Wayland & X11 / macOS ScreenCaptureKit），单次锁帧同步切出 `hp_roi`、`mana_roi`、`center_roi` 与可选药瓶槽，保证各区域严格同时间戳并消除重复窗口枚举开销。
2. **HSV 避高光圆球液面扫描 (`PoE2DualOrb` / `ArpgDualOrb`)**：
   - 基于圆内切弦宽归一化与对称边框自适应校准，消除圆球顶部/底部弦长过窄导致的低血区（0%–15%）与满血区（85%–100%）截断失真。
   - 12% 水平安全内缩自动排除金属外框，防止 PoE2 血球紧邻的 1/2 号红蓝药瓶液面污染读数。
   - 显式识别玻璃球面白色反光高光（低饱和高亮度像素），从分母中剔除高光干扰，满血/满蓝不再因玻璃反光偏低。
3. **PoE2 青色外弧能量护盾 (ES) 极坐标采样**：
   - `PoE2DualOrb` 沿血球右侧外环带（`+78°` 至 `-78°`）按 32 扇区极坐标采样青色分段弧，精准还原 `es_ratio` / `es_percent`；`ArpgDualOrb` 优先识别《最后纪元》球内紫色 Ward。
4. **双层防误触门禁 (`hud_valid` & `is_safe_to_act`)**：
   - **前台窗口门禁 (`require_foreground`)**：通过 OS 前台窗口检查，切屏（Alt+Tab）立即输出 `hud_valid = false`。
   - **静态框体锚点门禁 (`enable_anchor_guard`)**：自动锁定血球固定雕像/边角 8×8 结构指纹并计算 NCC 相似度（`PoE2DualOrb` 自动排除右侧动态 ES 弧），打开背包、天赋树、世界地图、NPC 交易、ESC 菜单或 PoE2 图文过图界面时立即返回 `hud_valid = false`，**100% 杜绝非战斗场景误按药水**。
5. **跨调用时序中值滤波 + 突发骤降快通**：
   - 进程级会话缓存持久保持抓屏流、已锁定锚点与滚动中值窗口（默认 3 帧），彻底滤除全屏爆炸/受击闪白的单帧毛刺。
   - 若连续 2 帧确认血量骤降 `≥18%`，自动绕过中值滞后立即输出最新残血值，并实时计算 `hp_drop_rate`（`%/s`）。
6. **可选药瓶充能检测**：
   - 选配 `hp_flask_roi` / `mana_flask_roi` 框选药瓶槽位，自动识别瓶内液面输出 `hp_flask_ready` / `mana_flask_ready`，空瓶时不再无效连按。

---

## 面板顶部工具条 (Header Toolbar)

* **🩸 框选血球/血条 ROI (`pick_hp_roi`)**：拉框选取血球区域（PoE2 建议连同右侧青色 ES 外弧一起框选）并写入 `hp_roi`。
* **💧 框选蓝球/蓝条 ROI (`pick_mana_roi`)**：拉框选取蓝球/能量条区域并写入 `mana_roi`。
* **🛡️ 框选独立护盾 ROI (`pick_es_roi`)**：当 `es_detect_mode = StandaloneRoi` 时，拉框选取独立护盾条/护盾环区域并写入 `es_roi`。
* **🧪 框选血瓶槽位 ROI (`pick_hp_flask_roi`)**：可选框选 1 号血瓶图标槽位，写入 `hp_flask_roi`。
* **🔷 框选蓝瓶槽位 ROI (`pick_mana_flask_roi`)**：可选框选 2 号蓝瓶图标槽位，写入 `mana_flask_roi`。
* **🔄 重置 HUD 锚点指纹 (`reset_hud_anchor`)**：清空已锁定的静态框体锚点，下一帧自动重新锁定。

---

## 检测通道与流派适配（血 / 盾 / 蓝独立开关）

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `detect_hp` | `true` | 是否检测生命通道；**CI 1 血纯护盾流派**可设为 `false`，禁用红球扫描与低血触发 |
| `detect_mana` | `true` | 是否检测魔力通道；**血魔法 / 无蓝流派**可设为 `false`，直接跳过 `mana_roi` 截图与低蓝判断 |
| `es_detect_mode` | `Auto` | 护盾开关与位置绑定：`Auto`（跟随形态默认）/ `Off`（**纯血/纯护甲**关闭护盾防误检）/ `HpOuterArc`（血球右侧青色外弧，PoE2 & CI）/ `HpOverlay`（球内护盾/紫盾）/ `ManaOuterArc` & `ManaOverlay`（蓝球外弧/球内护盾扩展）/ `StandaloneRoi`（独立 `es_roi`） |
| `es_roi` | `[0, 0, 0, 0]` | 仅 `es_detect_mode = StandaloneRoi` 时显示的独立护盾区域 |
| `primary_vital` | `Auto` | 主生存池（`Auto` / `Hp` / `Es` / `HpAndEs` / `Mana`），决定 `vital_percent`、死亡前置判定与突发急降快通；`Auto` 在 `detect_hp=false` 且启 ES 时自动切到 `Es` |

常见 PoE / PoE2 流派配置速查：
- **纯血 / 纯护甲**：`detect_hp = true`，`es_detect_mode = Off`，`detect_mana = true`（无蓝则 `false`）。
- **CI 1 血纯护盾（PoE2 血球外围弧）**：`detect_hp = false`，`es_detect_mode = HpOuterArc`，`primary_vital = Auto`（自动切为 `Es`，复用 `hp_roi` 仅扫青色护盾弧并启用 `es_drop_rate` 急降快通）。
- **血魔法 / 怒气无蓝**：`detect_mana = false`，彻底跳过蓝球截图与触发。

---

## 运行控制参数（后台非阻塞守护循环）

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `monitor_mode` | `Background` | `Background`（后台非阻塞守护，默认，立即返回并持续轮询直至停止）/ `SingleShot`（仅采 1 帧，不启动后台线程） |
| `poll_interval_ms` | `40` | 后台守护轮询间隔（ms，范围 `16 ~ 60000`，默认 `40ms` 即 25Hz） |
| `duration_sec` | `0` | 后台守护维持时长（秒）：`0` 表示持续运行直至流程停止或被替换，正数表示运行指定秒数后自动停止（与 `GameCombatLoop` 习惯一致） |
| **Flow Structure → `Callback Trigger`** | `OnTriggerOrDeath` | 通用节点属性「流程结构」中随 `async_callback` / `sync_callback` 自动展示的动作回调触发时机：`OnTriggerOrDeath`（触发动作或死亡边沿）/ `OnStateChange`（状态或 ≥5% 血蓝变化）/ `EveryTick`（每帧回调）；旧工作流 JSON 中的 `callback_event` 仍自动向后兼容 |

---

## 内置可选触发参数 (`enable_auto_trigger = true` 时展开)

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `hp_threshold` / `hp_trigger` / `hp_cooldown_ms` | `55` / `""` / `1500` | 血量通道：填按键（如 `1` / `Q`）直接按键，填 `subflow:子流程名`（或 `@子流程名`）调用子流程并注入 `hud` 变量 |
| `mana_threshold` / `mana_trigger` / `mana_cooldown_ms` | `30` / `""` / `1500` | 魔力通道：独立非阻塞冷却，与血量互不阻塞 |
| `es_threshold` / `es_trigger` / `es_cooldown_ms` | `20` / `""` / `2000` | 护盾通道：可填位移按键（如 `Space`）或应急保命子流程 |
| `emergency_hp_threshold` / `emergency_cooldown_ms` | `30` / `350` | 极低血或骤降 `≥ 60%/s` 时，血量通道自动切换为短冷却应急重试 |
| `input_driver` | `Auto` | `Auto`（连了 KMBox/Makcu 走硬件，否则软件）/ `Software` / `Hardware` |

> **空瓶策略差异**：直接按键喝药会自动校验 `hp_flask_ready` / `mana_flask_ready`（空瓶不按）；而触发 **`subflow:` 子流程** 时会始终放行并传入 `hud`，方便在子流程内自行决定“有药喝药、没药回城”。

---

## 测试参数（属性面板「测试参数」折叠卡片）

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `debug_overlay` | `Off` | 实时 HUD 调试叠加层：`Off`（关闭）/ `Overlay`（在透明穿透叠层实时绘制血/蓝 ROI 框、阈值线与百分比读数，零键鼠操作） |
| `debug_center_box` | `OnAlert` | 仅在 `debug_overlay = Overlay` 时显示，控制屏幕中央死亡/过图检测框（`center_roi`）的绘制策略：`OnAlert`（仅死亡或黑屏过图告警时显示，推荐）/ `Always`（始终显示）/ `Hide`（隐藏中心检测框）。**仅影响调试绘制，不影响底层死亡与过图检测** |

---

## 输出对象 (`xy.GameHudStatus`)

支持在下游条件节点或脚本中直接通过动态属性引用（如 `${hud.hp_percent}`）：

| 属性名 | 类型 | 说明 |
| :--- | :--- | :--- |
| `hp_percent` / `hp_ratio` | `Real` | 滤波后的血量百分比 (`0~100`) / 比例 (`0~1`) |
| `mana_percent` / `mana_ratio` | `Real` | 滤波后的魔力百分比 (`0~100`) / 比例 (`0~1`) |
| `es_percent` / `es_ratio` | `Real` | 滤波后的能量护盾 (PoE2) / Ward (最后纪元) 百分比 / 比例 |
| `ward_percent` / `ward_ratio` | `Real` | `es_percent` / `es_ratio` 别名 |
| `vital_percent` / `vital_ratio` | `Real` | 按 `primary_vital` 归一化的主生存池百分比 / 比例（跨流派通用判断） |
| `hp_drop_rate` / `mana_drop_rate` / `es_drop_rate` | `Real` | 血量 / 魔力 / 护盾瞬时下降速率 (`%/秒`，用于突发高伤瞬回) |
| `hp_enabled` / `es_enabled` / `mana_enabled` | `Bool` | 各通道当前是否启用检测 |
| `hud_valid` | `Bool` | HUD 在场且未被遮挡（前台 + 锚点通过 + 非过图） |
| `is_safe_to_act` | `Bool` | 快捷判断：`hud_valid && !is_loading && !is_dead` |
| `anchor_confidence` | `Real` | 静态框体锚点 NCC 相似度 (`0.0~1.0`) |
| `is_foreground` | `Bool` | 目标游戏窗口是否处于前台焦点 |
| `is_loading` / `is_dead` | `Bool` | 是否处于黑屏过场 / 死亡复活界面 |
| `hp_flask_ready` / `mana_flask_ready` | `Bool` | 血瓶 / 蓝瓶是否有充能（未配置对应 ROI 时恒为 `true`） |
| `layout` / `status_message` | `String` | 当前布局形态与诊断摘要 |

---

## 推荐 PoE2 工业级自动喝药编排范式

### 模式 A：单节点后台守护（极简自动喝药，可与 `GameCombatLoop` / `GameFrontierExplore` 并行）
1. **`GameHudStatus`**（默认 `monitor_mode = Background`、`poll_interval_ms = 40`、`duration_sec = 0`、`AsyncCallback` 模式）：
   - 使用 `🎯` 选中游戏窗口标题（如 `Path of Exile 2` 或繁体 `流亡黯道 2`，`Auto` 将自动匹配 `PoE2DualOrb`）；
   - 开启 `enable_auto_trigger = true`；
   - `hp_threshold = 55`，`hp_trigger = "1"`（手游等非按键场景可填 `subflow:手游点血瓶`）；
   - `mana_threshold = 30`，`mana_trigger = "2"`；
   - `es_threshold = 20`，`es_trigger = "Space"`（或 `subflow:硬核保命`）。
2. （可选）直接在后续节点紧接 **`GameFrontierExplore`** 或 **`GameCombatLoop`** —— `GameHudStatus` 不阻塞主流程，后台守护线程会自动与战斗/寻路并发运行（键鼠通过全局输入互斥锁安全协调，抓屏共享 `CaptureSessionPool` 零重复开销）；若仅放这 1 个节点，执行器会自动常驻守护直至点击停止。
3. （可选）在 `GameHudStatus` 下方挂载子节点分支（`AsyncCallback` / `SyncCallback`）：子节点内可直接访问注入的 `${hud.hp_percent}`、`${hud.is_dead}`、`${hud.hp_flask_ready}`、`${hud_event}`、`${hud_trigger_channel}` 实现死亡停机、空瓶回城或桌面通知。

---

### 模式 B：叠加节点自带 Python `Post Script`（高级复合保命逻辑）

小友+ 执行引擎对每个动作节点均原生支持后置脚本 **`Post Script`（`node.code`）**。`GameHudStatus` 执行完成后，引擎会自动将以下变量直接注入到 Python 作用域（零序列化开销）：

| 内置变量 | 说明 |
| :--- | :--- |
| `output` | 当前帧的实时 `xy.GameHudStatus` Python 对象（可直接读 `output.is_safe_to_act`、`output.hp_percent`、`output.mana_percent`、`output.es_percent`、`output.hp_drop_rate`、`output.hp_flask_ready`、`output.is_dead` 等） |
| `vars` | 流程上下文变量字典，写入的键值会自动同步回主流程（供下游 `If` / `Switch` 引用） |
| `inputs` | 当前节点输入参数字典 |
| `log` | 日志对象（`log.info` / `log.warn` / `log.error` / `log.debug`） |

#### 实战示例 1：常规内置喝药 + `Post Script` 检测「低血且药喝光了」触发回城/暂停
开启 `enable_auto_trigger = true`（`hp_trigger = "1"` 负责日常低血喝药），同时在同一个 `GameHudStatus` 节点的 **Post Script** 中写入：

```python
# 常规低血由节点内置按 1 自动处理；此处专门兜底「残血且红瓶空了」的高危场景
if output.is_safe_to_act and output.hp_percent < 25 and not output.hp_flask_ready:
    log.warn(f"HP critical ({output.hp_percent:.1f}%) with empty HP flask! Triggering emergency portal.")
    vars["need_emergency_portal"] = True
else:
    vars["need_emergency_portal"] = False
```

下游只需接一个极简 `If`（`${need_emergency_portal} == 1`）→ 执行回城子流程或 `SendKey("Esc")` 暂停保命即可。

#### 实战示例 2：硬核 (HC) 模式突发秒杀斜率预警与死亡停机标志
```python
if output.is_dead:
    log.error("Character death detected! Halting farm loop.")
    vars["stop_farming"] = True
elif output.is_safe_to_act and output.hp_drop_rate >= 80.0 and output.es_percent < 10.0:
    log.warn(f"Burst damage spike ({output.hp_drop_rate:.0f}%/s) with broken ES!")
    vars["need_hc_logout"] = True
```
