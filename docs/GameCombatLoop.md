# 自动战斗与施法循环 (GameCombatLoop)

`GameCombatLoop` 是 ARPG 与 MMO 游戏自动化中的“战术战斗与生存自愈中枢”。在巡航、前沿探索或副本刷怪过程中，自动化调度角色血量/护盾/蓝量监测、自动喝药补血、怪物头顶血条实时感知与锁敌自瞄、技能轮播释放，并提供可交互框选的 HUD/怪物区 ROI 配置以及与导航叠层独立共存的 Slint 透明视觉调试叠加层。

## 核心机制与算法原理

1. **状态 HUD 高频独立采样 (`StatusHudDetector`)**：HUD 采样与调试叠层刷新以约 `120ms` 独立节拍运行，与 `skill_cd_ms` 技能冷却解耦——即使设置较长技能 CD，掉血触发喝药响应依然接近瞬时，且叠层不会因心跳超时自动消失。
2. **安全防护与过场暂停**：若检测到 `is_loading`（过场加载）或 `is_dead`（角色死亡），战斗循环会自动挂起暂停，避免无谓的按键请求。
3. **阈值吃药与内置冷却**：当角色 `hp_ratio` 低于 `heal_hp_threshold` 设定值时，触发 `potion_key` 按键闭环，并带有 1.5 秒最小重触发冷却，防止瞬间喝光药水。
4. **双引擎敌方怪物识别与智能自瞄 (`EnemyDetector` + `YoloOnnxEngine`)**：
   * **头顶血条 CV 引擎**：在 `monster_roi` 内通过单遍扫描线游程提取 + 垂直带聚类检测怪物头顶血条，内置 **HUD/小地图排除区**、**长宽比（≥2.6）与填充密度（≥58%）过滤** 以及 **上下边缘对比度校验**，有效排除红色岩浆、血池、法术特效与浮空伤害数字误报。
   * **YOLO ONNX 模型引擎 (`YoloOnnx`)**：针对《最后纪元》《流放之路》等满血怪物不显示头顶血条的 ARPG，直接对 `monster_roi` 运行 ONNX Runtime 目标检测（全局 `OnceLock` 会话缓存、Windows NVIDIA CUDA 优先 + CPU Level 3 兜底，单帧 0 重复加载模型）。原生兼容 Ultralytics YOLOv8/YOLO11 标准输出 `[1, 4+nc, N]`、转置 `[1, N, 4+nc]` 以及端到端内置 NMS 输出 `[1, N, 6]` / `[N, 6]`，自动读取 ONNX 内嵌 `metadata_props["names"]` 或同级 `classes.txt`/`labels.txt` 类别表，自动抑制 `player`/`ally`/`minion`/`pet`/`npc`/`loot`/`portal` 等非敌方类别，并执行画面中心主角自排除与躯干中上部（`y + 0.45 * h`）精准自瞄。
   * **混合融合模式 (`Hybrid`，推荐)**：同时运行 YOLO 躯体识别与多色血条 CV 检测——未受伤满血怪由 YOLO 提前锁定，已受伤/精英/Boss 怪自动关联头顶血条以附带实时残血比例并按血条颜色自动升级威胁等级（`Normal` → `Elite` / `Boss`）；若未放置 `.onnx` 模型，自动安全降级为 `HealthBarMulti` 血条识别。
   * **智能选敌与宽限期**：结合威胁等级（Boss > Elite > Normal）加权距离自动锁定主目标，附带 `400ms` 目标丢失宽限窗口，避免怪物短瞬被技能特效遮挡导致连招断档。
5. **技能轮播与走刀走位 (`StutterStep`)**：按 `skill_cd_ms` 轮流下发 `skill_keys`。开启 `StutterStep` 时，围绕当前游戏预设标定的角色脚底锚点（`player_screen_pos`）执行拟人化走打位移。
6. **多图层实时调试叠层 (`debug_overlay`)**：支持 `Overlay`（边打边看）与 `ObserveOnly`（纯观察零键鼠输入）模式，在 Slint 透明穿透窗口上实时标注血条 ROI、蓝条 ROI、中心过场/死亡监控框、怪物区 ROI、分色敌方框（普通红 / 精英金 / Boss 紫 + `★` 主目标标记 + `[Y]`/`[Y+HP]` 来源标识与类别/置信度/残血）、主目标躯干十字准星与走打预览点；所有框线均严格绘制在采样 ROI 外部，避免叠层污染视觉采样，且可与 `GameFrontierExplore` 导航叠层跨 Tab 同时开启。

