# 定向寻路导航 (GameNavigateTo)

`GameNavigateTo` 是智能路径规划与角部位移控制的核心动作。对小地图进行自适应动态二值化与障碍物安全膨胀，使用 JPS (Jump Point Search) 或 A* 算法规划无碰撞最优折线路径。通过拟人化贝塞尔点击、KMBox 硬件输入、3D 键盘朝向（WASD）或手游虚拟摇杆驱动角色移动，实时闭环纠偏直到抵达终点。

## 核心机制与算法原理

1. **小地图自适应二值化与障碍物膨胀**：对截取的小地图 ROI 进行灰度与通道二值化分割，施加像素级安全膨胀半径，彻底隔绝墙体与悬崖死角。
2. **JPS 跳点路径规划 (Jump Point Search)**：基于均匀网格可通行阵列，以对称性剪枝（Symmetric Pruning）快速搜索跳点，毫秒级得出无碰撞最短折线路径。
3. **多模态位移驱动通道 (`move_mode`)**：
   * `BezierClick`: 软件级随机贝塞尔拟真曲线鼠标地表点击。
   * `KMBoxClick`: 硬件盒子物理 USB HID 零驱动点击（绕过反作弊）。
   * `HeadingWASD_3D`: 3D 摄像机罗盘朝向解算与 WASD 键盘平移。
   * `VirtualJoystick_Mobile`: 联动 `xy_mobile` 驱动手游屏幕虚拟摇杆。
4. **神经 Pilot 避障兜底 (`use_pilot_model`)**：当 JPS 几何规划在狭窄路口或复杂阻隔受阻时，无缝切换为端到端模仿学习神经网络推演朝向，动态穿过卡点。

## 运行参数

* **目标小地图坐标 (`target_coord`)**
  * 类型: `string`
  * 默认值: `"[100, 100]"`
  * 描述: 终点位置在小地图局部坐标系中的坐标 `[x, y]`。
* **移动执行驱动模式 (`move_mode`)**
  * 类型: `string`
  * 默认值: `"BezierClick"`
  * 描述: 角色位移与交互驱动方式。常用预设：
    * `BezierClick`: 软件级随机贝塞尔拟真鼠标地面点击。
    * `KMBoxClick`: 硬件盒子物理 USB HID 点击（完全免驱绕过反作弊检测）。
    * `HeadingWASD_3D`: 3D 摄像机罗盘朝向微调与键盘 WASD 向量移动。
    * `VirtualJoystick_Mobile`: 通过 `xy_mobile` 驱动手游屏幕虚拟摇杆平滑滑动。
* **抵达判定半径 (`arrival_radius`)**
  * 类型: `number` (Integer)
  * 默认值: `6`
  * 描述: 玩家当前坐标距离目标点小于此像素阈值时判定为成功抵达。常用预设：`4`, `6`, `10`, `15`。
* **最大移动超时 (`timeout_ms`)**
  * 类型: `number` (Integer)
  * 默认值: `30000`
  * 描述: 单次寻路最大允许运行时间（毫秒），超时仍未抵达将自动停止并返回 `false`。常用预设：`10000`, `30000`, `60000`。
* **仿生神经导航避障 (`use_pilot_model`)**
  * 类型: `enum`
  * 默认值: `"Auto"`
  * 描述: 是否启用端到端模仿学习模型（`pilot_model.safetensors`）辅助避障。`Auto` 模式下若检测到训练模型存在则自动开启。可选值：`"Auto"`, `"True"`, `"False"`。
* **自定义模型文件路径 (`pilot_model_path`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 自定义 `.safetensors` 模型路径；留空时自动读取默认存储路径。

## 输出与上下文变量

* **返回值类型**: `boolean`
* **返回值描述**: 寻路导航执行结果。`true` 表示成功规划并抵达目标点；`false` 表示路径阻断、被障碍物阻隔或超时。

## 使用示例

```json
{
    "tag": "GameNavigateTo",
    "target_coord": "[150, 85]",
    "move_mode": "HeadingWASD_3D",
    "arrival_radius": 8,
    "timeout_ms": 20000,
    "use_pilot_model": "Auto"
}
```
