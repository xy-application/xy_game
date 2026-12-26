# 🎮 官方游戏黑盒仿真与视觉导航套件 (Game Automation & Navigation Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.57.0-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Game-red.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

专为 2.5D 与 3D 游戏自动化测试、无人值守巡检与大地图智能寻路设计的黑盒视觉导航旗舰套件。完全立足于**外部纯黑盒计算机视觉（Perception-Decision-Action 闭环）**，无需任何逆向内存读写、游戏内部注入或篡改渲染管线。深度整合单应性透视标定、JPS 跳点寻路、自主前沿战争迷雾巡检、空间指纹全局重定位、血蓝状态检测自动战斗、滤镜物品拾取、DuckDB 拓扑巡航、光流防卡死自愈以及 KMBox / Makcu 硬件外设免驱直通控制。

---

## 📖 简介 (Overview)

`xy_game` 提供了覆盖 PC 桌面端与手游领域的全栈自适应游戏仿真能力：
- **地表与视角透视投影标定 ([`GameCalibrate`](docs/GameCalibrate.md))**：
  - 支持 **2.5D ARPG/SLG 斜俯视单应性透视**、**2D 正俯视平面映射** 与 **3D 自由视角罗盘朝向 (`3D_HeadingWASD`)**。
  - 内置小地图玩家中心动态消解掩模（Self-Masking），自动抹除自身箭头光圈，保障障碍物二值化纯净度。
- **智能定向寻路导航 ([`GameNavigateTo`](docs/GameNavigateTo.md))**：
  - 基于小地图自适应局部二值化与障碍物安全膨胀（Inflation），实时计算 JPS (Jump Point Search) 最优无碰撞折线路径。
  - 支持多种移动执行器：软件级随机贝塞尔拟真点击（`BezierClick`）、KMBox 物理硬件盒子免驱点击（`KMBoxClick`）、3D 视角罗盘跟随 WASD 键盘平移（`HeadingWASD_3D`）以及联动 `xy_mobile` 驱动手游虚拟摇杆（`VirtualJoystick_Mobile`）。
- **无人值守自主前沿巡检 ([`GameFrontierExplore`](docs/GameFrontierExplore.md))**：
  - 自动聚类并提取当前小地图未探索迷雾的边缘轮廓点（Frontier Points）。
  - 基于距离耗费与未探索面积收益的信息增益效用函数，自主决策最优推进巡检航点，结合端到端仿生神经 Pilot 模型（`pilot_model.safetensors`）实现全自动跑图开荒。
- **多空间坐标矩阵投射 ([`GameCoordMap`](docs/GameCoordMap.md))**：
  - 依托单应性透视矩阵，提供小地图栅格坐标、地表物理网格坐标与主视口屏幕物理点击像素之间的精确可逆换算。
- **光流运动监测与三级自愈脱困 ([`GameStuckGuard`](docs/GameStuckGuard.md))**：
  - 引入 Lucas-Kanade 稀疏金字塔光流算法实时估算画面瞬时动量。
  - 具备三级递进式自愈脱困机制：一级短距离倒车脱离、二级闪避/跳跃技能位移、三级在代价地图（Costmap）注入动态阻抗障碍，彻底杜绝贴墙卡模死锁。
- **KMBox / Makcu 硬件外设物理直通 ([`GameHardwareInput`](docs/GameHardwareInput.md))**：
  - 原生支持 KMBox B+ 串口、KMBox Net UDP 高速网络硬件盒子与 Makcu ESP32-S3 串口外设，以纯物理 USB HID 设备形态注入真实键鼠信号，天然免疫各大反作弊系统驱动层拦截。
- **空间指纹全局重定位 ([`GameRelocalize`](docs/GameRelocalize.md))**：
  - 纯视觉提取旋转不变性空间特征矩阵，在内置 DuckDB 空间记忆网中模糊检索匹配，解算当前地图 ID、拓扑节点与物理坐标。
- **游戏血蓝状态检测 ([`GameHudStatus`](docs/GameHudStatus.md))**：
  - 工业级纯视觉 HUD 感知引擎（`StatusHudDetector`），支持 PoE2 避高光圆球液面扫描、青色外弧护盾 (ES) 极坐标采样、静态框体锚点防遮挡门禁、前台切屏保护、时序中值滤波与药瓶充能检测，返回强类型 `xy.GameHudStatus` 供流程自由编排自动喝药与应急按键。
- **自动战斗与施法循环 ([`GameCombatLoop`](docs/GameCombatLoop.md))**：
  - 专注视野内敌方怪物识别（头顶血条 CV / YOLO ONNX / 混合融合）、智能锁敌自瞄、定时技能轮播与拟人化走刀走位（`StutterStep`），已与 HUD 血蓝检测彻底解耦。
- **掉落物品高亮拾取 ([`GameLootPicker`](docs/GameLootPicker.md))**：
  - 识别物品过滤器高亮彩色矩形框，提取连通域质心，配合拟真贝塞尔或 KMBox 硬件点击快速拾取宝物。
- **固定拓扑巡航 ([`GamePatrolLoop`](docs/GamePatrolLoop.md))**：
  - 读取 DuckDB `SpatialGraph` 拓扑路线，支持 LoopCycle、PingPong 多模式零漂移无缝巡线。

---

## ✨ 核心特性 (Features)

