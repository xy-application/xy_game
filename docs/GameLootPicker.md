# 掉落物品拾取 (GameLootPicker)

`GameLootPicker` 是 ARPG 刷宝与地牢战利品自动化的“视觉滤镜识别与拟真拾取中枢”。基于物品过滤器（Loot Filter）产生的高亮文本框颜色特征，实时扫描游戏视口中的掉落宝物，精准定位物品点击框底边中心像素，并通过拟人化贝塞尔曲线或 KMBox 硬件外设执行自动点击拾取。

## 核心机制与算法原理

1. **颜色分割与色域掩模 (`detect_loot_boxes`)**：解析 `filter_colors` 设定的高亮颜色组合（如红/紫/金黄/粉色），在视口捕获帧中按 RGB 阀值空间快速生成候选二值化掩模。
2. **8 连通域质心与底边中心计算 (CCA)**：通过广度优先连通域分割提取各个高亮物品标签矩形，计算标签底部中心位置作为最稳妥的地面点击目标点。
3. **软硬件双模拟真点击驱动**：
   * `BezierClick`: 基于隐蔽移动算法 (`StealthMoveOptions`) 施加随机弧度贝塞尔曲线鼠标轨迹与微幅抖动，规避行为模式检测。
   * `KMBoxClick`: 自动联动当前激活的 KMBox 硬件盒子，以纯物理 HID 驱动控制真实鼠标相对平移与物理闭合点击，完全免疫反作弊监控。

## 运行参数

* **过滤器高亮颜色 (`filter_colors`)**
  * 类型: `string`
  * 默认值: `"Red,Purple,Gold,Pink"`
  * 描述: 待拾取物品文本框的过滤颜色关键字（支持英文 `Red`, `Purple`, `Gold`, `Pink` 或中文 `红`, `紫`, `黄`, `粉`）。常用预设：`"Red,Purple,Gold,Pink"`, `"Gold,Purple"`。
* **单次最大拾取数量 (`max_loot_count`)**
  * 类型: `number` (Integer)
  * 默认值: `5`
  * 描述: 单次触发拾取允许点击的最大物品数量上限。防止因全屏掉落导致角色反复原地点击。常用预设：`3`, `5`, `10`。
* **拾取点击驱动模式 (`pickup_mode`)**
  * 类型: `enum`
  * 默认值: `"BezierClick"`
  * 描述: 点击动作的驱动通道。可选值：
    * `BezierClick`: 软件级随机贝塞尔拟真曲线点击。
    * `KMBoxClick`: 硬件盒子物理 USB HID 点击（完全免驱绕过反作弊检测）。
* **视口搜索 ROI (`search_roi`)**
  * 类型: `string` (Rect)
  * 默认值: `"[0, 0, 0, 0]"`
  * 描述: 视口检索矩形区域 `[x, y, w, h]`。全零表示自动居中裁剪画面主区域。预设推荐值：`"[0, 0, 0, 0]"`, `"[300, 200, 1320, 680]"`。

## 输出与上下文变量

* **返回值类型**: `GameLootResult` (Object)
* **结构字段说明**:
  * `success` (`boolean`): 拾取流程是否成功执行。
  * `looted_items_count` (`integer`): 本次成功点击并拾取的物品数量。
  * `status_message` (`string`): 拾取结果摘要日志。

## 使用示例

### 示例 1：默认贝塞尔拟真拾取暗金与暗紫装备

```json
{
    "tag": "GameLootPicker",
    "filter_colors": "Gold,Purple",
    "max_loot_count": 5,
    "pickup_mode": "BezierClick"
}
```

### 示例 2：KMBox 硬件免驱直通高频全拾取

```json
{
    "tag": "GameLootPicker",
    "filter_colors": "Red,Purple,Gold,Pink",
    "max_loot_count": 10,
    "pickup_mode": "KMBoxClick"
}
```
