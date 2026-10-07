# Modbus 通信协议说明

## 1. 概述

本系统使用 Modbus 协议对接两类设备：

| 场景 | 角色 | 协议 | 用途 |
|------|------|------|------|
| **产线设备**（PLC / 传感器 / 执行器） | **客户端**（Master） | Modbus TCP / RTU | 读写线圈、寄存器 |
| **视觉服务器**（HalconVisionServer） | **客户端**（Master） | Modbus TCP | 触发拍照 + 读取测量结果 |

> 视觉服务器的 Modbus **从站**运行在 HalconVisionServer 中，监听 `503` 端口（可配置）。

## 2. 视觉服务器寄存器映射

### 2.1 线圈（Coils）

| 地址 | 名称 | 读/写 | 说明 |
|------|------|-------|------|
| **100** | 触发线圈 | W | 客户端写 `1` 触发拍照；服务端处理完自动清 `0` |
| **101** | 忙状态 | R | `1` = 正在处理；`0` = 空闲 |
| **102** | 整体结果 | R | `1` = OK；`0` = NG |

### 2.2 单目标保持寄存器（Holding Registers）

| 地址 | 名称 | 类型 | 说明 |
|------|------|------|------|
| **1000** | 结果码 | UInt16 | `0`=OK, `3`=NG, `1`=故障, `2`=相机未连接, `99`=系统错误 |
| **1001** | 文件名首字节 | UInt16 | ASCII 字符 |
| **1002** | 文件名第二字节 | UInt16 | ASCII 字符 |
| **1003** | 直径 × 100 | UInt16 | 例如 `2015` = `20.15 mm` |
| **1004** | 缺陷数 | UInt16 | 缺陷计数 |
| **1005** | X 坐标 × 100 | Int16 (有符号) | 例如 `-2734` = `-27.34 mm` |
| **1006** | Y 坐标 × 100 | Int16 (有符号) | 例如 `-1576` = `-15.76 mm` |
| **1007** | 目标数量 | UInt16 | 检测到的目标个数 |

### 2.3 多目标保持寄存器

| 地址 | 名称 | 说明 |
|------|------|------|
| **1010** + i×4 | 第 i 个目标的直径 × 100 | i 从 0 开始 |
| **1011** + i×4 | 第 i 个目标的 X 坐标 × 100 | 有符号 |
| **1012** + i×4 | 第 i 个目标的 Y 坐标 × 100 | 有符号 |
| **1013** + i×4 | 第 i 个目标的 OK 标志 | 1=OK, 0=NG |

## 3. 有符号数处理

Modbus 寄存器本身是**无符号 16 位**（0 ~ 65535），但坐标可能是负数。

```mermaid
graph LR
    A["浮点值 -27.34"] --> B["× 100 = -2734"]
    B --> C["(short) 强转 = -2734"]
    C --> D["(ushort) 存储 = 62802 = 0xF552"]
    D --> E["写入寄存器 1005"]
    E --> F["读取寄存器 1005 = 62802"]
    F --> G["(short) 强转 = -2734"]
    G --> H["÷ 100 = -27.34"]
```

**写入（服务端 → 寄存器）**：

```csharp
double value = -27.34;
ushort raw = (ushort)(short)Math.Round(value * 100, MidpointRounding.AwayFromZero);
_registers.WritePoints(1005, new ushort[] { raw });
```

**读取（寄存器 → 客户端）**：

```csharp
ushort raw = master.ReadHoldingRegisters(slave, 1005, 1)[0];
short signed = (short)raw;
double value = signed / 100.0;
```

**注意**：`NModbus` 返回的 `ushort[]` **已经是寄存器内的原始值**，不要再做字节交换。

## 4. 通信时序

### 4.1 触发拍照完整流程

```mermaid
sequenceDiagram
    autonumber
    participant Client as "GTS 客户端"
    participant Vision as "HalconVisionServer"
    participant Camera as "相机"

    Note over Client,Vision: 步骤 1：连接
    Client->>Vision: TCP Connect (503)
    Vision-->>Client: 连接建立

    Note over Client,Vision: 步骤 2：检查忙状态
    Client->>Vision: 读线圈 101
    Vision-->>Client: 0 (空闲)

    Note over Client,Vision: 步骤 3：写触发信号
    Client->>Vision: 写线圈 100 = 1
    Vision->>Vision: 50ms 内检测到触发
    Vision->>Vision: 清线圈 100 = 0
    Vision->>Vision: 置忙线圈 101 = 1

    Note over Vision,Camera: 步骤 4：拍照与处理
    Vision->>Camera: 触发拍照
    Camera-->>Vision: 图像帧
    Vision->>Vision: HALCON 图像处理
    Vision->>Vision: 写入寄存器 1003~1013
    Vision->>Vision: 清忙线圈 101 = 0

    Note over Client,Vision: 步骤 5：轮询等待结果
    loop 每 50ms
        Client->>Vision: 读线圈 101
        Vision-->>Client: 1 (忙)
    end
    Client->>Vision: 读线圈 101
    Vision-->>Client: 0 (空闲)

    Note over Client,Vision: 步骤 6：读取结果
    Client->>Vision: 读保持寄存器 1000~1007
    Vision-->>Client: [0, 0, 0, 2015, 0, 62802, 63924, 1]
    Client->>Client: 解析: OK, 直径=20.15mm, X=-27.34, Y=-15.76

    Client->>Vision: TCP Disconnect
```

