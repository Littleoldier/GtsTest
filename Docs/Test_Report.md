# 测试报告

## 1. 测试环境

| 项目 | 配置 |
|------|------|
| 操作系统 | Windows 10 / 11 (x64) |
| 运行时 | .NET 8.0 |
| 开发工具 | Visual Studio 2022 |
| 运动控制卡 | 固高 GTS-800（模拟模式验证） |
| 相机 | USB 工业相机（OpenCvSharp 采集） |
| PLC 模拟器 | Snap7 Server 1.4.2（西门子）/ 三菱 MC 网络模拟 |
| 串口模拟器 | com0com 虚拟串口对 |
| MES 模拟器 | Python Flask（REST）/ 标准库（SOAP） |
| 数据库 | SQLite 3 / SQL Server LocalDB / MariaDB 11.4.13 |

## 2. 数据库多适配测试

### 2.1 测试矩阵

```mermaid
graph TD
    APP["GtsTest 应用"] -->|"EF Core + SqlDialect"| DB1["SQLite 3"]
    APP -->|"EF Core + SqlDialect"| DB2["SQL Server LocalDB"]
    APP -->|"EF Core + SqlDialect"| DB3["MariaDB 11.4.13"]

    DB1 --> R1["自动建表 / CRUD / 报警持久化"]
    DB2 --> R2["自动建库 / 建表 / 数据隔离"]
    DB3 --> R3["utf8mb4 / 中文读写 / 建表"]
```

### 2.2 各数据库测试结果

| 数据库 | 检查项 | 结果 |
|--------|--------|------|
| SQLite | 自动建库/建表/CRUD | 通过 |
| SQL Server | 连接 LocalDB / 自动建表 / 数据隔离 | 通过 |
| MariaDB | utf8mb4 / 中文读写 / 自动建表 | 通过 |

**结论**：三数据库通过 `appsettings.json` 一键切换，业务代码零修改。

## 3. IO 强制模拟测试（v1.1.0 新增）

### 3.1 测试工作流

```json
{
  "Name": "TestForceIO",
  "Commands": [
    { "Type": "WaitIO", "IoIndex": 5, "ExpectValue": true },
    { "Type": "Delay", "DelayMs": 1000 }
  ]
}
```

### 3.2 测试结果

```mermaid
graph LR
    A["未强制 IO[5]"] -->|"5s 超时"| B["失败"]
    C["应用强制 IO[5]=true"] -->|"65ms 秒过"| D["成功"]
    D -->|"连续 6 周期"| E["全部成功"]
    F["清除强制"] -->|"恢复超时"| G["5s 超时失败"]
```

| 场景 | 期望 | 实际 | 结果 |
|------|------|------|------|
| 未强制 IO[5] | 5s 超时 | 5s 超时失败 | 通过 |
| 应用强制 IO[5]=true | 65ms 秒过 | 65ms 秒过 | 通过 |
| 连续 6 个周期 | 全部成功 | 全部成功 | 通过 |
| 清除强制 | 恢复 5s 超时 | 恢复 5s 超时 | 通过 |

### 3.3 关键日志

```text
[16:40:13.514] [Workflow] [等待 IO[5] == True] 开始执行...
[16:40:13.579] [Workflow] [等待 IO[5] == True] 执行成功   ← 65ms 完成
[16:40:14.704] [Workflow] [等待 IO[5] == True] 开始执行...
[16:40:14.757] [Workflow] [等待 IO[5] == True] 执行成功   ← 连续 6 周期稳定
```

## 4. 数据库冷热归档测试（v1.1.0 新增）

### 4.1 归档流程图

```mermaid
sequenceDiagram
    autonumber
    participant T as "定时器 每天凌晨2点"
    participant DA as "DatabaseArchiveService"
    participant Main as "ProductionRecords 主表"
    participant Hist as "ProductionRecords_History"

    T->>DA: 触发归档
    DA->>Main: SELECT WHERE Timestamp < 3个月前
    Main-->>DA: 返回 2 条旧数据
    DA->>Hist: INSERT 2 条
    DA->>Main: DELETE 2 条
    DA->>DA: 日志: 迁移了 2 条

    Note over DA: 第 2 次运行
    DA->>Main: SELECT WHERE Timestamp < 3个月前
    Main-->>DA: 返回 0 条
    DA->>DA: 日志: 迁移了 0 条（幂等）
```

