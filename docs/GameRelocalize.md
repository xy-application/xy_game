# 空间指纹全局重定位 (GameRelocalize)

`GameRelocalize` 是整个空间记忆导航系统的“迷茫期破局与全局自对准中枢”。当角色因为传送、死亡复活、过场CG切换或游戏断线重连导致丢失当前地图与绝对坐标时，通过本动作对小地图视口进行无缝抓取与旋转不变性指纹提取，在内置 DuckDB 空间记忆网络中执行高速并行搜索匹配，瞬时解算出玩家所在的绝对地图 ID、最近拓扑节点与物理世界坐标。

## 核心机制与算法原理

1. **玩家自消解掩模 (Self-Masking)**：自动在抓取的小地图视口中心施加圆形遮罩 (`self_mask_radius`)，消除玩家自身箭头、光圈或指针带来的动态特征干扰。
2. **旋转不变性空间指纹 (`FingerprintExtractor`)**：将视口转换为极坐标环形统计直方图与多尺度边缘轮廓特征，具备极强的视角旋转不敏感性（即使游戏小地图跟随角色旋转亦可精准匹配）。
3. **DuckDB 空间记忆库并行比对 (`FastRelocalizer`)**：利用 `duckdb` 高性能嵌入式数据库中的 `spatial_fingerprints` 索引表，快速比对输入指纹与全库历史节点的欧氏距离与余弦相似度。
4. **别名映射与自动变量注入**：基于 `map_name_mapping` 将数据库原始映射 ID（如 `map_sub_01`）转化为友好名称（如 `地下迷宫一层`），并将解算结果全量注入当前执行上下文 `ExecutionContext`，供 downstream 动作（如 `GameNavigateTo` 或 `GamePatrolLoop`）直接继承使用。

## 运行参数

* **目标游戏窗口标题 (`window_title`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 目标游戏窗口标题。留空时自动读取全局上下文中的 `game_window_title`。
* **小地图区域 ROI (`minimap_roi`)**
  * 类型: `string`
  * 默认值: `"[0, 0, 200, 200]"`
  * 描述: 小地图在游戏窗口内的绝对像素区域矩形 `[x, y, w, h]`。留空或采用默认值时自动继承上下文 `game_minimap_roi`。预设推荐值：`"[0, 0, 200, 200]"`, `"[1680, 20, 220, 220]"`.
* **自身消除半径 (`self_mask_radius`)**
  * 类型: `real`
  * 默认值: `15.0`
  * 描述: 小地图中心掩模擦除像素半径 (px)，消除角色指针图标影响。常用预设：`12.0`, `15.0`, `20.0`。
* **重定位置信度阈值 (`confidence_threshold`)**
  * 类型: `real`
  * 默认值: `0.75`
  * 描述: 判定为匹配成功的最低指纹相似度阈值（0.0 至 1.0）。低于此阈值将返回匹配失败。常用预设：`0.70`, `0.75`, `0.85`。
* **指定地图范围过滤 (`map_id_filter`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 可选的地图 ID 缩小搜索空间（例如只在 `dungeon_chapter_1` 内搜索），加速匹配效率。
* **地图别名映射 (`map_name_mapping`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 地图 ID 到友好显示名称的映射规则（支持 JSON 或 `key = value` 换行字符串，例如 `map_1 = 主城\nmap_2 = 地下城`）。
* **输出变量名 (`output_var`)**
  * 类型: `string`
  * 默认值: `"current_map"`
  * 描述: 将识别到的友好地图名称写入上下文的目标变量键名。常用预设：`"current_map"`, `"map_name"`。

## 输出与上下文变量

* **返回值类型**: `string`
* **返回值描述**: 重定位成功后识别出的友好地图名称（例如 `"地下城一层"`）。若匹配失败则抛出错误中断流转。
* **自动注入的全局上下文变量 (ExecutionContext Variables)**:
  * `${<output_var>}` (例如 `${current_map}`): 识别出的友好地图名称。
  * `${current_map_name}`: 识别出的友好地图名称。
  * `${current_map_id}`: 数据库原始地图识别 ID。
  * `${reloc_node_id}`: 匹配到的最近空间拓扑节点 ID。
  * `${reloc_x}`: 解算出的物理世界 X 坐标 (Real)。
  * `${reloc_y}`: 解算出的物理世界 Y 坐标 (Real)。
  * `${reloc_confidence}`: 重定位置信度得分 (Real, 0.0~1.0)。
  * `${game_current_pos}`: 格式化坐标字符串（例如 `"[125.0, 80.5]"`）。

## 使用示例

### 示例 1：默认全局盲找重定位

```json
{
    "tag": "GameRelocalize",
    "confidence_threshold": 0.75,
    "output_var": "current_map"
}
```

### 示例 2：带别名映射与地图范围过滤的精确重定位

```json
{
    "tag": "GameRelocalize",
    "self_mask_radius": 18.0,
    "confidence_threshold": 0.80,
    "map_id_filter": "chapter_2",
    "map_name_mapping": "map_201 = 暗黑地牢A\nmap_202 = 暗黑地牢B",
    "output_var": "dungeon_name"
}
```
