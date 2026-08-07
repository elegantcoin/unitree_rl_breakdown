# State_RLBase强化学习基础类

<cite>
**本文引用的文件**   
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [BaseState.h](file://deploy/include/FSM/BaseState.h)
- [FSMState.h](file://deploy/include/FSM/FSMState.h)
- [unitree_articulation.h](file://deploy/include/unitree_articulation.h)
- [manager_based_rl_env.h](file://deploy/include/isaaclab/envs/manager_based_rl_env.h)
- [algorithms.h](file://deploy/include/isaaclab/algorithms/algorithms.h)
- [param.h](file://deploy/include/param.h)
- [b2_State_RLBase.cpp](file://deploy/robots/b2/src/State_RLBase.cpp)
- [go2_State_RLBase.cpp](file://deploy/robots/go2/src/State_RLBase.cpp)
- [g1_29dof_State_RLBase.cpp](file://deploy/robots/g1_29dof/src/State_RLBase.cpp)
- [h1_State_RLBase.cpp](file://deploy/robots/h1/src/State_RLBase.cpp)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：实现示例与最佳实践](#附录实现示例与最佳实践)

## 简介
本文件为 State_RLBase 强化学习基础类的权威 API 文档。该类继承自 FSM 状态基类，封装了基于 ONNX 的模型推理、Isaac Lab 环境步进、关节控制命令下发以及状态切换条件注册等关键能力。通过它，开发者可以快速构建面向不同 Unitree 机器人的 RL 部署状态，并在 C++ 部署控制器中稳定运行。

## 项目结构
State_RLBase 位于部署层（C++），与以下模块协同工作：
- FSM 状态机：BaseState、FSMState 提供状态生命周期与通用切换逻辑
- 机器人抽象：unitree::BaseArticulation 将 Unitree 低层状态映射到 Isaac Lab 观测空间
- RL 环境：ManagerBasedRLEnv 管理观测/动作管理器与环境步进
- 算法接口：Algorithms/OrtRunner 封装 ONNX Runtime 推理
- 参数与配置：param.h 负责配置文件解析与策略路径解析

```mermaid
graph TB
subgraph "状态机"
Base["BaseState"]
FSM["FSMState"]
RLBase["State_RLBase"]
end
subgraph "环境与算法"
Env["ManagerBasedRLEnv"]
Alg["Algorithms / OrtRunner"]
ObsMgr["ObservationManager"]
ActMgr["ActionManager"]
end
subgraph "硬件抽象"
Art["unitree::BaseArticulation"]
LowState["LowState_t"]
LowCmd["LowCmd_t"]
end
Base --> FSM
FSM --> RLBase
RLBase --> Env
Env --> ObsMgr
Env --> ActMgr
Env --> Alg
Env --> Art
Art --> LowState
RLBase --> LowCmd
```

图表来源 
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

## 核心组件
- State_RLBase：RL 状态基类，负责策略线程启动、ONNX 模型加载、观测/动作管线集成、关节命令下发与状态切换检查注册
- ManagerBasedRLEnv：环境步进器，驱动观测计算、策略推理与动作处理
- unitree::BaseArticulation：将 Unitree 低层传感器数据（IMU、关节）同步到 Isaac Lab 观测
- OrtRunner：ONNX Runtime 封装，完成输入张量构造、推理执行与输出拷贝
- FSMState/BaseState：状态机框架，提供 enter/run/exit、预/后处理、超时保护与 DSL 条件切换

章节来源
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)

## 架构总览
State_RLBase 在进入状态时初始化增益并启动策略线程；策略线程以固定步长循环调用 env->step()，内部依次更新机器人状态、计算观测、执行 ONNX 推理、处理动作；run() 将动作写入底层电机命令；FSMState 在每个周期进行超时检测与 DSL 条件判断，满足条件则切换到目标状态（如 Passive）。

```mermaid
sequenceDiagram
participant FSM as "FSMState"
participant RL as "State_RLBase"
participant ENV as "ManagerBasedRLEnv"
participant ART as "BaseArticulation"
participant OBS as "ObservationManager"
participant ALG as "OrtRunner"
participant ACT as "ActionManager"
participant HW as "Unitree 低层(LowCmd)"
FSM->>RL : enter()
RL->>RL : 设置关节增益/阻尼<br/>初始化策略线程
RL->>ENV : reset()
loop 策略线程循环(step_dt)
RL->>ENV : step()
ENV->>ART : update()
ENV->>OBS : compute()
ENV->>ALG : act(obs)
ALG-->>ENV : action
ENV->>ACT : process_action(action)
end
FSM->>RL : run()
RL->>HW : 写入关节位置命令
FSM->>FSM : 检查超时/DSL条件
alt 条件满足
FSM-->>FSM : 切换到目标状态(如Passive)
end
```

图表来源 
- [State_RLBase.h:15-47](file://deploy/include/FSM/State_RLBase.h#L15-L47)
- [manager_based_rl_env.h:50-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L50-L66)
- [algorithms.h:64-93](file://deploy/include/isaaclab/algorithms/algorithms.h#L64-L93)
- [FSMState.h:56-65](file://deploy/include/FSM/FSMState.h#L56-L65)

## 详细组件分析

### State_RLBase 类 API 与职责
- 构造函数（各机型实现）：从配置读取策略目录，创建 ManagerBasedRLEnv，绑定 unitree::BaseArticulation，加载 OrtRunner 指向 policy.onnx，注册安全切换检查（如姿态异常切 Passive）
- enter()：设置关节刚度/阻尼、零速度/扭矩初始值，启动策略线程按 step_dt 循环执行 env->step()
- run()：获取已处理动作，映射到对应关节索引并写入 lowcmd 的电机命令
- exit()：停止策略线程并等待退出

```mermaid
classDiagram
class BaseState {
+enter()
+pre_run()
+run()
+post_run()
+exit()
+getStateString() string
+getState() int
+isState(state) bool
+registered_checks : vector<pair<function<bool>,int>>
}
class FSMState {
+pre_run()
+post_run()
+lowcmd : unique_ptr<LowCmd_t>
+lowstate : shared_ptr<LowState_t>
+keyboard : shared_ptr<Keyboard>
}
class State_RLBase {
-env : unique_ptr<ManagerBasedRLEnv>
-policy_thread : thread
-policy_thread_running : bool
+enter()
+run()
+exit()
}
class ManagerBasedRLEnv {
+reset()
+step()
+cfg : YAML : : Node
+observation_manager : unique_ptr<ObservationManager>
+action_manager : unique_ptr<ActionManager>
+robot : shared_ptr<Articulation>
+alg : unique_ptr<Algorithms>
}
class Algorithms {
<<interface>>
+act(obs) vector<float>
+get_action() vector<float>
}
class OrtRunner {
+act(obs) vector<float>
}
class BaseArticulation {
+update()
+lowstate : LowStatePtr
}
BaseState <|-- FSMState
FSMState <|-- State_RLBase
State_RLBase --> ManagerBasedRLEnv : "使用"
ManagerBasedRLEnv --> Articulation : "依赖"
ManagerBasedRLEnv --> Algorithms : "依赖"
OrtRunner --|> Algorithms : "实现"
BaseArticulation --|> Articulation : "继承"
```

图表来源 
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [State_RLBase.h:10-64](file://deploy/include/FSM/State_RLBase.h#L10-L64)
- [manager_based_rl_env.h:21-78](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L21-L78)
- [algorithms.h:13-27](file://deploy/include/isaaclab/algorithms/algorithms.h#L13-L27)
- [algorithms.h:29-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L29-L108)
- [unitree_articulation.h:11-44](file://deploy/include/unitree_articulation.h#L11-L44)

章节来源
- [State_RLBase.h:15-57](file://deploy/include/FSM/State_RLBase.h#L15-L57)
- [b2_State_RLBase.cpp:6-24](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L24)
- [go2_State_RLBase.cpp:6-24](file://deploy/robots/go2/src/State_RLBase.cpp#L6-L24)
- [g1_29dof_State_RLBase.cpp:35-53](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L53)
- [h1_State_RLBase.cpp:6-24](file://deploy/robots/h1/src/State_RLBase.cpp#L6-L24)

### 与 ONNX 模型推理的集成
- 模型加载：OrtRunner 在构造时加载 policy.onnx，解析输入/输出名称与形状，启用图优化
- 输入准备：ManagerBasedRLEnv 通过 ObservationManager 生成观测字典，键名需与 ONNX 输入一致
- 推理执行：OrtRunner::act 将观测向量转为 Tensor，调用 session.Run 得到输出
- 输出处理：结果拷贝至 Algorithms::action，供 ActionManager 处理并映射到关节命令

```mermaid
flowchart TD
Start(["开始"]) --> LoadModel["加载ONNX模型<br/>解析输入/输出形状"]
LoadModel --> PrepareObs["准备观测字典<br/>键名匹配输入名称"]
PrepareObs --> BuildTensors["构建输入Tensor"]
BuildTensors --> RunModel["session.Run 执行推理"]
RunModel --> CopyOut["复制输出到action"]
CopyOut --> End(["结束"])
```

图表来源 
- [algorithms.h:32-62](file://deploy/include/isaaclab/algorithms/algorithms.h#L32-L62)
- [algorithms.h:64-93](file://deploy/include/isaaclab/algorithms/algorithms.h#L64-L93)
- [manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)

章节来源
- [algorithms.h:32-93](file://deploy/include/isaaclab/algorithms/algorithms.h#L32-L93)
- [manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)

### 与 Unitree SDK2 的通信接口
- 数据接收：BaseArticulation::update 从 LowState_t 读取 IMU（角速度、四元数投影重力）与关节位置/速度
- 命令发送：State_RLBase::run 将动作写入 lowcmd 的 motor_cmd，由 FSMState::post_run 解锁并发布
- 安全机制：FSMState 构造时注册超时检查，若通信超时自动切换到 Passive

```mermaid
sequenceDiagram
participant Art as "BaseArticulation"
participant Low as "LowState_t"
participant RL as "State_RLBase"
participant FSM as "FSMState"
Art->>Low : 读取IMU与关节状态
Art-->>Art : 填充root_ang_vel_b/projected_gravity_b/joint_pos/vel
RL->>FSM : run()
FSM->>FSM : post_run() 解锁并发布LowCmd
```

图表来源 
- [unitree_articulation.h:21-41](file://deploy/include/unitree_articulation.h#L21-L41)
- [FSMState.h:62-65](file://deploy/include/FSM/FSMState.h#L62-L65)
- [b2_State_RLBase.cpp:26-32](file://deploy/robots/b2/src/State_RLBase.cpp#L26-L32)

章节来源
- [unitree_articulation.h:21-41](file://deploy/include/unitree_articulation.h#L21-L41)
- [FSMState.h:62-65](file://deploy/include/FSM/FSMState.h#L62-L65)
- [b2_State_RLBase.cpp:26-32](file://deploy/robots/b2/src/State_RLBase.cpp#L26-L32)

### 状态转换逻辑
- 默认超时切换：FSMState 构造时注册 isTimeout() -> Passive
- 自定义安全检查：State_RLBase 子类可注册 bad_orientation 等检查，触发即切换到 Passive
- 配置化切换：FSMState 支持从配置解析 transitions DSL，编译为函数用于切换判定

```mermaid
flowchart TD
A["进入状态"] --> B["注册默认超时检查"]
A --> C["注册自定义安全检查"]
B --> D{"是否超时?"}
C --> E{"是否触发安全检查?"}
D --> |是| F["切换到Passive"]
E --> |是| F
D --> |否| G["继续运行"]
E --> |否| G
```

图表来源 
- [FSMState.h:17-54](file://deploy/include/FSM/FSMState.h#L17-L54)
- [b2_State_RLBase.cpp:18-23](file://deploy/robots/b2/src/State_RLBase.cpp#L18-L23)

章节来源
- [FSMState.h:17-54](file://deploy/include/FSM/FSMState.h#L17-L54)
- [b2_State_RLBase.cpp:18-23](file://deploy/robots/b2/src/State_RLBase.cpp#L18-L23)

### 与 C++ 部署控制器的集成与数据流
- 入口与配置：param::helper 解析命令行与 config.yaml，parser_policy_dir 定位策略目录
- 策略线程：State_RLBase::enter 启动独立线程，按 step_dt 循环执行 env->step()
- 数据流：LowState -> BaseArticulation -> ObservationManager -> OrtRunner -> ActionManager -> LowCmd

```mermaid
graph LR
Param["param::helper/parser_policy_dir"] --> RLBase["State_RLBase::enter"]
RLBase --> Thread["策略线程(step_dt)"]
Thread --> EnvStep["ManagerBasedRLEnv::step"]
EnvStep --> Obs["ObservationManager::compute"]
EnvStep --> Alg["OrtRunner::act"]
EnvStep --> Act["ActionManager::process_action"]
Act --> Cmd["LowCmd 发布"]
```

图表来源 
- [param.h:122-162](file://deploy/include/param.h#L122-L162)
- [param.h:86-116](file://deploy/include/param.h#L86-L116)
- [State_RLBase.h:28-46](file://deploy/include/FSM/State_RLBase.h#L28-L46)
- [manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)

章节来源
- [param.h:86-116](file://deploy/include/param.h#L86-L116)
- [param.h:122-162](file://deploy/include/param.h#L122-L162)
- [State_RLBase.h:28-46](file://deploy/include/FSM/State_RLBase.h#L28-L46)
- [manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)

## 依赖关系分析
- State_RLBase 依赖 ManagerBasedRLEnv、OrtRunner、unitree::BaseArticulation、FSMState
- ManagerBasedRLEnv 依赖 ObservationManager、ActionManager、Algorithms、Articulation
- OrtRunner 依赖 ONNX Runtime API
- FSMState 依赖 param 配置与 Unitree 低层类型

```mermaid
graph TB
RLBase["State_RLBase"] --> Env["ManagerBasedRLEnv"]
RLBase --> FSM["FSMState"]
Env --> Obs["ObservationManager"]
Env --> Act["ActionManager"]
Env --> Alg["Algorithms/OrtRunner"]
Env --> Art["Articulation/BaseArticulation"]
Alg --> ORT["ONNX Runtime"]
FSM --> Param["param 配置"]
```

图表来源 
- [State_RLBase.h:10-64](file://deploy/include/FSM/State_RLBase.h#L10-L64)
- [manager_based_rl_env.h:21-78](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L21-L78)
- [algorithms.h:29-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L29-L108)
- [unitree_articulation.h:11-44](file://deploy/include/unitree_articulation.h#L11-L44)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [param.h:86-116](file://deploy/include/param.h#L86-L116)

章节来源
- [State_RLBase.h:10-64](file://deploy/include/FSM/State_RLBase.h#L10-L64)
- [manager_based_rl_env.h:21-78](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L21-L78)
- [algorithms.h:29-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L29-L108)
- [unitree_articulation.h:11-44](file://deploy/include/unitree_articulation.h#L11-L44)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [param.h:86-116](file://deploy/include/param.h#L86-L116)

## 性能考量
- 策略线程定时：使用高精度时钟与 sleep_until 保证 step_dt 精度，避免抖动
- 内存与张量：OrtRunner 复用输入/输出形状，减少重复分配
- 锁竞争：OrtRunner 对 action 访问加锁，避免多线程竞态
- 观察/动作管线：ObservationManager/ActionManager 解耦观测与动作，便于扩展与优化

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 输入名称不匹配：OrtRunner 会抛出运行时错误，确认 deploy.yaml 中的观测键名与 ONNX 输入一致
- 姿态异常切换：bad_orientation 检查触发将切换到 Passive，检查传感器或标定
- 通信超时：FSMState 默认超时检查将切换到 Passive，检查 DDS/网络接口与设备连接
- 策略目录解析：parser_policy_dir 会自动选择最新 exported 目录，确认策略导出成功

章节来源
- [algorithms.h:68-73](file://deploy/include/isaaclab/algorithms/algorithms.h#L68-L73)
- [b2_State_RLBase.cpp:18-23](file://deploy/robots/b2/src/State_RLBase.cpp#L18-L23)
- [FSMState.h:48-53](file://deploy/include/FSM/FSMState.h#L48-L53)
- [param.h:86-116](file://deploy/include/param.h#L86-L116)

## 结论
State_RLBase 提供了统一的 RL 部署状态基类，结合 ManagerBasedRLEnv 与 OrtRunner，实现了从传感器到策略推理再到关节控制的完整闭环。通过 FSMState 的安全检查与配置化切换，可在多机型上快速落地 RL 控制策略。

[本节为总结性内容，不直接分析具体文件]

## 附录：实现示例与最佳实践
- 初始化策略与环境
  - 从配置读取策略目录，构造 ManagerBasedRLEnv，绑定 unitree::BaseArticulation
  - 实例化 OrtRunner 指向 policy.onnx
  - 参考路径：[b2_State_RLBase.cpp:6-16](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L16)、[g1_29dof_State_RLBase.cpp:35-45](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L35-L45)
- 推理调用与动作处理
  - 在策略线程中循环 env->step()，内部完成观测计算、OrtRunner::act、动作处理
  - 参考路径：[manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)、[algorithms.h:64-93](file://deploy/include/isaaclab/algorithms/algorithms.h#L64-L93)
- 关节控制下发
  - 在 run() 中将动作映射到 joint_ids_map 对应的电机命令
  - 参考路径：[b2_State_RLBase.cpp:26-32](file://deploy/robots/b2/src/State_RLBase.cpp#L26-L32)、[go2_State_RLBase.cpp:26-32](file://deploy/robots/go2/src/State_RLBase.cpp#L26-L32)
- 自定义观测（可选）
  - 可通过 REGISTER_OBSERVATION 添加键盘速度指令等观测
  - 参考路径：[g1_29dof_State_RLBase.cpp:11-31](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L11-L31)
- 安全切换与超时保护
  - 注册 bad_orientation 检查，超时自动切换到 Passive
  - 参考路径：[b2_State_RLBase.cpp:18-23](file://deploy/robots/b2/src/State_RLBase.cpp#L18-L23)、[FSMState.h:48-53](file://deploy/include/FSM/FSMState.h#L48-L53)

章节来源
- [b2_State_RLBase.cpp:6-32](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L32)
- [go2_State_RLBase.cpp:6-32](file://deploy/robots/go2/src/State_RLBase.cpp#L6-L32)
- [g1_29dof_State_RLBase.cpp:11-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L11-L61)
- [h1_State_RLBase.cpp:6-32](file://deploy/robots/h1/src/State_RLBase.cpp#L6-L32)
- [manager_based_rl_env.h:59-66](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L59-L66)
- [algorithms.h:64-93](file://deploy/include/isaaclab/algorithms/algorithms.h#L64-L93)
- [FSMState.h:48-53](file://deploy/include/FSM/FSMState.h#L48-L53)