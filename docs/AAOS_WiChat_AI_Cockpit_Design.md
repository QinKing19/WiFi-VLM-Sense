# AAOS 车载 Wi-Fi Sensing 设计文档（基于 Wi-Chat）

## 1. 文档目的
本文档基于论文思路 **Wi-Chat: Large Language Model Powered Wi-Fi Sensing**，给出在 AAOS（Android Automotive OS）AI 座舱中的工程化设计与部署方案，用于非接触检测车内乘员：
- 姿势（Posture）
- 动作（Action）
- 手势（Gesture）
- 呼吸率（Respiration Rate）
- 心率（Heart Rate）

目标是形成可量产演进的端侧实时感知系统，兼顾性能、隐私、安全和可维护性。

---

## 2. 范围与边界

### 2.1 业务范围
- 支持驾驶位、副驾、后排乘员行为识别。
- 支持实时事件输出与座舱 HMI 联动（提醒、交互、控制触发）。
- 支持本地推理优先，云端仅用于模型迭代与诊断回传（可选）。

### 2.2 非目标
- 不作为医疗级生命体征诊断设备。
- 不依赖摄像头作为主感知手段（可融合但非必须）。

---

## 3. 设计原则
1. **Wi-Chat 语义化思想落地**：将 Wi-Fi CSI 时空特征映射为结构化语义 token，由大模型进行语义推理与纠错。
2. **端侧实时性优先**：关键任务（姿势、手势、呼吸）在车端闭环，时延可控。
3. **安全冗余**：对关键决策设置置信度门限与多源一致性校验，避免误触发。
4. **隐私最小化**：默认不上传原始 CSI，不保存可还原个人隐私的长时序数据。
5. **AAOS 原生集成**：遵循 HAL -> System Service -> App 的分层结构，满足车规可运维需求。

---

## 4. 系统需求

### 4.1 功能需求
- FR-1：检测乘员在位与座位区域活动强度。
- FR-2：识别姿势（坐直、前倾、侧倾、低头、离座倾向等）。
- FR-3：识别动作（取物、转身、抬手、挥手、疲劳头部晃动等）。
- FR-4：识别手势（静态手势 + 动态手势，如滑动、点击、旋转）。
- FR-5：估计呼吸率（rpm，breaths per minute）。
- FR-6：估计心率（bpm，beats per minute）。
- FR-7：向座舱应用发布标准事件流与健康度评分。

### 4.2 性能需求（目标值）
- 姿势/动作/手势端到端时延：P95 < 180 ms。
- 呼吸率更新周期：1 s（滑动窗 8-12 s）。
- 心率更新周期：1-2 s（滑动窗 12-20 s）。
- 多乘员场景吞吐：>= 3 座位并发。
- 系统可用性：>= 99.5%。

### 4.3 精度需求（建议验收）
- 姿势分类 F1 >= 0.90。
- 动作分类 F1 >= 0.88。
- 手势分类 F1 >= 0.92。
- 呼吸率 MAE <= 1.5 rpm。
- 心率 MAE <= 5 bpm（静息/轻微动作场景）。

---

## 5. 总体架构

### 5.1 物理层
- 车内部署 2-4 个 Wi-Fi 6/6E 天线节点（AP/STA 组合，MIMO 2x2 或 4x4）。
- 频段优先 5 GHz/6 GHz（抗干扰更好），2.4 GHz 作为补充。
- 天线安装建议：仪表台中部 + 顶灯/后视镜区域 + 后排顶部（按车型裁剪）。

### 5.2 软件分层（AAOS）
1. **Kernel/Driver 层**
   - 网卡驱动导出 CSI（厂商私有接口或扩展 nl80211）。
2. **Vendor HAL 层**
   - `vendor.wifisense.hal` 负责采集、时间戳统一、基础健康监控。
3. **Native Service 层**
   - `wifisense-daemon`：预处理、切窗、缓存队列、模型调用。
