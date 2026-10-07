# 系统架构说明

## 1. 概述

GTS 产线控制系统是一个基于 **.NET 8.0 WinForms** 的多设备并行控制与监控平台，采用 **MVP 架构 + 依赖注入**，通过分层设计实现 UI、业务逻辑、硬件驱动的完全解耦。

**主要能力**：

- 运动控制（固高 GTS 系列控制卡）
- 多协议通信（Modbus / OPC UA / MQTT / Siemens S7 / 三菱 MC / 串口）
- 工作流编排（JSON 命令序列）
- 机器视觉触发（Modbus 对接 HalconVisionServer）
- MES 上报（REST + SOAP 双协议）
- 用户权限审计、报警管理、黑匣子日志
- **冷热数据归档**（历史数据自动迁移）
- **IO 强制模拟**（现场调试无需硬件）
- **热加载差异报告**（配置变更可视化）

## 2. 分层架构

系统按职责分为 **5 层**，上层依赖下层，下层不感知上层：

```mermaid
graph TD
    subgraph UI["UI 层（WinForms）"]
        F1["Form1 主界面"]
        OE["OverviewControl 产线总览"]
        WE["WorkflowExecutionControl 生产执行"]
        CC["CommunicationControl OPC UA"]
        MC["MqttControl MQTT"]
        DT["DebugToolboxForm 调试工具箱"]
        SC["SystemConfigForm 系统配置中心"]
    end

    subgraph PRESENTER["Presenter 层（MVP）"]
        GP["GtsPresenter"]
        MP["MqttPresenter"]
    end

    subgraph SERVICE["Service / Model 层"]
        DM["DeviceManager 多设备调度"]
        WF["WorkflowEngine 工作流引擎"]
        SM["DeviceStateMachine 状态机"]
        GM["GtsModel 运动控制"]
        PL["PlcManager PLC 驱动"]
        SR["SerialPortManager 串口驱动"]
        MES["MesReportService MES 上报"]
        AM["AlarmManager 报警管理"]
        AU["AuthenticationService 认证授权"]
        DA["DatabaseArchiveService 冷热归档"]
        LG["AppLogger 异步日志"]
        CB["CyclicMonitorBuffer 黑匣子"]
    end

    subgraph DATA["数据层"]
        EF["EfDataRepository"]
        DB["GtsDbContext EF Core"]
        SD["SqlDialect 跨库方言"]
    end

    subgraph INFRA["基础设施"]
        GT["gts.dll 固高 SDK"]
        NM["NModbus"]
        UAS["OPC UA SDK"]
        MT["MQTTnet"]
        S7["S7NetPlus"]
        HSL["HslCommunication"]
        SP["System.IO.Ports"]
    end

    F1 --> GP
    OE --> DM
    WE --> GP
    CC --> GP
    MC --> MP
    DT --> DM
    SC --> DM

    GP --> DM
    GP --> AM
    GP --> AU
    MP --> MC

    DM --> WF
    DM --> SM
    DM --> GM
    DM --> PL
    DM --> SR
    DM --> MES
    DM --> CB

    AM --> EF
    AU --> EF
    DA --> EF
    EF --> DB
    MES --> DB
    DB --> SD

    GM --> GT
    PL --> S7
    PL --> HSL
    SR --> SP
    MES --> MT
    MC --> UAS
    MC --> MT

    LG -.-> UI
    LG -.-> PRESENTER
    LG -.-> SERVICE
```

### 2.1 依赖注入（v1.1.0 新增）

系统采用 `Microsoft.Extensions.DependencyInjection` 统一装配 30+ 服务：

```csharp
services.AddSingleton<ILogger, AppLoggerWrapper>();
services.AddSingleton<IDbConnectionFactory, DbConnectionFactory>();
services.AddSingleton<IUserRepository, EfDataRepository>();
services.AddSingleton<IAlarmManager, AlarmManager>();
services.AddSingleton<DatabaseArchiveService>();    // 冷热归档
services.AddSingleton<PlcManager>();                 // 多 PLC 管理
services.AddSingleton<MesReportService>();           // MES 上报
services.AddSingleton<DeviceManager>();              // 设备调度
services.AddTransient<Form1>();                       // 主窗体
```

**优势**：

- 生命周期统一管理（Singleton / Transient）
- 单元测试友好（可注入 Mock）
- 依赖关系显式化

## 3. 模块职责

