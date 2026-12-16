# 自主前沿巡检 (GameFrontierExplore)

`GameFrontierExplore` 是全自动无人值守前沿探索（Frontier Exploration）与黑盒自动化巡检的核心动作。自动在小地图上聚类未探索的战争迷雾边界点，利用信息增益与距离代价函数实时决策最优推进目标；结合端到端仿生神经 Pilot 模型（`pilot_model.safetensors`）与多级光流脱困机制，实现高适应度的自愈跑图开荒。

## 核心机制与算法原理

1. **骨架前沿轮廓提取 (`SkeletonFrontier`)**：对自适应二值化的小地图执行 Voronoi 骨架化与边界连通域检测，精准聚类出未知迷雾边缘的前沿目标簇 (Frontier Clusters)。
2. **GVD 动态几何代价地图 (`GvdCostmap`)**：基于广义沃罗诺伊图 (Generalized Voronoi Diagram) 构建全域可通行距离场，计算障碍物安全膨胀边距。
3. **信息增益效用决策 ($\lambda$-Utility)**：综合考量候选前沿点的未知开阔面积（收益）与导航路径距离（耗费），通过效用函数选出最优推进航点。
4. **端到端仿生神经 Pilot 辅助 (`use_pilot_model`)**：集成 `safetensors` 模仿学习推理引擎，当前沿视野受阻时自动无缝接管，利用神经直觉导航规避卡死。
5. **分层坡道锚点 (Z-Level Anchors) 与 Icon 优先锁定**：支持多层 3D 建筑/坡道锚点解算，并自动识别特定图标（如 `EchoMonolith`, `Portal`, `EliteBoss`）触发优先导航。

## 运行参数

* **最大巡检时长 (`max_duration_sec`)**
  * 类型: `number` (Integer)
  * 默认值: `300`
  * 描述: 自动巡检的最大运行时间（秒），时间耗尽后自动优雅退出并生成巡检报告。常用预设：`60`, `300`, `1800`, `3600`。
* **移动执行驱动模式 (`move_mode`)**
  * 类型: `enum`
  * 默认值: `"Auto"`
  * 描述: 角色位移驱动通道。可选值：`Auto`, `BezierClick`, `HeadingWASD_3D`, `KMBoxClick`, `VirtualJoystick_Mobile`。
* **障碍物膨胀半径 (`inflation_radius`)**
  * 类型: `number` (Integer)
  * 默认值: `4`
  * 描述: 障碍物边界的安全膨胀像素半径 (px)，避免角色贴近墙体导致卡死。常用预设：`2`, `4`, `6`, `8`。
* **探索收益面积权重 (`utility_weight`)**
  * 类型: `real`
  * 默认值: `1.5`
  * 描述: 效用函数中前沿未探索面积的加权系数 $\lambda$。数值越大越倾向于长途奔赴大片迷雾；数值较小则优先清理眼前小片未知区域。常用预设：`1.0`, `1.5`, `2.0`。
* **启用自愈脱困状态机 (`auto_recovery`)**
  * 类型: `boolean`
  * 默认值: `true`
  * 描述: 检测到连续位移接近 0 时，自动触发多级脱困动作并在局部代价地图注入阻抗惩罚。常用预设：`true`, `false`。
* **地图切换/自愈按键 (`heal_key`)**
  * 类型: `string`
  * 默认值: `"None"`
  * 描述: 脱困或界面恢复按键。常用预设：`"Tab"`, `"m"`, `"Esc"`, `"None"`。
* **分层路网坡道锚点 (`z_level_anchors`)**
  * 类型: `string` (JSON)
  * 默认值: `"[]"`
  * 描述: 3D 高低差/坡道/桥梁锚点坐标 JSON 数组字符串。
* **仿生神经巡航辅助 (`use_pilot_model`)**
  * 类型: `enum`
  * 默认值: `"Auto"`
  * 描述: 是否启用端到端模仿学习模型（`pilot_model.safetensors`）辅助探索。`Auto` 模式下若检测到训练模型存在则自动开启。可选值：`"Auto"`, `"True"`, `"False"`。
* **自定义模型文件路径 (`pilot_model_path`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 自定义 `.safetensors` 模型路径；留空时自动读取默认存储路径。
* **目标锁定 Icon 优先级 (`icon_target_priority`)**
  * 类型: `string`
  * 默认值: `"EchoMonolith,Portal,EliteBoss"`
  * 描述: 小地图高价值图标匹配与优先探索锁定顺序。

## 输出与上下文变量

* **返回值类型**: `string`
* **返回值描述**: 巡检总结报告 JSON 字符串，包含已探索面积比例、访问航点数、脱困触发次数以及终止原因（例如 `GameExploreResult`）。

## 使用示例

```json
{
    "tag": "GameFrontierExplore",
    "max_duration_sec": 600,
    "move_mode": "Auto",
    "inflation_radius": 5,
    "utility_weight": 1.8,
    "auto_recovery": true,
    "heal_key": "Tab",
    "use_pilot_model": "Auto",
    "icon_target_priority": "EchoMonolith,Portal,EliteBoss"
}
```