4. **System Service 层（framework）**
   - `WifiSenseService`：权限控制、事件发布、配置下发、日志审计。
5. **Application 层**
   - AI 座舱应用订阅行为事件，触发 HMI 与车辆策略（例如手势控车、疲劳提醒）。

**图 5-1　AAOS 软件分层架构图**

```mermaid
graph TB
    subgraph HW["物理层 / Hardware"]
        ANT["Wi-Fi 6/6E 天线节点\n(2-4 个, MIMO 2×2/4×4)"]
    end
    subgraph KNL["Kernel / Driver 层"]
        DRV["网卡驱动\n(nl80211 / 厂商 CSI 扩展)"]
    end
    subgraph VENDOR["Vendor 分区"]
        HAL["vendor.wifisense.hal\n· CSI 采集\n· 时间戳同步\n· 硬件健康监控"]
    end
    subgraph NATIVE["Native Service 层"]
        DAEMON["wifisense-daemon\n· 预处理 & 切窗\n· 模型推理(NNAPI/ONNX)\n· 环形缓存"]
    end
    subgraph FWK["Framework / System Service 层"]
        SVC["WifiSenseService\n· 权限控制 (AIDL)\n· 事件发布\n· 看门狗"]
        CAR["CarService\n(车速/振动/挡位)"]
    end
    subgraph APP["Application 层"]
        COCKPIT["CockpitBehaviorApp\n· HMI 联动\n· 手势控车\n· 疲劳提醒"]
        OTHER["其他系统应用\n(OTA / 诊断 / 安防)"]
    end
    ANT -->|"原始 RF"| DRV
    DRV -->|"CSI frames"| HAL
    HAL -->|"Hidl/AIDL callback"| DAEMON
    CAR -->|"车况 context"| DAEMON
    DAEMON -->|"BehaviorEvent / VitalSigns\n(Binder)"| SVC
    SVC -->|"IBehaviorListener callback"| COCKPIT
    SVC -->|"IBehaviorListener callback"| OTHER
    style HW fill:#f0f4ff,stroke:#7090d0
    style KNL fill:#fff8e0,stroke:#c0a020
    style VENDOR fill:#fff0e0,stroke:#d07030
    style NATIVE fill:#e8ffe8,stroke:#308030
    style FWK fill:#f0e8ff,stroke:#7040b0
    style APP fill:#ffe8f0,stroke:#b03060
```

### 5.3 模型与推理层
- **信号编码器**：CSI -> 时频图/复数序列 embedding。
- **Wi-Chat 语义桥接层**：embedding -> Wi-Fi 语义 token（动作原语、节律原语、位置原语）。
- **多任务头 + LLM 推理器**：
  - 分类头：姿势/动作/手势。
  - 回归头：呼吸率/心率。
  - LLM：跨时间语义一致性判断、异常修正、上下文推理。

**图 5-2　模型推理数据流图**

```mermaid
flowchart LR
    CSI["原始 CSI\n(多天线/子载波)"]
    PRE["预处理\n去噪·相位校正\n背景抑制·归一化"]
    WIN["多尺度切窗\n短窗(手势)\n长窗(生命体征)"]
    ENC["时空编码器\nCNN-Transformer\n→ latent z"]
    subgraph SEM["Wi-Chat 语义桥接"]
        TK1["seat_zone_token"]
        TK2["motion_token"]
        TK3["micro_vital_token"]
        TK4["context_token\n(来自 CarService)"]
    end
    LLM["小型指令微调 LLM\n链式推理 / 语义纠错"]
    subgraph HEADS["多任务输出头"]
        H1["姿势头\n多类分类"]
        H2["动作头\n时序分类+起止检测"]
        H3["手势头\n短窗高频"]
        H4["呼吸率头\n频谱峰值回归"]
        H5["心率头\n微动增强回归"]
    end
    CONF["置信度门限\n& 时序平滑"]
    OUT["BehaviorEvent\n/ VitalSigns\n发布至 WifiSenseService"]
    CSI --> PRE --> WIN --> ENC
    ENC --> TK1 & TK2 & TK3
    TK4 --> LLM
    TK1 & TK2 & TK3 --> LLM
    LLM --> H1 & H2 & H3 & H4 & H5
    H1 & H2 & H3 & H4 & H5 --> CONF --> OUT
```