| 模块 | 位置 | 职责 |
|------|------|------|
| `GtsPresenter` | `Presenters/` | MVP 核心调度，桥接 UI 与 Service |
| `DeviceManager` | `Core/` | 多设备并行调度、工作流循环、MES 触发 |
| `WorkflowEngine` | `Core/` | 加载工作流、组装命令链、执行、收集结果 |
| `DeviceStateMachine` | `Core/` | 6 态状态机，合法状态转换校验 |
| `GtsModel` | `Core/` | 固高 GTS SDK 封装，支持模拟/真实切换 |
| `Watchdog` | `Core/` | 通信健康监控看门狗 |
| `AppLogger` | `Core/` | 基于 Channel 的异步日志系统 |
| `CyclicMonitorBuffer` | `Core/` | 30000 条循环内存缓冲区（黑匣子） |
| `ModbusClient` | `Modbus/` | Modbus TCP/RTU 客户端 |
| `OpcUaClient` | `Services/OpcUa/` | OPC UA 客户端（连接/读写/订阅） |
| `MqttService` | `Services/` | MQTT 客户端 |
| `PlcManager` | `Services/Plc/` | 多 PLC 管理 + 西门子 S7 + 三菱 MC |
| `SerialPortManager` | `Services/Serial/` | 多串口管理 + 4 种帧格式解析 |
| `MesReportService` | `Services/Mes/` | MES 双协议上报 + 异步队列 + 离线缓存 |
| `MesHealthMonitor` | `Services/Mes/` | MES 端点健康监控 |
| `DatabaseArchiveService` | `Services/Data/` | 冷热数据归档（主表 → History 表） |
| `EfDataRepository` | `Data/` | EF Core 多数据库仓储 |
| `DbContextFactory` | `Data/` | 数据库工厂，支持 SQLite/SqlServer/MySQL |
| `ServiceCollectionExtensions` | 根目录 | DI 装配中心 |

## 4. 关键设计模式

### 4.1 MVP（Model-View-Presenter）

```mermaid
sequenceDiagram
    autonumber
    participant User as "用户"
    participant View as "Form1（View）"
    participant Presenter as "GtsPresenter"
    participant Service as "DeviceManager"

    User->>View: 点击"启动设备"
    View->>Presenter: StartSelectedClicked 事件
    Presenter->>Presenter: CheckPermission() 权限校验
    Presenter->>Service: StartDevice(deviceId)
    Service-->>Presenter: 返回 true / false
    Presenter->>View: ShowMessage("启动成功")
    Presenter->>View: UpdateDeviceList()
    View-->>User: 界面刷新
```

**优点**：

- View 层只负责 UI，不含业务逻辑
- Presenter 可以独立测试
- 更换 UI 框架（WinForms → WPF）不需要改动 Presenter

### 4.2 命令模式（Command Pattern）

工作流中的每个步骤是一个 `IMotionCommand` 实现：

```mermaid
classDiagram
    class IMotionCommand {
        <<interface>>
        +string Name
        +bool IsCompleted
        +bool IsFaulted
        +Execute(ct)
        +Stop()
    }

    class MotionCommandBase {
        <<abstract>>
        #GtsModel _model
        +Execute(ct)
        #ExecuteCore(ct)*
    }

    class HomeCommand
    class MoveAbsCommand
    class DelayCommand
    class WaitIOCommand
    class TriggerVisionCommand
    class WriteSignalCommand
    class WaitSignalCommand
    class SequenceCommand

    IMotionCommand <|.. MotionCommandBase
    MotionCommandBase <|-- HomeCommand
    MotionCommandBase <|-- MoveAbsCommand
    MotionCommandBase <|-- DelayCommand
    MotionCommandBase <|-- WaitIOCommand
    MotionCommandBase <|-- TriggerVisionCommand
    MotionCommandBase <|-- WriteSignalCommand
    MotionCommandBase <|-- WaitSignalCommand
    IMotionCommand <|.. SequenceCommand
    SequenceCommand o-- IMotionCommand
```

### 4.3 工厂模式（Factory Pattern）

`CommandFactory.Create()` 根据 `CommandConfig.Type` 动态创建命令对象：

```mermaid
graph LR
    JSON["Workflow JSON"] --> CF["CommandFactory.Create()"]
    CF -->|"Type=Home"| C1["HomeCommand"]
    CF -->|"Type=MoveAbs"| C2["MoveAbsCommand"]
    CF -->|"Type=Delay"| C3["DelayCommand"]
    CF -->|"Type=WaitIO"| C4["WaitIOCommand"]
    CF -->|"Type=TriggerVision"| C5["TriggerVisionCommand"]
    CF -->|"Type=WriteSignal"| C6["WriteSignalCommand"]
    CF -->|"Type=WaitSignal"| C7["WaitSignalCommand"]
```

