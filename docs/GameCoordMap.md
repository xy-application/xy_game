# 坐标矩阵投射 (GameCoordMap)

`GameCoordMap` 是跨空间坐标系转换与地表物理投影的“几何换算中枢”。利用单应性透视矩阵（Homography）或仿射矩阵将小地图栅格坐标、地表物理网格坐标与主视口屏幕像素坐标进行正向与逆向双向投影互转，用于将规划路径点映射为精确的鼠标地面点击像素。

## 核心机制与算法原理

1. **单应性透视投影 (Homography Transformation)**：基于 $3 \times 3$ 透视矩阵对二维空间点进行线性与非线性透视变换：
   $$\begin{bmatrix} x' \\ y' \\ w \end{bmatrix} = \mathbf{H} \begin{bmatrix} u \\ v \\ 1 \end{bmatrix}$$
2. **多空间方向映射 (`direction`)**：
   * `MinimapToScreen`: 将小地图局部相对坐标 `[u, v]` 投影解算为游戏主视口屏幕物理点击像素 `[x, y]`。
   * `GroundToScreen`: 基于地表透视矩阵将 2.5D 平面世界网格坐标投影至主视口屏幕。
   * `ScreenToNormalized`: 将屏幕像素坐标转换为 $[0.0, 1.0]$ 范围内的归一化视口比例坐标。
3. **上下文矩阵继承**：自动读取 `ExecutionContext` 中的 `game_matrix_data` 与 `game_minimap_roi`，无需重复配置矩阵。

## 运行参数

* **输入坐标 (`input_coord`)**
  * 类型: `string`
  * 默认值: `"[0, 0]"`
  * 描述: 待转换的源二维坐标点 `[u, v]` 字符串（例如 `"[120, 45]"`）。
* **映射方向 (`direction`)**
  * 类型: `string`
  * 默认值: `"MinimapToScreen"`
  * 描述: 几何投影转换方向。常用预设：
    * `MinimapToScreen`: 小地图局部坐标转主视口屏幕物理像素。
    * `GroundToScreen`: 2.5D 平面世界坐标转屏幕像素。
    * `ScreenToNormalized`: 屏幕像素转 0.0~1.0 归一化比例坐标。

## 输出与上下文变量

* **返回值类型**: `string`
* **返回值描述**: 转换后的二维坐标点 JSON 字符串，例如 `"[960, 540]"`。

## 使用示例

```json
{
    "tag": "GameCoordMap",
    "input_coord": "[120, 45]",
    "direction": "MinimapToScreen"
}
```
