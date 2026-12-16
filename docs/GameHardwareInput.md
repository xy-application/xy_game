# KMBox 硬件外设控制 (GameHardwareInput)

`GameHardwareInput` 是反作弊对抗与免驱硬件控制的“物理直通中枢”。通过 USB 物理串口 (KMBox B+ / Makcu) 或低延迟局域网 UDP (KMBox Net) 硬件级仿真盒子，直接向目标主机注入真实的硬件免驱 USB HID 键鼠信号。彻底绕过游戏反作弊（如 ACE、Vanguard、EAC、BattlEye）在 Windows 驱动层对 `SendInput`、系统钩子及虚拟驱动的拦截与特征检测。

## 核心机制与算法原理

1. **硬件免驱 USB HID 协议仿真**：通过单片机 (STM32/ESP32) 芯片在硬件层面模拟标准 USB 鼠标与键盘设备，对操作系统及反作弊内核驱动表现为真实物理外设接入。
2. **多通信管道通道 (`device_type`)**：
   * `KmboxNetUdp`: KMBox Net 高速局域网 UDP 传输（延迟 < 1ms，支持高频键鼠并发）。
   * `KmboxBPlusSerial`: KMBox B / B+ USB 虚拟串口通信。
   * `MakcuSerial`: Makcu ESP32-S3 物理串口通信通道。
3. **指令平移与闭环按键控制 (`command`)**：解析并下发相对平移 (`move`)、物理单击 (`click`)、闭环长按 (`keydown`) 与释放 (`keyup`) 动作。

## 运行参数

* **外设通信协议 (`device_type`)**
  * 类型: `string`
  * 默认值: `"KmboxNetUdp"`
  * 描述: 硬件盒子连接与通信协议类型。常用预设：
    * `KmboxNetUdp`: KMBox Net 高速局域网 UDP 模式（延迟 < 1ms，支持高频并发）。
    * `KmboxBPlusSerial`: KMBox B / B+ USB 虚拟串口通信模式。
    * `MakcuSerial`: Makcu ESP32-S3 串口模式。
* **通信端点 (`endpoint`)**
  * 类型: `string`
  * 默认值: `"192.168.2.188:1234"`
  * 描述: 硬件通信端口或远端地址。常用预设：`"192.168.2.188:1234"` (Net 模式), `"COM3"`, `"COM4"` (串口模式)。
* **执行指令类型 (`command`)**
  * 类型: `string`
  * 默认值: `"move"`
  * 描述: 硬件执行动作。常用预设：
    * `move`: 鼠标相对偏移平滑移动。
    * `click`: 鼠标物理单击/双击。
    * `keydown`: 键盘按键物理闭合保持。
    * `keyup`: 键盘按键物理释放。
* **指令参数 (`params`)**
  * 类型: `string`
  * 默认值: `"100, 200"`
  * 描述: 动作附带参数字符串。例如鼠标移动的 `dx, dy`（如 `"100, 200"`），或按键点击的键码名称（如 `"W"`, `"Space"`）。

## 输出与上下文变量

* **返回值类型**: `string`
* **返回值描述**: 硬件外设响应状态 JSON 字符串，包含通信往返耗时 (RTT)、指令序列号与硬件确认标志。

## 使用示例

### 示例 1：KMBox Net 网络模式鼠标移动

```json
{
    "tag": "GameHardwareInput",
    "device_type": "KmboxNetUdp",
    "endpoint": "192.168.2.188:1234",
    "command": "move",
    "params": "120, -50"
}
```

### 示例 2：KMBox B+ 串口模式长按前进键

```json
{
    "tag": "GameHardwareInput",
    "device_type": "KmboxBPlusSerial",
    "endpoint": "COM3",
    "command": "keydown",
    "params": "W"
}
```