---

## 6. Wi-Chat 在座舱场景的改造

### 6.1 核心思想
Wi-Chat 的关键价值在于：将低层无线信号模式转成可由大模型理解的“语言化描述”。

在车内场景中，定义如下中间语义：
- `seat_zone_token`：座位区域与活动中心漂移。
- `motion_token`：周期/突发/方向性运动特征。
- `micro_vital_token`：呼吸与心动微振动强度、稳定性、频带置信度。
- `context_token`：车速、路况扰动等级、空调风量等级、座椅振动状态等。

LLM 根据 token 序列进行语义补全，解决传统纯分类器在复杂干扰场景下鲁棒性不足的问题。

### 6.2 多任务推理流程
1. CSI 预处理后形成多尺度窗口（短窗用于手势，长窗用于生命体征）。
2. 编码器输出 task-agnostic latent。
3. 语义桥接模块将 latent 离散化/文本化。
4. LLM 结合历史上下文执行链式推理：
   - 先判断“是否有有效人体活动”。
   - 再判断“活动类型与座位归属”。
   - 最后输出任务头结果和置信度。
5. 低置信度结果进入稳态滤波与回退策略。

**图 6-1　Wi-Chat 多任务推理时序图**

```mermaid
sequenceDiagram
    autonumber
    participant APP  as CockpitBehaviorApp
    participant SVC  as WifiSenseService
    participant DMN  as wifisense-daemon
    participant HAL  as vendor.wifisense.hal
    participant LLM  as LLM 推理器
    APP->>SVC: startSensing()
    SVC->>DMN: start() [Binder]
    DMN->>HAL: open() / setSampleRate()
    loop 每帧 CSI (20-100 ms)
        HAL-->>DMN: onCsiFrame(csi_data)
        DMN->>DMN: 预处理 (去噪·相位校正·背景抑制)
        DMN->>DMN: 多尺度切窗 → latent z
        DMN->>DMN: 语义桥接 → token 序列
        alt 高置信度 / 高频路径
            DMN->>DMN: 多任务头直接输出
        else 低置信度 / 复杂场景
            DMN->>LLM: 链式推理请求(tokens + history)
            LLM-->>DMN: 纠错后标签 + 置信度
        end
        DMN->>DMN: 时序平滑 / 置信度门限
        DMN-->>SVC: onBehaviorEvent(event) [Binder]
        DMN-->>SVC: onVitalSigns(vitals) [Binder]
        SVC-->>APP: IBehaviorListener.onEvent(event)
    end
    APP->>SVC: stopSensing()
    SVC->>DMN: stop()
    DMN->>HAL: close()
```

---

## 7. 信号与算法设计

### 7.1 预处理流水线
- 数据对齐：多天线、子载波时间同步。
- 去噪：Hampel/中值滤波 + 带通滤波。
- 相位校正：CFO/SFO 与随机相位漂移补偿。
- 静态分量抑制：滑动背景建模，增强人体动态分量。
- 切窗与归一化：按任务窗口输出张量。

**图 7-1　CSI 预处理流水线**