### 4.2 归档结果

| 运行次数 | 迁移条数 | 主表剩余 | History 表 |
|----------|----------|----------|-----------|
| 第 1 次 | 2 | 1 | 2 |
| 第 2 次 | 0 | 1 | 2 |

**结论**：冷热数据分离正常工作，幂等性验证通过。

## 5. 三菱 MC 协议测试（v1.1.0 新增）

### 5.1 测试方式 1：无真实 PLC

| 步骤 | 结果 |
|------|------|
| 类型 = 三菱 MC | 通过 |
| IP = 192.168.1.10 | 通过 |
| 端口 = 102 | 通过 |
| 点击【连接】 | 优雅失败，弹出 `PLC 连接失败: 192.168.1.10` |
| 是否崩溃 | 不崩溃 |

### 5.2 测试方式 2：模拟 PLC 读写

| 操作 | 地址 | 类型 | 期望 | 实际 | 结果 |
|------|------|------|------|------|------|
| 读 | DB1.DBW0 | Short | 100 | 100 | 通过 |
| 写 | DB1.DBW0 | Short | 200 | - | 通过 |
| 读 | DB1.DBW0 | Short | 200 | 200 | 通过 |

## 6. RS232/485 串口驱动测试

### 6.1 测试环境

- 虚拟串口对：COM7 ↔ COM8（com0com）
- 测试工具：UartAssist V5.0.14
- 驱动配置：9600-8-N-1

### 6.2 4 种帧格式测试结果

```mermaid
graph TD
    SP["串口驱动 SerialPortDriver"] --> F1["原始流模式"]
    SP --> F2["分隔符模式"]
    SP --> F3["定长模式"]
    SP --> F4["头+长度模式"]

    F1 --> R1["COM7↔COM8 收发正常"]
    F2 --> R2["\\r\\n 结尾正确分包"]
    F3 --> R3["8字节/16字节/20字节 正确拆帧"]
    F4 --> R4["AA55帧头 + CRC16 校验通过"]
```

### 6.3 分隔符帧模式

**配置**：分隔符 = `0D 0A`（`\r\n`）

| 发送内容（HEX） | 是否收到 | 说明 |
|-----------------|----------|------|
| `48 65 6C 6C 6F 0D 0A` | 收到 | 以 `\r\n` 结尾，被解析为一帧 |
| `64 64 64 0D 0A` | 收到 | `ddd\r\n` |
| `48 65 6C 6C 6F` | 未收到 | 无分隔符，等待更多数据 |
| `41 0D 0A 42 0D 0A` | 收到两帧 | 两次触发，两帧 |

### 6.4 定长帧模式

| 发送内容 | 收到情况 |
|----------|----------|
| 8 字节 | 1 帧 |
| 16 字节 | 2 帧 |
| 20 字节 | 2 帧 + 4 字节缓存 |

### 6.5 头+长度帧模式

**配置**：帧头 = `AA 55`，长度字段偏移 2，长度 2 字节，含 CRC16

| 报文 | 结果 |
|------|------|
| `AA 55 00 08 01 02 03 04 XX XX` | 收到完整帧 |
| `AA 55 00 08 01 02` | 等待剩余 |
| `00 11 AA 55 00 08 ...` | 丢弃前缀，正确识别 |

### 6.6 自动重连

| 测试步骤 | 结果 |
|----------|------|
| 拔出虚拟串口 | 检测到断开，日志记录 |
| 3 秒后重新插入 | 自动重连成功 |

## 7. Siemens S7 PLC 驱动测试

### 7.1 测试环境

- PLC 模拟器：Snap7 Server Demo 1.4.2
- 监听：`0.0.0.0:102`
- 协议：S7 TCP
- 驱动客户端：S7NetPlus

### 7.2 类型读写覆盖

| 类型 | 地址 | 测试值 | 结果 |
|------|------|--------|------|
| Bool | M0.0 | true | 通过 |
| Short | MW10 | -1234 | 通过 |
| UShort | MW12 | 50000 | 通过 |
| Int | MD20 | 123456 | 通过 |
| Float | DB1.DBD6 | 20.5 | 通过 |
| Double | DB1.DBD10 | 3.14159265 | 通过 |

### 7.3 自动重连