- **100% 纯视觉黑盒，零内存侵入**：从不读取游戏内部数据结构或虚表，完全依托显存抓取与计算机视觉处理，零账号封禁风控。
- **全视角形态支持**：无缝涵盖固定俯视角（2.5D ARPG/SLG）、斜视角 3D MMORPG 以及第三人称大世界开放探索。
- **端到端硬件对抗支持**：提供软硬件双模驱动通道，在对抗性竞技或严格风控场景下可一键切换为真实硬件物理级操作。
- **全平台多语言适配**：原生提供简体中文、繁体中文、英语、日语、韩语、德语与法语等 7 种官方标准多语言。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 适用视角 | 描述 | 输出类型 | 文档链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GameCalibrate` | 游戏标定与上下文配置 | 2.5D / 3D | 配置小地图 ROI、透视投影矩阵 (单应性/仿射) 及玩家中心消解掩模 | `string` | [查看文档](docs/GameCalibrate.md) |
| `GameNavigateTo` | 定向寻路导航 | 2.5D / 3D / 手游 | 二值化小地图并规划从当前坐标到目标点的最优路径，驱动角色移动直到抵达 | `boolean` | [查看文档](docs/GameNavigateTo.md) |
| `GameFrontierExplore` | 自主前沿巡检 | 2.5D / 3D | 全自动前沿迷雾边界聚类与自主推进探索，内置光流防卡死脱困与 Neural Pilot | `string` | [查看文档](docs/GameFrontierExplore.md) |
| `GameCoordMap` | 坐标矩阵投射 | 2.5D / 3D | 利用透视矩阵将小地图/栅格点逆映射为视口绝对像素或归一化坐标 | `string` | [查看文档](docs/GameCoordMap.md) |
| `GameStuckGuard` | 光流卡死监测与脱困 | 通用 | 基于稀疏光流检测游戏画面位移量，发生卡死时触发分级脱困与局部代价地图阻断 | `string` | [查看文档](docs/GameStuckGuard.md) |
| `GameHardwareInput` | KMBox / Makcu 硬件外设控制 | 通用物理外设 | 通过 USB 串口 (KMBox B+ / Makcu) 或高速 UDP (KMBox Net) 物理硬件级绕过反作弊键鼠模拟 | `string` | [查看文档](docs/GameHardwareInput.md) |
| `GameRelocalize` | 空间指纹全局重定位 | 通用 2.5D / 3D | 提取小地图旋转不变性指纹，在 DuckDB 空间记忆库中快速检索比对定位 | `string` | [查看文档](docs/GameRelocalize.md) |
| `GameCombatLoop` | 自动战斗与施法循环 | ARPG / MMORPG | 敌方怪物识别（血条 CV / YOLO ONNX / 混合融合）、锁敌自瞄、技能轮播与走刀拉扯 | `GameCombatResult` | [查看文档](docs/GameCombatLoop.md) |
| `GameHudStatus` | 游戏血蓝状态检测 | PoE2 / ARPG / MMO | 工业级纯视觉血/蓝/护盾(ES)/锚点防遮挡/中值滤波与药瓶充能检测 | `GameHudStatus` | [查看文档](docs/GameHudStatus.md) |
| `GameLootPicker` | 掉落物品拾取 | ARPG / 刷宝 | 解析物品过滤器高亮文本框颜色，提取连通域底边中心并自动拟真点击拾取 | `GameLootResult` | [查看文档](docs/GameLootPicker.md) |
| `GamePatrolLoop` | 固定拓扑巡航 | 通用巡逻 | 加载 DuckDB 拓扑路线图，支持 LoopCycle / PingPong 无缝死循环与零漂移巡航 | `GamePatrolResult` | [查看文档](docs/GamePatrolLoop.md) |

---

## 📚 详细参数说明与参考 (Detailed Reference)

### 1. `GameCalibrate` - 游戏标定与上下文配置
详情请参见 5 段式完整文档: [`docs/GameCalibrate.md`](docs/GameCalibrate.md)

### 2. `GameNavigateTo` - 定向寻路导航
详情请参见 5 段式完整文档: [`docs/GameNavigateTo.md`](docs/GameNavigateTo.md)

### 3. `GameFrontierExplore` - 自主前沿巡检
详情请参见 5 段式完整文档: [`docs/GameFrontierExplore.md`](docs/GameFrontierExplore.md)

### 4. `GameCoordMap` - 坐标矩阵投射
详情请参见 5 段式完整文档: [`docs/GameCoordMap.md`](docs/GameCoordMap.md)

### 5. `GameStuckGuard` - 光流卡死监测与脱困
详情请参见 5 段式完整文档: [`docs/GameStuckGuard.md`](docs/GameStuckGuard.md)

### 6. `GameHardwareInput` - KMBox / Makcu 硬件外设控制
详情请参见 5 段式完整文档: [`docs/GameHardwareInput.md`](docs/GameHardwareInput.md)

### 7. `GameRelocalize` - 空间指纹全局重定位
详情请参见 5 段式完整文档: [`docs/GameRelocalize.md`](docs/GameRelocalize.md)

### 8. `GameCombatLoop` - 自动战斗与施法循环
详情请参见 5 段式完整文档: [`docs/GameCombatLoop.md`](docs/GameCombatLoop.md)

### 9. `GameLootPicker` - 掉落物品拾取
详情请参见 5 段式完整文档: [`docs/GameLootPicker.md`](docs/GameLootPicker.md)

### 10. `GamePatrolLoop` - 固定拓扑巡航
详情请参见 5 段式完整文档: [`docs/GamePatrolLoop.md`](docs/GamePatrolLoop.md)

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_game",
  "name": "游戏黑盒仿真与视觉导航 (Game Automation & Navigation)",
  "version": "0.54.0",
  "group": "Game",
  "group_icon": "🎮",
  "description": "提供 2.5D/3D 游戏视觉导航、透视投影标定、JPS 智能寻路、自主前沿迷雾巡检、空间指纹全局重定位、自动战斗喝药、掉落物拾取、拓扑图巡航、光流防卡死脱困与 KMBox / Makcu 硬件级人机拟真交互",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
