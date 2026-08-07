# ONNX模型推理

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [param.h](file://deploy/include/param.h)
- [g1_29dof_State_RLBase.cpp](file://deploy/robots/g1_29dof/src/State_RLBase.cpp)
- [go2_State_RLBase.cpp](file://deploy/robots/go2/src/State_RLBase.cpp)
- [b2_State_RLBase.cpp](file://deploy/robots/b2/src/State_RLBase.cpp)
- [g1_config.yaml](file://deploy/robots/g1_29dof/config/config.yaml)
- [go2_config.yaml](file://deploy/robots/go2/config/config.yaml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性介绍ONNX Runtime在Unitree RL Lab中的集成与使用，覆盖模型加载、初始化、推理流程（会话配置、输入输出张量处理、内存管理）、不同机器人型号的模型文件格式与参数配置方法，以及Sim2Sim验证与Sim2Real部署步骤。同时给出在状态机中集成ONNX推理的完整示例路径、常见问题与优化建议，帮助读者快速上手并稳定部署到真机。

## 项目结构
- 部署端C++控制器位于 deploy/robots/<robot>/src 与 deploy/include/FSM，通过状态机驱动策略执行。
- 每个机器人型号拥有独立的 config/config.yaml，声明启用的FSM、状态切换条件、策略目录等。
- 训练导出产物位于各策略目录下的 params/deploy.yaml 与 exported/policy.onnx，供运行时加载。
- ONNX Runtime头文件与库位于 deploy/thirdparty/onnxruntime-linux-x64-1.22.0。

```mermaid
graph TB
subgraph "部署控制器"
A["CtrlFSM<br/>状态机调度"] --> B["State_RLBase<br/>RL基类状态"]
B --> C["ManagerBasedRLEnv<br/>环境封装"]
C --> D["OrtRunner<br/>ONNX推理器"]
D --> E["policy.onnx<br/>ONNX模型"]
B --> F["unitree_articulation<br/>关节/低层接口"]
end
subgraph "配置与资源"
G["config.yaml<br/>FSM与策略路径"]
H["params/deploy.yaml<br/>观测/动作映射"]
I["exported/policy.onnx<br/>推理模型"]
end
G --> B
H --> C
I --> D
```

图表来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [g1_29dof_State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [g1_config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)

章节来源
- [README.md:88-141](file://README.md#L88-L141)
- [g1_config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)
- [go2_config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)

## 核心组件
- CtrlFSM：周期性运行当前状态，负责状态切换与生命周期管理。
- State_RLBase：RL策略状态的基类，负责创建环境、加载策略、启动推理线程、将动作写入底层指令。
- ManagerBasedRLEnv：IsaacLab环境封装，提供观测、动作管理与数据对齐。
- OrtRunner：基于ONNX Runtime的推理封装，负责加载policy.onnx并执行推理。
- unitree_articulation：对接Unitree底层关节状态与命令。

章节来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [g1_29dof_State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)

## 架构总览
下图展示从状态机到ONNX推理再到关节控制的端到端调用链。

```mermaid
sequenceDiagram
participant FSM as "CtrlFSM"
participant State as "State_RLBase"
participant Env as "ManagerBasedRLEnv"
participant Runner as "OrtRunner"
participant Model as "policy.onnx"
participant Art as "unitree_articulation"
FSM->>State : enter()
State->>Env : 构造(加载deploy.yaml, 绑定关节接口)
State->>Runner : 构造(policy.onnx)
FSM->>State : run()
State->>Env : step()
Env->>Runner : 推理(输入观测)
Runner->>Model : 前向计算
Model-->>Runner : 输出动作
Runner-->>Env : 动作张量
Env-->>State : processed_actions()
State->>Art : 写入关节目标角
```

图表来源
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
- [State_RLBase.h:15-47](file://deploy/include/FSM/State_RLBase.h#L15-L47)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)

## 详细组件分析

### 状态机与RL基类
- CtrlFSM以固定周期调用当前状态的pre_run/run/post_run，并在run后检查注册的条件进行状态切换。
- State_RLBase在enter时设置关节增益、更新机器人状态、启动策略线程；在run中将环境输出的动作映射到底层电机指令。

```mermaid
classDiagram
class CtrlFSM {
+start()
+add(state)
-run_()
-states
-currentState
}
class State_RLBase {
+enter()
+run()
+exit()
-env
-policy_thread
-policy_thread_running
}
class ManagerBasedRLEnv {
+step()
+reset()
+cfg
+alg
+action_manager
+robot
}
class OrtRunner {
+OrtRunner(model_path)
+run(inputs)
}
CtrlFSM --> State_RLBase : "调度"
State_RLBase --> ManagerBasedRLEnv : "使用"
ManagerBasedRLEnv --> OrtRunner : "推理"
```

图表来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)

章节来源
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
- [State_RLBase.h:15-57](file://deploy/include/FSM/State_RLBase.h#L15-L57)

### ONNX模型加载与推理流程
- 策略目录解析：根据config.yaml中的policy_dir定位策略目录，若不存在exported则自动选择最新带exported的子目录。
- 环境构建：读取params/deploy.yaml，建立观测与动作名称映射，绑定关节接口。
- 推理器构建：通过OrtRunner加载exported/policy.onnx，内部完成会话创建与IO绑定。
- 推理循环：每步由env.step触发，OrtRunner执行前向计算，返回动作张量，再由State_RLBase写入关节指令。

```mermaid
flowchart TD
Start(["进入Velocity状态"]) --> ParseCfg["解析config.yaml获取policy_dir"]
ParseCfg --> ResolveDir["解析策略目录(自动选择含exported的最新版本)"]
ResolveDir --> LoadDeploy["加载params/deploy.yaml构建环境"]
LoadDeploy --> BuildRunner["构造OrtRunner加载policy.onnx"]
BuildRunner --> Loop{"策略线程运行"}
Loop --> Step["env.step()"]
Step --> Inference["OrtRunner推理(输入观测)"]
Inference --> Actions["获取processed_actions()"]
Actions --> WriteCmd["写入关节目标角"]
WriteCmd --> Sleep["按dt休眠保证实时性"]
Sleep --> Loop
```

图表来源
- [param.h:86-116](file://deploy/include/param.h#L86-L116)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)
- [State_RLBase.h:28-46](file://deploy/include/FSM/State_RLBase.h#L28-L46)

章节来源
- [param.h:86-116](file://deploy/include/param.h#L86-L116)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)
- [State_RLBase.h:28-46](file://deploy/include/FSM/State_RLBase.h#L28-L46)

### 不同机器人型号的模型格式与参数配置
- 模型文件：统一为exported/policy.onnx，放置于策略目录下。
- 参数文件：params/deploy.yaml定义观测名、动作名、采样频率、归一化等关键映射。
- 状态机配置：config.yaml中Velocity节点指定policy_dir，并可启用多种策略（如mimic）。
- 多型号差异：Go2、B2、G1-29dof等在config.yaml中仅策略目录不同，State_RLBase实现一致。

章节来源
- [g1_config.yaml:63-70](file://deploy/robots/g1_29dof/config/config.yaml#L63-L70)
- [go2_config.yaml:27-31](file://deploy/robots/go2/config/config.yaml#L27-L31)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)
- [go2_State_RLBase.cpp:6-24](file://deploy/robots/go2/src/State_RLBase.cpp#L6-L24)
- [b2_State_RLBase.cpp:6-24](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L24)

### Sim2Sim与Sim2Real部署步骤
- Sim2Sim（Mujoco）：安装unitree_mujoco，配置simulate/config.yaml（robot、domain_id、enable_elastic_hand、use_joystick），启动仿真后运行控制器二进制。
- Sim2Real（真机）：直接运行控制器程序并指定网络接口，确保板载控制程序已关闭。

章节来源
- [README.md:110-141](file://README.md#L110-L141)

## 依赖关系分析
- 运行时依赖：ONNX Runtime头文件与库（deploy/thirdparty/onnxruntime-linux-x64-1.22.0）。
- 配置依赖：yaml-cpp用于解析config.yaml与deploy.yaml。
- 日志依赖：spdlog用于调试与记录。
- 通信依赖：unitree_sdk2提供的DDS与关节接口。

```mermaid
graph LR
Param["param.h<br/>配置与命令行"] --> CFG["config.yaml"]
CFG --> State["State_RLBase"]
State --> Env["ManagerBasedRLEnv"]
Env --> Runner["OrtRunner"]
Runner --> ORT["ONNX Runtime"]
State --> Art["unitree_articulation"]
```

图表来源
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [g1_config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)

章节来源
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [g1_config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)

## 性能考虑
- CPU/GPU加速：通过OrtRunner加载ONNX模型，可在构建或运行时选择CPU/GPU执行提供者（具体选项由OrtRunner封装决定）。
- 批处理推理：若deploy.yaml支持批量观测，可增大batch维度提升吞吐；注意内存分配与缓存复用。
- 实时性优化：
  - 固定周期调度：State_RLBase使用高精度时钟与sleep_until保证步长稳定。
  - 减少拷贝：尽量使用零拷贝或共享缓冲传递观测/动作张量。
  - 量化与图优化：导出阶段采用INT8/FP16量化与算子融合，降低延迟与内存占用。
- 监控与调优：开启spdlog日志，记录每步耗时与异常，定位瓶颈。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 策略目录未找到或无exported：确认config.yaml中policy_dir正确，且存在exported/policy.onnx与params/deploy.yaml。
- 观测/动作名不匹配：检查deploy.yaml中的键名与State_RLBase中注册的观测/动作是否一致。
- 姿态异常导致切换到Passive：检查bad_orientation检测阈值与环境重置逻辑。
- 实时性不足：检查线程优先级、sleep精度、ONNX执行提供者与模型大小。

章节来源
- [g1_29dof_State_RLBase.cpp:47-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L47-L53)
- [State_RLBase.h:15-47](file://deploy/include/FSM/State_RLBase.h#L15-L47)

## 结论
Unitree RL Lab通过状态机与IsaacLab环境封装，将ONNX Runtime无缝集成到机器人控制链路中。统一的模型与参数格式简化了跨型号部署，配合Sim2Sim/Sim2Real流程可实现从训练到真机的闭环。通过合理的会话配置、张量处理与内存管理，以及量化与批处理优化，可获得稳定高效的实时推理性能。

## 附录
- 代码级参考路径（不包含具体代码内容）：
  - 策略目录解析与默认选择：[param.h:86-116](file://deploy/include/param.h#L86-L116)
  - RL状态初始化与推理器加载：[g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)
  - 动作写入关节指令：[g1_29dof_State_RLBase.cpp:55-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L55-L61)
  - 状态机周期调度与切换：[CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
  - 策略线程与定时控制：[State_RLBase.h:28-46](file://deploy/include/FSM/State_RLBase.h#L28-L46)
  - 各型号配置示例：[g1_config.yaml:63-70](file://deploy/robots/g1_29dof/config/config.yaml#L63-L70), [go2_config.yaml:27-31](file://deploy/robots/go2/config/config.yaml#L27-L31)
  - Sim2Sim/Sim2Real部署说明：[README.md:110-141](file://README.md#L110-L141)