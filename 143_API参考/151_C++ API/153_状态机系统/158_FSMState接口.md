# FSMState接口

<cite>
**本文引用的文件**   
- [FSMState.h](file://deploy/include/FSM/FSMState.h)
- [BaseState.h](file://deploy/include/FSM/BaseState.h)
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [State_FixStand.h](file://deploy/include/FSM/State_FixStand.h)
- [State_Passive.h](file://deploy/include/FSM/State_Passive.h)
- [param.h](file://deploy/include/param.h)
- [unitree_articulation.h](file://deploy/include/unitree_articulation.h)
- [Types.h](file://deploy/robots/b2/include/Types.h)
- [State_RLBase.cpp（b2）](file://deploy/robots/b2/src/State_RLBase.cpp)
- [State_RLBase.cpp（g1_29dof）](file://deploy/robots/g1_29dof/src/State_RLBase.cpp)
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
本文件为FSMState接口的权威API文档，面向机器人控制中的有限状态机（FSM）子系统。FSMState抽象了“状态”的通用生命周期与行为契约，统一了状态初始化、每步更新、退出清理等关键阶段，并定义了与传感器数据、执行器通信以及键盘输入交互的协议。通过该接口，开发者可以以一致的方式扩展新的状态类型，同时保证与控制器调度、配置驱动和策略运行环境的无缝集成。

## 项目结构
FSM相关代码位于deploy/include/FSM目录下，配合各机型robot子目录下的具体实现，形成“接口定义 + 基类 + 控制器调度 + 多态状态实现”的分层结构：
- BaseState：状态抽象基类，提供生命周期钩子和注册机制
- FSMState：在BaseState基础上增加状态切换条件解析、预/后处理逻辑
- CtrlFSM：运行时调度器，周期性驱动当前状态的pre_run/run/post_run，并检查切换条件
- State_*：具体状态实现（如固定站立、被动模式、RL基类等）
- param.h：全局配置加载与命令行参数解析
- unitree_articulation.h：将底层LowState映射到Isaac Lab Articulation数据接口
- Types.h：不同机型的LowCmd/LowState类型别名

```mermaid
graph TB
subgraph "FSM核心"
BS["BaseState"]
FSS["FSMState"]
CFSM["CtrlFSM"]
end
subgraph "状态实现"
SPS["State_Passive"]
SFS["State_FixStand"]
SRLB["State_RLBase"]
end
subgraph "外部依赖"
P["param.h"]
UA["unitree_articulation.h"]
T["Types.h"]
end
BS --> FSS
FSS --> SPS
FSS --> SFS
FSS --> SRLB
CFSM --> FSS
SRLB --> UA
SRLB --> P
SFS --> P
SPS --> P
FSS --> T
```

图表来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [param.h:39-164](file://deploy/include/param.h#L39-L164)
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)
- [Types.h:1-6](file://deploy/robots/b2/include/Types.h#L1-L6)

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

## 核心组件
- BaseState：定义enter/pre_run/run/post_run/exit生命周期钩子；维护state标识与字符串映射；提供registered_checks用于注册切换条件。
- FSMState：继承BaseState，负责：
  - 构造时从配置解析transitions，编译DSL条件表达式，并将条件函数与目标状态ID绑定至registered_checks
  - pre_run中刷新低层状态与键盘输入
  - post_run中解锁并发布底层命令
  - 暴露静态成员lowcmd/lowstate/keyboard供状态实现访问
- CtrlFSM：运行时调度器，周期性调用currentState->pre_run()->run()->post_run()，并遍历registered_checks判断是否切换到下一状态。
- State_*：具体状态实现，覆盖enter/run/exit，按需设置增益、轨迹插值、策略线程、关节指令下发等。

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)

## 架构总览
FSMState作为状态抽象的核心，向上对接CtrlFSM调度器，向下通过静态成员与底层设备通信，并通过配置驱动的transition DSL实现灵活的状态切换。RL相关状态进一步封装Isaac Lab环境，将策略输出映射到关节指令。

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
+isState(int) bool
+registered_checks : vector<pair<function<bool>,int>>
}
class FSMState {
+pre_run()
+post_run()
+static lowcmd : unique_ptr<LowCmd_t>
+static lowstate : shared_ptr<LowState_t>
+static keyboard : shared_ptr<Keyboard>
}
class State_Passive {
+enter()
+run()
}
class State_FixStand {
+enter()
+run()
}
class State_RLBase {
+enter()
+run()
+exit()
}
class CtrlFSM {
+start()
+add(state)
-run_()
}
BaseState <|-- FSMState
FSMState <|-- State_Passive
FSMState <|-- State_FixStand
FSMState <|-- State_RLBase
CtrlFSM --> FSMState : "调度"
```

图表来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

## 详细组件分析

### FSMState接口设计目的与职责分离
- 设计目的：
  - 统一状态生命周期管理，确保进入/退出、每步更新与资源释放的一致性
  - 解耦状态业务逻辑与调度器，使状态可独立开发、测试与替换
  - 通过配置驱动的transition DSL，降低新增状态与切换条件的耦合度
- 职责分离：
  - BaseState：状态元信息与生命周期钩子
  - FSMState：状态通用预处理/后处理、切换条件注册
  - CtrlFSM：周期调度与状态切换决策
  - State_*：具体状态的业务实现（增益设置、轨迹规划、策略运行、指令下发）

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

### 方法签名与参数规范
- 生命周期钩子（由BaseState定义，FSMState及派生类可重写）：
  - enter()：状态进入时执行，适合初始化增益、启动线程、准备数据
  - pre_run()：每步开始前执行，FSMState默认刷新低层状态与键盘输入
  - run()：每步主逻辑，FSMState默认空实现，由派生类填充
  - post_run()：每步结束后执行，FSMState默认解锁并发布底层命令
  - exit()：状态退出时执行，适合停止线程、释放资源
- 切换条件注册：
  - registered_checks：vector<pair<function<bool>(), int>>，每个元素包含一个返回bool的条件函数和目标状态ID
  - FSMState构造时会从配置读取transitions，编译DSL条件，并自动注册到registered_checks
- 静态成员（供状态实现访问）：
  - lowcmd：指向底层命令对象（unique_ptr<LowCmd_t>）
  - lowstate：指向底层状态对象（shared_ptr<LowState_t>）
  - keyboard：键盘输入对象（shared_ptr<Keyboard>）

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)

### 与传感器数据的接口
- 通过unitree_articulation.h中的BaseArticulation模板，将LowState的数据映射到Isaac Lab Articulation接口：
  - 角速度、四元数、投影重力向量、关节位置/速度等
- 状态实现可通过env->robot->update()获取最新传感器数据，并在run中基于观测计算动作

章节来源
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)

### 与执行器的通信方式
- 通过静态成员lowcmd访问底层命令对象，设置关节增益、目标位置/速度/力矩等
- post_run中调用unlockAndPublish发布命令，确保每步更新及时生效
- 不同机型的LowCmd/LowState类型由Types.h定义，便于跨机型复用

章节来源
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [Types.h:1-6](file://deploy/robots/b2/include/Types.h#L1-L6)

### 状态切换协议与配置驱动
- 配置格式：config.yaml中FSM.<state>.transitions字段定义目标状态与切换条件（DSL表达式）
- 解析流程：构造FSMState时读取transitions，使用unitree::common::dsl::Parser解析并编译为可执行函数，绑定到registered_checks
- 运行时：CtrlFSM每步遍历registered_checks，若条件为真则切换到目标状态

章节来源
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [param.h:39-164](file://deploy/include/param.h#L39-L164)

### 错误处理与健壮性
- 配置缺失或非法：加载config.yaml失败时记录错误并退出
- 未知状态类型：CtrlFSM构造时若未找到对应状态工厂，抛出异常
- 超时保护：FSMState构造时默认注册超时检查，超时自动切换到Passive状态
- 日志记录：使用spdlog记录关键事件，便于调试与追踪

章节来源
- [param.h:39-164](file://deploy/include/param.h#L39-L164)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)

## 依赖关系分析
FSMState及其派生类依赖以下模块：
- BaseState：生命周期与注册机制
- param.h：配置加载与命令行参数
- unitree_articulation.h：传感器数据桥接
- isaaclab设备与MDP模块：键盘输入、动作/观测管理
- 机型Types.h：LowCmd/LowState类型定义

```mermaid
graph LR
FSS["FSMState"] --> BS["BaseState"]
FSS --> P["param.h"]
FSS --> KBD["Keyboard"]
SRLB["State_RLBase"] --> FSS
SRLB --> UA["unitree_articulation.h"]
SRLB --> ISAA["isaaclab MDP"]
SPS["State_Passive"] --> FSS
SFS["State_FixStand"] --> FSS
CFSM["CtrlFSM"] --> FSS
```

图表来源
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [param.h:39-164](file://deploy/include/param.h#L39-L164)
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)

章节来源
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

## 性能考量
- 线程模型：State_RLBase在enter中启动策略线程，按env.step_dt定时执行，避免阻塞主循环
- 锁与同步：unitree_articulation::update中对LowState加锁，确保传感器数据一致性
- 发布频率：CtrlFSM以1ms周期驱动状态，post_run中发布命令，需确保硬件接口支持该频率
- 条件评估：registered_checks中的条件函数应轻量，避免重计算或I/O操作

章节来源
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

## 故障排查指南
- 配置加载失败：检查config.yaml路径与权限，确认bin_path正确
- 未知状态类型：确认REGISTER_FSM宏已正确使用，且状态名与配置一致
- 状态不切换：检查transitions配置与DSL语法，确认条件函数返回值符合预期
- 超时进入Passive：检查lowstate->isTimeout()触发原因，排查通信延迟或心跳丢失
- 策略线程未退出：确保exit中正确设置policy_thread_running并join线程

章节来源
- [param.h:39-164](file://deploy/include/param.h#L39-L164)
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)

## 结论
FSMState接口通过清晰的生命周期钩子、配置驱动的切换条件和统一的传感器/执行器接口，为机器人状态机提供了高内聚、低耦合的实现基础。结合CtrlFSM调度器与各机型Types定义，开发者可以快速扩展新状态，并保持系统稳定性与可维护性。

## 附录：实现示例与最佳实践

### 接口版本兼容性与扩展机制
- 工厂注册：通过REGISTER_FSM宏自动注册状态工厂，新增状态无需修改调度器
- 字符串映射：FSMStringMap统一管理状态ID与名称，支持动态查找与日志输出
- 配置驱动：transitions字段支持DSL表达式，便于在不修改代码的情况下调整切换逻辑

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)

### 资源管理与错误处理最佳实践
- 进入状态（enter）：初始化增益、启动线程、分配内存，确保幂等性
- 每步更新（run）：仅执行必要计算，避免阻塞与I/O
- 退出状态（exit）：停止线程、释放资源、重置标志位
- 错误处理：记录日志、抛出异常或安全降级（如切换到Passive）

章节来源
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)

### 性能优化建议
- 条件函数轻量化：避免在registered_checks中执行耗时操作
- 批量更新：合并关节指令设置，减少重复赋值
- 线程隔离：策略线程与主循环分离，避免相互阻塞
- 缓存中间结果：对频繁计算的观测或动作进行缓存

章节来源
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [State_RLBase.cpp（b2）:1-32](file://deploy/robots/b2/src/State_RLBase.cpp#L1-L32)
- [State_RLBase.cpp（g1_29dof）:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)

### 具体实现示例（遵循接口规范创建新状态）
- 步骤1：继承FSMState并重写enter/run/exit
- 步骤2：在enter中设置增益、初始化变量、启动线程（如需）
- 步骤3：在run中读取传感器数据、计算动作、写入lowcmd
- 步骤4：在exit中停止线程、释放资源
- 步骤5：使用REGISTER_FSM宏注册状态
- 步骤6：在config.yaml中定义transitions与DSL条件

章节来源
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)

### 与传感器数据和执行器通信的协议说明
- 传感器数据：通过unitree_articulation::update将LowState映射到Articulation数据接口，状态实现可直接访问
- 执行器通信：通过lowcmd设置关节指令，post_run中发布命令
- 键盘输入：通过FSMState::keyboard访问按键状态，用于手动控制或调试

章节来源
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [State_RLBase.cpp（g1_29dof）:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)