```mermaid
flowchart LR
    IN["原始 CSI\n多天线 × 子载波 × 时间"]
    SYNC["时间对齐\n多天线/子载波同步"]
    DENOISE["去噪\nHampel 滤波\n中值滤波"]
    BPF["带通滤波\n(按任务频带)"]
    PHASE["相位校正\nCFO/SFO 补偿\n随机相位去除"]
    BG["背景建模\n滑动均值抑制\n静态分量去除"]
    WIN_S["短窗 (0.1-0.5 s)\n手势 / 动作"]
    WIN_L["长窗 (8-20 s)\n呼吸率 / 心率"]
    NORM["归一化\nz-score / min-max"]
    OUT_S["短窗张量\n→ 编码器 (gesture/action)"]
    OUT_L["长窗张量\n→ 编码器 (vital signs)"]
    IN --> SYNC --> DENOISE --> BPF --> PHASE --> BG
    BG --> WIN_S --> NORM --> OUT_S
    BG --> WIN_L --> NORM --> OUT_L
```

### 7.2 姿势 / 动作 / 手势识别
- 编码器：轻量化时空 Transformer 或 CNN-Transformer 混合结构。
- 解码器：
  - 姿势头：多类分类。
  - 动作头：时序动作分类 + 起止点检测。
  - 手势头：短窗高频更新，支持在线交互。
- 时序平滑：HMM/CRF 或阈值状态机防止标签抖动。

### 7.3 呼吸率估计
- 推荐频带：0.1-0.6 Hz。
- 采用频谱峰值与时域周期联合估计，输出置信度。
- 估计公式（离散频谱峰值法）：

  $$
  RR = 60 \cdot f_{peak}, \quad f_{peak}=\arg\max_{f\in[0.1,0.6]} P(f)
  $$

### 7.4 心率估计
- 推荐频带：0.8-2.5 Hz（按场景可调）。
- 采用微动增强 + 自适应带通 + 频域峰值追踪。
- 估计公式：

  $$
  HR = 60 \cdot f_{peak}, \quad f_{peak}=\arg\max_{f\in[0.8,2.5]} P(f)
  $$

### 7.5 抗车载干扰策略
- 引入 `vehicle_noise_level`（来自 IMU/CAN）参与 LLM 语义推理。
- 路面颠簸时自动提高生命体征输出门限或延长窗口。
- 与座椅压力、方向盘触控等低成本传感器进行一致性校验（可选）。

---

## 8. AAOS 详细落地设计

### 8.1 进程与模块
- `vendor.wifisense.hal`（vendor 分区）
  - 采集 CSI、上报硬件状态、提供控制接口（启停、采样率、天线配置）。
- `wifisense-daemon`（native）
  - 预处理 + 推理管线执行。
  - 与 NNAPI / ONNX Runtime / TensorRT 后端适配。
- `WifiSenseService`（framework/system）
  - 暴露 AIDL 给系统应用。
  - 权限模型：仅系统签名应用可访问原始或高精数据。
- `CockpitBehaviorApp`（system app）
  - HMI 交互与策略编排。

**图 8-1　AAOS 进程与 Binder 通信图**

```mermaid
graph LR
    subgraph kernel["Kernel Space"]
        DRV["WiFi NIC Driver\n(CSI export)"]
    end
    subgraph vendor["Vendor Process (HAL)"]
        HAL_SRV["vendor.wifisense.hal\n(hwbinder)"]
    end
    subgraph native["Native Daemon (wifisense-daemon)"]
        PIPE["PreprocessPipeline"]
        INFER["InferenceEngine\n(NNAPI / ONNX)"]
        LLM_CL["LlmClient\n(按需调用)"]
        MNGR["DaemonManager\n(Binder server)"]
    end
    subgraph system["System Server (WifiSenseService)"]
        SVC_BINDER["Binder Stub\n(IWifiSenseManager)"]
        PERM["PermissionChecker"]
        WD["Watchdog"]
    end
    subgraph app["App Process"]
        CLIENT["IWifiSenseManager.Stub.Proxy"]
        LISTENER["IBehaviorListener"]
    end
    DRV -- "netlink/ioctl" --> HAL_SRV
    HAL_SRV -- "hwbinder callback" --> PIPE
    PIPE --> INFER
    INFER -- "低置信度" --> LLM_CL
    LLM_CL --> INFER
    INFER --> MNGR
    MNGR -- "Binder IPC" --> SVC_BINDER
    SVC_BINDER --> PERM
    PERM -- "通过" --> LISTENER
    WD -. "心跳监控" .-> MNGR
    CLIENT -- "startSensing() etc." --> SVC_BINDER
```