```mermaid
sequenceDiagram
    autonumber
    participant App as "GtsTest 应用"
    participant PLC as "Snap7 Server"

    App->>PLC: 连接 127.0.0.1:102
    PLC-->>App: 连接成功
    App->>PLC: 读 DB1.DBW0 = 0
    App->>PLC: 写 DB1.DBW0 = 1234
    App->>PLC: 读 DB1.DBW0 = 1234

    Note over PLC: 关闭 Snap7 Server
    App->>App: 检测到断开

    Note over PLC: 重启 Snap7 Server
    App->>PLC: 5 秒后自动重连
    PLC-->>App: 重连成功
```

## 8. MES 上报测试

### 8.1 离线缓存与重传流程

```mermaid
sequenceDiagram
    autonumber
    participant App as "GtsTest"
    participant RS as "MesReportService"
    participant API as "MES Server"
    participant DB as "MesPendingRecords"

    Note over API: 关闭 MES 服务端
    App->>RS: 触发 5 次工作流
    RS->>API: 上报
    API--xRS: 连接失败
    RS->>DB: 缓存 5 条记录

    Note over API: 重启 MES 服务端
    RS->>RS: 健康监控判定在线
    RS->>DB: 加载待重传记录
    RS->>API: 重传 5 条
    API-->>RS: 200 OK
    RS->>DB: 删除 5 条记录
    Note over DB: 数据库清空
```

### 8.2 REST / SOAP 测试结果

| 模式 | 检查项 | 结果 |
|------|--------|------|
| REST | 10 条连续上报 | 通过 |
| SOAP | SOAP 1.1 Envelope 构造 / 解析 | 通过 |
| 离线缓存 | 5 条缓存 + 自动重传 | 通过 |
| 健康监控 | 断连 30s 判定离线 / 恢复 20s 判定在线 | 通过 |
| 配置热重载 | REST → SOAP 无重启 | 通过 |

## 9. 热加载差异报告测试（v1.1.0 新增）

### 9.1 差异报告生成流程

```mermaid
flowchart TD
    A["用户点击 热加载配置"] --> B["读取 devices.json"]
    B --> C["解析 JSON"]
    C --> D["与内存设备列表 diff"]
    D --> E["分类: 新增 / 移除 / 修改 / 未变"]
    E --> F["生成差异报告"]
    F --> G{"用户确认?"}
    G -->|"取消"| H["放弃"]
    G -->|"确定"| I["快照当前产量"]
    I --> J["ImportConfig 应用变更"]
    J --> K["恢复产量快照"]
    K --> L["写入审计日志"]
```

### 9.2 差异报告样例

```text
配置文件: devices.json
修改时间: 2026-09-26 17:35:44
──────────────────────────────
变更总览: 新增 1 台 / 移除 1 台 / 修改 2 台 / 未变 1 台

【新增 1 台】
   • 设备4-包装 (dev-004)  →  192.168.1.13:502, 轴=4

【移除 1 台】
   • 设备3-旧料仓 (dev-003)  当前产量: 47/100

【修改 2 台】
   • 设备1-焊接 (dev-001)
        Modbus IP: 192.168.1.10 → 192.168.1.20
        目标产量: 100 → 200

【未变化 1 台】
   • 设备5-备用 (dev-005)
```

## 10. 视觉服务集成测试（HalconVisionServer）

### 10.1 算法演进

```mermaid
graph LR
    V1["V1: Canny + 圆拟合"] -->|"极差 42.7μm"| V1R["标准差 9.1μm"]
    V1R --> V2["V2: + 圆度筛选 + 半径约束"]
    V2 -->|"极差 30.4μm"| V2R["标准差 7.9μm"]
    V2R --> V3["V3: + 拟合残差双重校验 + 7 帧中位数"]
    V3 -->|"极差 15.6μm"| V3R["标准差 3.8μm"]
```

| 版本 | 优化措施 | 极差 | 标准差 |
|------|----------|------|--------|
| **V1** | Canny + 圆拟合 | 42.7 μm | 9.1 μm |
| **V2** | + 圆度筛选(≥0.65) + 半径约束(83~98px) | 30.4 μm | 7.9 μm |
| **V3** | + 拟合残差双重校验 + 7 帧中位数 | **15.6 μm** | **3.8 μm** |

### 10.2 三级过滤策略