## 面板顶部工具条 (Header Toolbar)

* **🩸 框选血条 ROI (`pick_hp_roi`)**：隐藏主窗口并唤起测量叠加层，在游戏画面直接拉框选取血量球或血条区域，自动填入 `hp_roi`。
* **💧 框选蓝条 ROI (`pick_mana_roi`)**：隐藏主窗口并唤起测量叠加层，在游戏画面直接拉框选取蓝量球或能量条区域，自动填入 `mana_roi`。
* **👾 框选怪物区 ROI (`pick_monster_roi`)**：隐藏主窗口并唤起测量叠加层，在游戏画面直接拉框选取怪物检测视野区，自动填入 `monster_roi`。

## 运行参数

* **自动喝药血量百分比 (`heal_hp_threshold`)**
  * 类型: `number` (Integer)，默认值: `50`
  * 描述: 触发喝药补血的角色 HP 百分比下限 (1~100)。常用预设：`30`, `50`, `70`。
* **药水按键 (`potion_key`)**
  * 类型: `string`，默认值: `"1"`
  * 描述: 吃药对应的快捷键。常用预设：`"1"`, `"2"`, `"Q"`。
* **技能热键组合 (`skill_keys`)**
  * 类型: `string`，默认值: `"Q, W, E, R"`
  * 描述: 逗号分隔的技能释放热键序列，按顺序轮流循环下发。
* **技能释放 CD 间隔 (`skill_cd_ms`)**
  * 类型: `number` (Integer)，默认值: `800`
  * 描述: 每次技能释放之间的冷却间隔（毫秒）。
* **战术模式 (`combat_style`)**
  * 类型: `enum`，默认值: `"StandAndCast"`
  * 可选值：`StandAndCast`（原地站桩施法） / `StutterStep`（走打结合）。
* **战斗循环维持时长 (`duration_sec`)**
  * 类型: `number` (Integer)，默认值: `10`
  * 描述: 本次战斗循环运行的总时间上限（秒）。
* **血条/血球区域 ROI (`hp_roi`)**
  * 类型: `Rect`，默认值: `"[0, 0, 0, 0]"`
  * 描述: 游戏视口内的像素矩形 `[x, y, w, h]` 或归一化比例 `[0..1]`。保持 `[0, 0, 0, 0]` 时自动继承当前游戏预设；像素 ROI 支持随分辨率变化按锚点自适应缩放。
* **蓝条/能量球区域 ROI (`mana_roi`)**
  * 类型: `Rect`，默认值: `"[0, 0, 0, 0]"`
  * 描述: 蓝量球/能量条区域，规则同 `hp_roi`。
* **HUD 血蓝条形态 (`hud_layout`)**
  * 类型: `enum`，默认值: `"Auto"`
  * 可选值：`Auto`（自动继承游戏预设） / `ArpgDualOrb`（圆形血蓝球垂直扫描） / `HorizontalBar`（横向血蓝条水平扫描）。
* **怪物检测视野区域 ROI (`monster_roi`)**
  * 类型: `Rect`，默认值: `"[0, 0, 0, 0]"`
  * 描述: 怪物检测扫描视野区；保持 `[0, 0, 0, 0]` 时默认使用中央安全战斗区 `[0.12, 0.10, 0.76, 0.68]`，自动避开底部技能栏、血蓝球及右上角小地图。
* **敌方怪物识别模式 (`enemy_detection_mode`)**
  * 类型: `enum`，默认值: `"Off"`
  * 可选值：
    * `Off`：关闭怪物检测，按固定节拍盲打（完全兼容旧版流程）。
    * `HealthBarRed`：检测红色敌方头顶血条，仅视野内有怪（含 400ms 宽限期）时施放技能并自动瞄准主目标躯干。
    * `HealthBarMulti`：同时检测普通红条、精英金橙条与 Boss 紫条，优先锁定精英/Boss 并自瞄施法。
    * `YoloOnnx`：使用本地 YOLO ONNX 模型直接识别怪物本体（无需血条，适合《最后纪元》《流放之路》等满血无血条游戏），有怪才放技能并自动瞄准躯干。
    * `Hybrid`（推荐）：融合 YOLO ONNX 模型与多色血条 CV——满血怪由 YOLO 提前识别，受伤/精英/Boss 自动关联血条附带残血与威胁等级；未配置 `.onnx` 模型时自动降级为 `HealthBarMulti`。
    * `DetectOnly`：仅检测并在调试叠层标框与显示瞄准点（存在模型时自动启用 YOLO+CV 融合），不拦截施法也不抢占鼠标（适合调优模型与阈值）。