### 8.2 AIDL 接口草案
```aidl
package com.vehicle.wifisense;

parcelable VitalSigns {
  float respirationRateRpm;
  float heartRateBpm;
  float confidence;
  long timestampMs;
}

parcelable BehaviorEvent {
  String seatId;         // driver, passenger, rear_left, rear_right
  String category;       // posture, action, gesture
  String label;          // lean_forward, wave, swipe_left ...
  float confidence;
  long timestampMs;
}

interface IWifiSenseManager {
  void startSensing();
  void stopSensing();
  VitalSigns getLatestVitalSigns(String seatId);
  void registerBehaviorListener(IBehaviorListener listener);
  void unregisterBehaviorListener(IBehaviorListener listener);
}
```

### 8.3 权限与 SELinux
- 新增系统权限：`com.vehicle.permission.WIFI_SENSE`。
- 分离权限等级：
  - 普通座舱应用：仅可订阅低敏事件。
  - 系统安全组件：可访问置信度、诊断信息。
- SELinux 策略限定 HAL 与 daemon 的 Binder/socket 访问域。

### 8.4 与 CarService 协同
- 通过 Vehicle HAL / CarProperty 获取车速、挡位、振动等级。
- 将车况上下文注入推理引擎，动态调整阈值与策略。

---

## 9. 部署方案（AI 座舱）

### 9.1 目标硬件
- 座舱 SoC：8 核 CPU + NPU（>= 4 TOPS）建议。
- 内存预算：
  - 推理服务常驻 300-700 MB（取决于模型规模）。
  - 环形缓存 50-150 MB。

### 9.2 模型部署
- 模型拆分：
  - Base Encoder（INT8/FP16）
  - Multi-task Heads（INT8）
  - 小型指令微调 LLM（4bit/8bit 量化）
- 推理策略：
  - 高频任务（手势）走轻量路径。
  - 低频复杂任务（跨时序语义纠错）调用 LLM。
- 工程建议：
  - 支持热更新模型版本。
  - 启用 A/B 分区回滚。

### 9.3 容器化与发布
- 可选将 `wifisense-daemon` 及模型运行时封装为车端容器。
- OTA 发布内容：HAL 配置、模型文件、阈值策略、服务配置。
- 每次 OTA 后执行 smoke test：采集链路、推理延时、事件发布。

---

## 10. 实时性与资源预算

| 模块 | 目标时延 | 备注 |
|---|---:|---|
| CSI 采集+预处理 | 20-40 ms | 依赖采样率与天线数 |
| 编码器推理 | 30-60 ms | NPU 优先 |
| 多任务头输出 | 10-20 ms | CPU/NPU 均可 |
| LLM 语义纠错（按需） | 40-120 ms | 低频触发 |
| 端到端（无 LLM） | 80-130 ms | 高频路径 |
| 端到端（含 LLM） | 120-220 ms | 复杂场景 |

功耗策略：
- 车辆静止且无人时降采样或休眠。
- 有手势交互时提升短窗刷新率。

---

## 11. 数据闭环与训练策略

### 11.1 数据采集
- 场景覆盖：白天/夜晚、晴雨路况、不同座舱材质、不同体型衣着。
- 标注体系：
  - 姿势/动作/手势类别标签。
  - 呼吸率/心率参考值（胸带/医疗级设备作为离线基准）。

### 11.2 训练流程
1. 自监督预训练（CSI 时序重建、对比学习）。
2. 多任务联合微调（分类 + 回归）。
3. LLM 指令微调（基于 Wi-Fi 语义 token 与场景描述）。
4. 蒸馏与量化（面向车端部署）。