### 4.4 策略模式（Strategy Pattern）

```mermaid
graph TD
    IPC["IPlcClient 接口"] --> S7["SiemensS7Client"]
    IPC --> MC["MitsubishiPlcClient"]
    IPC --> SIM["SimulatedPlcClient"]

    ISF["ISerialFrameParser 接口"] --> FL["FixedLengthParser"]
    ISF --> LF["LengthFieldParser"]
    ISF --> DL["DelimiterParser"]

    IDR["IDataRepository 接口"] --> EF["EfDataRepository"]
    IDR --> SQ["SqliteRepository"]
```

### 4.5 状态机（State Machine）

设备采用 **6 态状态机** 管理，由 `DeviceStateMachine` 严格约束转换：

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : 启动设备
    Idle --> Disconnected : Modbus 断开

    Running --> Idle : 停止
    Running --> Paused : 故障
    Running --> Error : 异常
    Running --> EmergencyStop : 急停
    Running --> Disconnected : Modbus 断开

    Paused --> Running : 恢复
    Paused --> Idle : 停止
    Paused --> Error : 严重故障

    Error --> Idle : 复位
    Error --> Paused : 重试

    EmergencyStop --> Idle : 急停复位
    EmergencyStop --> Disconnected : 断开

    Disconnected --> Idle : 重连成功
    Disconnected --> Error : 重连失败
```

### 4.6 归档模式（v1.1.0 新增）

```mermaid
flowchart LR
    A["DatabaseArchiveService.Start()"] --> B["每天凌晨 2 点执行"]
    B --> C["扫描 ProductionRecords"]
    C --> D{"Timestamp < 3个月前?"}
    D -->|是| E["INSERT INTO ProductionRecords_History"]
    D -->|否| F["跳过"]
    E --> G["DELETE FROM ProductionRecords"]
    G --> H["记录日志：迁移了 N 条"]
    F --> H
```

## 5. 线程模型

| 线程 | 职责 | 生命周期 |
|------|------|----------|
| **UI 线程** | 界面渲染、用户交互 | 程序全程 |
| **设备循环线程** | 每台设备独立 `Task.Run` 执行工作流 | `StartDevice` → `StopDevice` |
| **看门狗线程** | 每设备独立，检查通信健康 | 工作流运行期间 |
| **GrabLoop 线程** | 相机采集循环 | 相机连接期间 |
| **日志写线程** | Channel 消费 + 文件写入 | `Initialize` → `Shutdown` |
| **MES 消费线程** | Channel 消费 + 上报 | `MesReportService` 生命周期 |
| **MES 重传线程** | 定期重传待上报数据 | `MesReportService` 生命周期 |
| **MES 健康监控线程** | 每 10 秒探测 MES 端点 | `MesHealthMonitor` 生命周期 |
| **串口读取线程** | 事件 + 20ms 轮询双通道 | `SerialPortDriver.Open()` 期间 |
| **PLC 自动重连线程** | 连接失败时定时重试 | 各 PLC 客户端生命周期 |
| **归档定时线程**（v1.1.0 新增） | 每天凌晨扫描并归档旧数据 | `DatabaseArchiveService` 生命周期 |

## 6. 配置驱动

```mermaid
graph LR
    AJ["appsettings.json 数据库+日志"] --> DF["DbContextFactory"]
    AJ --> LC["LoggingConfig"]
    MC["mes_config.json MES 配置"] --> MRS["MesReportService"]
    DJ["devices.json 设备列表"] --> DM["DeviceManager"]
    WF["Workflows/*.json 工作流"] --> DM

    DF -.热加载.-> DF
    LC -.热加载.-> LC
    MRS -.热加载.-> MRS
    DM -.热加载.-> DM
```

**热加载按钮**（系统工具页）：一键重载所有配置，无需重启程序。

**v1.1.0 新增差异报告**：`devices.json` 热加载前自动 diff 对比，展示新增/移除/修改/未变设备清单，用户确认后再应用。

## 7. 数据流

### 7.1 工作流执行流程

```mermaid
sequenceDiagram
    autonumber
    participant User as "用户"
    participant GP as "GtsPresenter"
    participant DM as "DeviceManager"
    participant WF as "WorkflowEngine"
    participant Cmd as "IMotionCommand"
    participant MES as "MesReportService"

    User->>GP: 点击"执行工作流"
    GP->>GP: CheckPermission()
    GP->>DM: StopDevice（若运行）
    GP->>DM: SetDeviceWorkflow(name)
    GP->>DM: StartDevice(deviceId, workflowName)
    DM->>DM: 启动 DeviceLoopAsync

    loop 每轮工作流
        DM->>WF: 加载命令序列
        WF->>Cmd: Execute(ct)
        Cmd-->>WF: 完成 / 失败
        alt 全部成功
            DM->>DM: CurrentCount++
            DM->>MES: Enqueue(reportData)
            MES->>MES: 异步队列消费 + 上报
        else 任何失败
            DM->>DM: 状态变 Paused
            DM->>User: 弹出报警
        end
    end