### 4.2 超时与重试策略

| 阶段 | 超时 | 重试 |
|------|------|------|
| TCP 连接 | 3000 ms | 3 次 |
| 读忙状态 | 3000 ms | 3 次（每次间隔 500ms） |
| 等待处理完成 | 10000 ms | 轮询间隔 50ms |
| 读结果寄存器 | 3000 ms | 1 次 |

## 5. 代码示例

### 5.1 使用 ModbusClient 触发视觉

```csharp
var config = new ModbusConfig
{
    Protocol = ModbusProtocol.Tcp,
    IpAddress = "127.0.0.1",
    Port = 503,
    SlaveAddress = 1,
    TimeoutMs = 3000
};

using var client = new ModbusClient(config);
if (!client.Connect()) return;

client.WriteSingleCoil(100, true);

var sw = Stopwatch.StartNew();
bool isBusy = true;
while (isBusy && sw.ElapsedMilliseconds < 10000)
{
    var status = client.ReadDataByType(101, 1);
    isBusy = status.RawRegisters[0] == 1;
    Thread.Sleep(50);
}

var resultCode = client.ReadHoldingRegisters(1000, 1);
var diameter   = client.ReadHoldingRegisters(1003, 1);
var xRaw       = client.ReadHoldingRegisters(1005, 1);
short xSigned  = (short)((ushort[])xRaw)[0];
double x       = xSigned / 100.0;

client.Disconnect();
```

### 5.2 TriggerVisionCommand 工作流命令

```json
{
  "Type": "TriggerVision",
  "VisionServerIp": "127.0.0.1",
  "VisionServerPort": 503,
  "TriggerCoilAddress": 100,
  "BusyCoilAddress": 101,
  "ResultCoilAddress": 102,
  "ResultCodeRegister": 1000,
  "FileNameRegisterStart": 1001,
  "VisionTimeoutMs": 10000
}
```

## 6. 客户端配置（产线设备）

### 6.1 Modbus TCP

```json
{
  "Protocol": "Tcp",
  "IpAddress": "192.168.1.10",
  "Port": 502,
  "SlaveAddress": 1,
  "TimeoutMs": 3000,
  "AddressType": "HoldingRegister",
  "DataType": "Int16",
  "ByteOrder": "BigEndian",
  "StartAddress": 0,
  "RegisterCount": 10
}
```

### 6.2 Modbus RTU

```json
{
  "Protocol": "Rtu",
  "PortName": "COM3",
  "BaudRate": 9600,
  "DataBits": 8,
  "StopBits": "One",
  "Parity": "None",
  "SlaveAddress": 1,
  "TimeoutMs": 3000
}
```

## 7. 字节序（ByteOrder）说明

**仅对多寄存器类型（Int32 / Float / Double）有效**：

```mermaid
graph LR
    A["值 = 0x12345678"] --> B["BigEndian 大端"]
    A --> C["LittleEndian 小端"]
    B --> D["寄存器 1: 0x1234<br/>寄存器 2: 0x5678"]
    C --> E["寄存器 1: 0x5678<br/>寄存器 2: 0x1234"]
```

**注意**：Int16 / UInt16 是单寄存器类型，字节序无影响。

## 8. 常见错误排查

| 现象 | 原因 | 解决方案 |
|------|------|----------|
| 连不上 503 端口 | 端口被占用 | 关闭 Modbus Slave |
| 读到全 0 | 未触发拍照 | 先写线圈 100 = 1 触发一次 |
| 读到 540.23 而非 20.03 | 客户端做了多余字节交换 | 去掉字节交换 |
| 坐标显示 62802 而非 -27.34 | 未做有符号转换 | 读取后 `(short)raw` |
| 值误差 0.01mm | 服务端用截断而非四舍五入 | 服务端改 `Math.Round` |

## 9. 与 GTS 客户端的对接约定

| 项目 | 值 |
|------|------|
| **协议** | Modbus TCP |
| **端口** | 503（可在 `vision_config.json` 中改） |
| **从站 ID** | 1 |
| **触发方式** | 写线圈 100 = 1 |
| **数据格式** | 直径/坐标 × 100 存储，坐标有符号 |
| **字节序** | 大端（Modbus 标准） |
| **超时** | 10 秒（可配置） |

## 10. IO 强制模拟（v1.1.0 新增）

调试时可以通过 UI 强制 DI 值，绕过真实硬件读取。

```mermaid
flowchart TD
    A["工作流执行 WaitIOCommand"] --> B["调用 GtsModel.ReadDIWithForce(ioIndex, runtime)"]
    B --> C{"runtime.ForcedIOs 有强制值?"}
    C -->|"是"| D["返回强制值"]
    C -->|"否"| E["调用真实硬件 ReadDI(ioIndex)"]
    D --> F["WaitIO 立即通过"]
    E --> F
```

**使用方式**：

1. 打开【系统管理】→【调试工具】→【设备控制】
2. 选择设备
3. 在【IO 强制模拟】区域填写 IO 索引 + 期望值
4. 点击【应用强制】

**注意**：强制值仅影响应用层读取，不改变真实硬件状态。