### 11.3 联邦与隐私（可选）
- 仅上传匿名统计特征与梯度摘要。
- 原始 CSI 默认留在车端。

---

## 12. 安全、隐私与合规
- 明确用户授权开关：生命体征检测可单独启停。
- 默认本地处理，不上传可识别个人行为序列。
- 数据加密：静态 AES-256，传输 TLS。
- 日志脱敏：仅记录模型版本、时延、置信度分位数。
- 合规建议：对齐所在地隐私法规与车厂数据治理规范。

---

## 13. 失效模式与降级策略
- 天线故障：自动切换单天线简化模型，降低功能等级。
- 强干扰：暂停生命体征输出，仅保留姿势/大动作。
- 低置信度：输出 `unknown`，避免错误控制指令。
- 服务异常：`WifiSenseService` 看门狗拉起 daemon 并告警。

**图 13-1　服务状态机与降级策略**

```mermaid
stateDiagram-v2
    [*] --> IDLE : 系统启动
    IDLE --> FULL : startSensing() / 检测到乘员
    FULL --> IDLE : stopSensing() / 长时无乘员
    FULL --> DEGRADED_VITAL : 强干扰 / 路面颠簸\nvehicle_noise_level=HIGH
    DEGRADED_VITAL --> FULL : 干扰消除
    FULL --> DEGRADED_ANTENNA : 天线故障
    DEGRADED_ANTENNA --> FULL : 天线恢复
    DEGRADED_ANTENNA --> DEGRADED_VITAL : 单天线 + 强干扰
    FULL --> ERROR : daemon 崩溃 / HAL 超时
    DEGRADED_VITAL --> ERROR : daemon 崩溃
    DEGRADED_ANTENNA --> ERROR : daemon 崩溃
    ERROR --> IDLE : Watchdog 重启 daemon / 告警上报
    state FULL {
        [*] --> NORMAL_FREQ
        NORMAL_FREQ --> HIGH_FREQ : 检测到手势触发
        HIGH_FREQ --> NORMAL_FREQ : 无手势交互 3s
    }
```

---

## 14. 验证与验收

### 14.1 台架测试
- 静态场景：单人/多人，标准动作集。
- 干扰注入：风扇、音响振动、路噪模拟。

### 14.2 实车测试
- 城市拥堵、环路高速、颠簸路面。
- 前后排多乘员并发动作。

### 14.3 验收指标
- 精度指标达到第 4 章目标。
- 24 小时稳定运行无内存泄漏与服务崩溃。
- OTA 后自动回归通过率 >= 98%。

---

## 15. 里程碑建议
1. **M1（4-6 周）**：完成 CSI 采集链路、单任务姿势识别 POC。
2. **M2（6-8 周）**：多任务模型 + AAOS 服务打通，HMI 联动。
3. **M3（6-10 周）**：引入 Wi-Chat 语义层与 LLM 纠错，完成实车优化。
4. **M4（4 周）**：量产化加固（安全、OTA、监控、回滚）。

---

## 16. 关键风险与缓解
- 风险：车载振动导致心率误检。
  - 缓解：融合车况噪声 token + 低置信度抑制。
- 风险：多人重叠动作导致座位归属混淆。
  - 缓解：空间波束特征 + 座位先验状态机。
- 风险：端侧算力不足。
  - 缓解：模型分级执行 + 量化蒸馏 + 动态帧率。

---

## 17. 结论
该方案将 Wi-Chat 的“Wi-Fi 信号语言化 + 大模型推理”能力与 AAOS 车规软件分层深度结合，可在 AI 座舱中实现对乘员姿势、动作、手势、呼吸率、心率的实时感知。通过多任务建模、语义纠错和车况上下文融合，在复杂车内环境中具备较高鲁棒性与可部署性，并可沿着 OTA 持续演进。
