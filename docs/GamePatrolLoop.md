# 固定拓扑巡航 (GamePatrolLoop)

`GamePatrolLoop` 是无人值守挂机与固定路线挂机巡逻的“拓扑图记忆巡航中枢”。通过与 DuckDB 空间记忆网络 (`SpatialMemoryDb`) 深度整合，自动载入指定地图的拓扑节点图 (`SpatialGraph`)，并沿预设航点链条执行无死角的死循环或乒乓双向巡航，结合全局重定位机制实现长耗时运行下的零漂移防卡死巡航。

## 核心机制与算法原理

1. **DuckDB 拓扑空间图解析 (`SpatialGraph`)**：自动从共享 DuckDB 数据库连接中查询 `spatial_nodes` 与 `spatial_edges` 表，提取出已建图地图的有序拓扑航点链。
2. **多模式循环控制 (`patrol_mode`)**：
   * `LoopCycle`: 顺序单向无限死循环巡逻。
   * `Once`: 沿拓扑链遍历一遍后优雅退出。
   * `PingPong`: 往复双向巡逻（从起点巡航至终点后原路反向返回）。
3. **闭环位移驱动与自愈校准 (`MovementExecutor`)**：结合 `arrival_radius` 判断到达，并在航点推进过程中实时检测纠偏。开启 `auto_relocalize` 时，自动在巡航节点触发指纹姿态校准，杜绝累积位移误差。

## 运行参数

* **DuckDB 空间地图 ID (`map_id`)**
  * 类型: `string`
  * 默认值: `"map_1"`
  * 描述: 预先保存在 DuckDB 空间记忆库中的地图唯一标识。常用预设：`"map_1"`, `"dungeon_level_2"`。
* **巡逻循环模式 (`patrol_mode`)**
  * 类型: `enum`
  * 默认值: `"LoopCycle"`
  * 描述: 巡航路径循环策略。可选值：
    * `LoopCycle`: 顺序单向循环巡逻。
    * `Once`: 单次单向遍历后退出。
    * `PingPong`: 往复双向折返巡逻。
* **航点抵达半径 (`arrival_radius`)**
  * 类型: `number` (Integer)
  * 默认值: `6`
  * 描述: 当前位置与目标拓扑航点之间判定为成功抵达的像素距离半径 (px)。常用预设：`4`, `6`, `10`。
* **启用指纹重定位校准 (`auto_relocalize`)**
  * 类型: `boolean`
  * 默认值: `true`
  * 描述: 是否在关键拓扑节点开启旋转不变性指纹重定位校准，消除漂移。常用预设：`true`, `false`。

## 输出与上下文变量

* **返回值类型**: `GamePatrolResult` (Object)
* **结构字段说明**:
  * `success` (`boolean`): 巡逻任务是否正常执行。
  * `waypoints_visited` (`integer`): 本次巡逻累计访问的拓扑航点数量。
  * `lap_count` (`integer`): 完成的巡逻圈数。
  * `status_message` (`string`): 巡航总结状态文本。

## 使用示例

### 示例 1：默认地图单向死循环挂机巡逻

```json
{
    "tag": "GamePatrolLoop",
    "map_id": "map_1",
    "patrol_mode": "LoopCycle",
    "arrival_radius": 6,
    "auto_relocalize": true
}
```

### 示例 2：地牢单次往复折返巡逻

```json
{
    "tag": "GamePatrolLoop",
    "map_id": "dungeon_main",
    "patrol_mode": "PingPong",
    "arrival_radius": 8,
    "auto_relocalize": true
}
```