* **怪物检测 YOLO 模型路径 (`enemy_model_path`)** *(仅当模式为 `YoloOnnx` / `Hybrid` / `DetectOnly` 时显示)*
  * 类型: `Path`，默认值: `""`
  * 描述: 自定义 `.onnx` 文件或模型目录路径。留空时自动加载标准路径 `<Documents>/Xy/models/enemy_detection/enemy_yolo.onnx`（目录下亦自动探测 `best.onnx` / `model.onnx` / 首个 `*.onnx`）。
* **YOLO 怪物置信度阈值 (`enemy_conf_threshold`)** *(仅当模式为 `YoloOnnx` / `Hybrid` / `DetectOnly` 时显示)*
  * 类型: `Real`，默认值: `"0.35"`
  * 描述: YOLO 检测置信度门槛 (`0.05 ~ 0.95`)，常用预设 `0.25` / `0.35` / `0.50`。
* **实时战斗调试叠加层 (`debug_overlay`)**
  * 类型: `enum`，默认值: `"Off"`
  * 可选值：`Off`（关闭） / `Overlay`（实时透明叠层） / `ObserveOnly`（纯观察模式，不发任何键鼠操作，用于安全验证血蓝与怪物检测准确度）。

## YOLO ONNX 模型准备与导出指南

推荐基于 Ultralytics **YOLO11n / YOLOv8n** 针对目标游戏标注 200~500 张实战截图（类别推荐：`enemy`, `elite`, `boss`，如需排除己方召唤物可额外标 `minion`/`player`），并导出标准 ONNX：

```bash
yolo export model=best.pt format=onnx imgsz=640 simplify=True
```

将生成的 `.onnx` 文件放入 `<Documents>/Xy/models/enemy_detection/enemy_yolo.onnx`，或在 `enemy_model_path` 字段中直接选择该文件即可生效。若模型未在 ONNX 元数据内嵌 `names`，可在同目录放置每行一个类别名的 `classes.txt` 或 `<模型名>.names.txt`。

## 输出与上下文变量

* **返回值类型**: `GameCombatResult` (Object)
* **结构字段说明**:
  * `success` (`boolean`): 战斗循环是否正常完成。
  * `potion_count` (`integer`): 本次战斗消耗的药水数量。
  * `skills_cast_count` (`integer`): 本次战斗释放的技能总次数。
  * `enemies_detected_frames` (`integer`): 本次循环中检测到敌方怪物的帧数。
  * `max_enemies_seen` (`integer`): 单帧同时检测到的最大怪物数量。
  * `hud_status` (`object`): 最后一帧检测到的血蓝状态数据（包含 `hp_ratio`, `ward_ratio`, `mana_ratio`, `is_loading`, `is_dead`）。
  * `status_message` (`string`): 战斗总结日志文本。

## 使用示例

### 示例 1：纯观察模式验证 YOLO + 血条融合检测（推荐调试流程）

```json
{
    "tag": "GameCombatLoop",
    "heal_hp_threshold": 50,
    "hp_roi": "[58, 886, 230, 173]",
    "mana_roi": "[1632, 886, 230, 173]",
    "monster_roi": "[230, 108, 1459, 734]",
    "hud_layout": "ArpgDualOrb",
    "enemy_detection_mode": "Hybrid",
    "enemy_model_path": "",
    "enemy_conf_threshold": "0.35",
    "debug_overlay": "ObserveOnly",
    "duration_sec": 30
}
```

### 示例 2：YOLO + 血条混合自瞄 + 高频走打 + 低血自动喝药

```json
{
    "tag": "GameCombatLoop",
    "heal_hp_threshold": 40,
    "potion_key": "Q",
    "skill_keys": "1, 2, 3, 4",
    "skill_cd_ms": 400,
    "combat_style": "StutterStep",
    "enemy_detection_mode": "Hybrid",
    "enemy_model_path": "C:/models/enemy_detection/last_epoch_yolo11n.onnx",
    "enemy_conf_threshold": "0.35",
    "debug_overlay": "Overlay",
    "duration_sec": 30
}
```