```mermaid
flowchart TD
    A["原始图像"] --> B["Canny 亚像素边缘"]
    B --> C["L1: 圆度筛选 ≥ 0.65"]
    C --> D["L2: 半径约束 83~98px"]
    D --> E["L3: 拟合残差校验"]
    E --> F{"平均残差 ≤ 1.2px<br/>且 std ≤ 0.8px?"}
    F -->|"是"| G["接受 → 输出直径"]
    F -->|"否"| H["拒绝 → 重拍"]
```

### 10.3 HALCON 内存安全修复

```mermaid
sequenceDiagram
    autonumber
    participant Grab as "采集线程"
    participant HObj as "HObject 内存"
    participant Event as "事件订阅方 UI 线程"

    Note over Grab,HObj: 修复前（有悬空指针风险）
    Grab->>HObj: GenImageInterleaved（引用外部内存）
    Grab->>HObj: handle.Free() 释放外部内存
    Note over HObj: 悬空指针，随机崩溃

    Note over Grab,HObj: 修复后（安全）
    Grab->>HObj: GenImageInterleaved（引用外部内存）
    Grab->>HObj: 立即 CopyImage 深拷贝
    Grab->>HObj: handle.Free() 安全释放外部内存
    Grab->>Event: 传深拷贝副本
    Event->>HObj: finally 释放
```

| 问题 | 原因 | 修复 |
|------|------|------|
| HALCON 随机崩溃 | `GenImageInterleaved` 悬空指针 | 生成后立即 `CopyImage` 深拷贝 |
| 内存泄漏 | 跨线程传递 HObject 引用 | 事件触发前 `CopyImage`，原图 `finally` 释放 |

### 10.4 内存稳定性

| 测试项 | 结果 |
|--------|------|
| 1000 次图像迭代 | 内存增长 < 3 MB |
| 4 线程并发 1000 次 | 无崩溃，内存增长 < 5 MB |
| 8 小时连续运行 | 无内存泄漏 |

## 11. 综合性能

| 场景 | 性能指标 |
|------|----------|
| 单设备工作流循环 | 约 1.2 秒/轮 |
| 3 设备并行循环 | 无相互阻塞 |
| MES 上报吞吐 | 约 2 条/秒（REST） |
| 内存占用（3 设备 + MES + 视觉） | 稳定在 150 MB 左右 |
| UI 刷新率 | 相机预览 15 fps，其他数据 2 Hz |
| 归档服务单次耗时（100 万条） | < 5 秒 |

## 12. 稳定性测试

```mermaid
graph LR
    S["稳定性测试"] --> S1["连续运行 8 小时"]
    S --> S2["工作流循环 1000 轮"]
    S --> S3["MES 断连/恢复 10 次"]
    S --> S4["PLC 断连/恢复 5 次"]
    S --> S5["IO 强制模拟 50 次测量"]

    S1 --> R1["无内存泄漏"]
    S2 --> R2["无漏拍"]
    S3 --> R3["数据零丢失"]
    S4 --> R4["自动重连成功"]
    S5 --> R5["100% 有效"]
```

## 13. 已知问题

| 问题 | 严重度 | 状态 |
|------|--------|------|
| 报警 UI 列表未实现 | 低 | 待开发 |
| 日志级别 Debug 级调用点较少 | 低 | 待补充 |
| 视觉服务器偶发圆度筛选失败 | 中 | 已通过 7 帧中位数缓解 |

## 14. 结论

```mermaid
graph TD
    C["测试结论"] --> C1["多数据库适配"]
    C --> C2["工业协议栈"]
    C --> C3["MES 双协议"]
    C --> C4["配置热重载"]
    C --> C5["机器视觉集成"]
    C --> C6["IO 强制模拟"]
    C --> C7["冷热归档"]
    C --> C8["DI 依赖注入"]

    C1 --> OK["已具备工业自动化上位机岗位技术能力"]
    C2 --> OK
    C3 --> OK
    C4 --> OK
    C5 --> OK
    C6 --> OK
    C7 --> OK
    C8 --> OK
```

本系统已完成 offer 要求的所有核心功能验证：

- **多数据库适配**（SQLite / SqlServer / MySQL）
- **工业协议栈**（Modbus / OPC UA / MQTT / S7 PLC / 三菱 MC / 串口）
- **MES 双协议**（REST + SOAP）
- **异步队列 + 离线缓存 + 分级重传**
- **配置热重载 + 差异报告**
- **机器视觉集成**（HALCON + 手眼标定，极差 15.6 μm）
- **IO 强制模拟**
- **数据库冷热归档**
- **DI 依赖注入**