```

### 7.2 MES 上报流程

```mermaid
sequenceDiagram
    autonumber
    participant DM as "DeviceManager"
    participant Q as "Channel Queue"
    participant RS as "MesReportService"
    participant API as "MES Server"
    participant DB as "MesPendingRecords"

    DM->>Q: Enqueue(data)
    RS->>Q: ReadAllAsync
    RS->>API: PostAsync（REST / SOAP）

    alt 上报成功
        API-->>RS: 200 OK
    else 上报失败
        API-->>RS: 超时 / 5xx / 4xx
        RS->>DB: SavePending(data)
        RS->>RS: 计算下次重试时间
    end

    Note over RS,DB: 每 30 秒自动重传
    RS->>DB: LoadPendingForRetry()
    RS->>API: 重传

    alt 重传成功
        RS->>DB: DeletePending
    end
```

### 7.3 归档数据流（v1.1.0 新增）

```mermaid
sequenceDiagram
    autonumber
    participant Timer as "定时器"
    participant DA as "DatabaseArchiveService"
    participant Main as "ProductionRecords 主表"
    participant Hist as "ProductionRecords_History"

    Timer->>DA: 每天凌晨 2 点触发
    DA->>Main: SELECT WHERE Timestamp < 3个月前
    Main-->>DA: 返回旧数据列表
    DA->>Hist: INSERT 旧数据
    DA->>Main: DELETE 旧数据
    DA->>DA: 记录日志：迁移了 N 条
```

## 8. 目录结构对照

| 目录 | 说明 |
|------|------|
| `Core/` | 核心基础设施（日志、看门狗、设备管理、状态机、工作流引擎） |
| `Commands/` | 工作流命令（命令模式，7 种命令） |
| `Controls/` | UI 用户控件 |
| `Data/` | EF Core 数据层（DbContext + Repository + SqlDialect） |
| `Forms/` | WinForms 窗体 |
| `Modbus/` | Modbus 通信模块 |
| `Models/` | 数据模型 |
| `Presenters/` | MVP Presenter |
| `Services/` | 业务服务（含 Alarm / Authentication / Data / Mes / Plc / Serial） |
| `Diagnostics/` | 诊断工具（报文监视器 + 诊断包） |
| `Utils/` | 工具类 |

## 9. 扩展点

| 扩展点 | 位置 | 方法 |
|--------|------|------|
| **新增工作流命令** | `Commands/` | 实现 `IMotionCommand`，在 `CommandFactory` 注册 |
| **新增 PLC 品牌** | `Services/Plc/` | 实现 `IPlcClient`，在 `PlcManager.CreateClient` 注册 |
| **新增数据库** | `Data/DbContextFactory.cs` | 在 `ConfigureOptions` 添加 `case` |
| **新增 MES 协议** | `Services/Mes/MesReportService.cs` | 添加 `PostToMesByXxxAsync` 方法 |
| **新增串口帧格式** | `Services/Serial/Frames/` | 实现 `ISerialFrameParser` |
| **新增归档策略** | `Services/Data/DatabaseArchiveService.cs` | 修改 `ArchiveLoopAsync` |
| **新增 DI 服务** | `ServiceCollectionExtensions.cs` | 添加 `services.AddSingleton<...>()` |

## 10. v1.1.0 关键改进总结

| 改进 | 影响 |
|------|------|
| **三菱 MC 协议** | 支持多品牌 PLC 混用场景 |
| **IO 强制模拟** | 现场调试无需真实硬件，工作流秒过 |
| **冷热数据归档** | 主表查询性能不再随数据量下降 |
| **热加载差异报告** | 工程师明确知道配置变更内容 |
| **DI 依赖注入** | 生命周期统一管理，测试友好 |
| **HALCON 精度优化** | 视觉测量极差 42.7 μm → 15.6 μm |
| **HALCON 内存安全** | 修复 `GenImageInterleaved` 悬空指针 + 跨线程 HObject 共享 |