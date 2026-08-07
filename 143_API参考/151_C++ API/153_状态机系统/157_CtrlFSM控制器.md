# CtrlFSM控制器

<cite>
**本文引用的文件**   
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [BaseState.h](file://deploy/include/FSM/BaseState.h)
- [FSMState.h](file://deploy/include/FSM/FSMState.h)
- [State_FixStand.h](file://deploy/include/FSM/State_FixStand.h)
- [State_Passive.h](file://deploy/include/FSM/State_Passive.h)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [State_RLBase.cpp](file://deploy/robots/b2/src/State_RLBase.cpp)
- [main.cpp](file://deploy/robots/b2/main.cpp)
- [config.yaml](file://deploy/robots/b2/config/config.yaml)
- [param.h](file://deploy/include/param.h)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与实时性](#性能与实时性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：使用示例与最佳实践](#附录使用示例与最佳实践)

## 简介
本文件为 CtrlFSM 控制器的详细API文档，面向机器人底层控制场景中的状态机管理与调度。内容涵盖：
- CtrlFSM 类的核心功能：状态注册、状态转换、主循环执行流程、线程安全与内存管理策略
- REGISTER_FSM 宏的工厂注册机制
- 状态生命周期方法 enter、pre_run、run、post_run、exit 的调用顺序与时机
- 错误处理与异常恢复机制
- 完整的使用示例（从状态类定义、注册到启动控制循环）

该控制器基于 C++ 实现，结合 Unitree 运行时库、YAML 配置与 spdlog 日志系统，适用于对实时性与稳定性要求较高的机器人控制系统。

## 项目结构
与 CtrlFSM 相关的核心头文件位于 deploy/include/FSM 目录下，具体包括基类 BaseState、通用状态 FSMState、具体状态 State_FixStand、State_Passive、State_RLBase，以及控制器入口 CtrlFSM。实际运行入口在 robots/*/main.cpp，配置文件在 robots/*/config/config.yaml。

```mermaid
graph TB
subgraph "FSM核心"
A["BaseState.h"]
B["FSMState.h"]
C["CtrlFSM.h"]
D["State_FixStand.h"]
E["State_Passive.h"]
F["State_RLBase.h"]
end
subgraph "应用层"
G["main.cpp"]
H["config.yaml"]
I["param.h"]
end
A --> B
B --> C
B --> D
B --> E
B --> F
G --> C
G --> H
G --> I
```

图表来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [main.cpp:1-55](file://deploy/robots/b2/main.cpp#L1-L55)
- [config.yaml:1-31](file://deploy/robots/b2/config/config.yaml#L1-L31)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)

章节来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [main.cpp:1-55](file://deploy/robots/b2/main.cpp#L1-L55)
- [config.yaml:1-31](file://deploy/robots/b2/config/config.yaml#L1-L31)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)

## 核心组件
- BaseState：状态基类，维护状态ID与字符串映射，提供生命周期虚函数 enter/pre_run/run/post_run/exit，以及 registered_checks 用于条件检查注册。
- FSMState：继承自 BaseState，负责解析 YAML 中 transitions 配置，将 DSL 表达式编译为可执行函数并注册为状态转换条件；同时提供 pre_run/post_run 的通用行为（更新低层状态与键盘输入、解锁并发布命令）。
- CtrlFSM：状态机控制器，维护当前状态指针与状态列表，通过 RecurrentThread 周期性执行 run_ 主循环，完成 enter/pre_run/run/post_run 调用与状态转换评估。
- 具体状态类：State_FixStand、State_Passive、State_RLBase，分别实现固定姿态插值、被动模式与RL策略集成。

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)

## 架构总览
下图展示了 CtrlFSM 的状态机架构与关键交互：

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
+registered_checks : vector<pair<function<bool()>, int>>
}
class FSMState {
+pre_run()
+post_run()
<<static lowcmd, lowstate, keyboard>>
}
class State_FixStand {
+enter()
+run()
}
class State_Passive {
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
-currentState : shared_ptr<BaseState>
-states : vector<shared_ptr<BaseState>>
}
FSMState --|> BaseState
State_FixStand --|> FSMState
State_Passive --|> FSMState
State_RLBase --|> FSMState
CtrlFSM --> BaseState : "持有当前状态"
CtrlFSM --> FSMState : "管理状态集合"
```

图表来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)

## 详细组件分析

### CtrlFSM 控制器
- 构造函数
  - 直接构造：接收初始状态智能指针，放入 states 列表。
  - 配置构造：从 YAML 节点读取启用的 FSMs，构建 FSMStringMap（id->名称），并通过 getFsmMap() 查找类型对应的工厂函数，创建状态实例后加入 states。
- start()
  - 设置 currentState 为第一个状态并调用 enter()。
  - 创建 RecurrentThread 周期执行 run_，周期 dt=1ms。
- add(state)
  - 重复检测：若已存在相同状态ID则报错退出。
  - 移动插入状态对象。
- 析构
  - 清理状态列表。
- run_()（主循环）
  - 按序调用 currentState->pre_run(); run(); post_run();
  - 遍历 registered_checks，若某条件返回真且目标状态非当前状态，则执行 exit() 切换至新状态并 enter()。

```mermaid
sequenceDiagram
participant T as "RecurrentThread"
participant FSM as "CtrlFSM"
participant S as "当前状态(BaseState)"
participant Checks as "registered_checks"
T->>FSM : run_()
FSM->>S : pre_run()
FSM->>S : run()
FSM->>S : post_run()
loop 遍历检查条件
FSM->>Checks : 执行条件函数
alt 条件为真且目标状态不同
FSM->>S : exit()
FSM->>FSM : 切换到新状态
FSM->>S : enter()
else 无切换
FSM-->>T : 继续下一周期
end
end
```

图表来源
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)

章节来源
- [CtrlFSM.h:14-76](file://deploy/include/FSM/CtrlFSM.h#L14-L76)
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)

### BaseState 与状态注册机制
- 全局映射
  - FSMStringMap：bimap<int,string>，维护状态ID与名称的双向映射。
- 生命周期接口
  - enter/pre_run/run/post_run/exit 均为虚函数，默认空实现，由派生类覆盖。
- 条件检查
  - registered_checks：vector<pair<function<bool()>, int>>，每个元素包含一个布尔判断函数与目标状态ID。
- 工厂与注册宏
  - FsmFactory：std::function<std::shared_ptr<BaseState>(int, std::string)>
  - FsmMap：unordered_map<string, FsmFactory>
  - getFsmMap()：返回静态工厂映射表
  - REGISTER_FSM(Derived)：生成工厂函数与静态注册器，将 Derived 的工厂函数注册到 getFsmMap()，键名为类名（如 "State_FixStand"）。

```mermaid
flowchart TD
Start(["程序启动"]) --> LoadConfig["加载YAML配置<br/>解析FSM启用列表"]
LoadConfig --> BuildMap["构建FSMStringMap(id->name)"]
BuildMap --> FindFactory["根据type查找工厂函数<br/>getFsmMap()[\"State_\"+type]"]
FindFactory --> CreateState["调用工厂创建状态实例"]
CreateState --> AddToList["add(state)加入状态列表"]
AddToList --> Ready(["就绪"])
```

图表来源
- [BaseState.h:11-54](file://deploy/include/FSM/BaseState.h#L11-L54)
- [CtrlFSM.h:21-46](file://deploy/include/FSM/CtrlFSM.h#L21-L46)

章节来源
- [BaseState.h:11-54](file://deploy/include/FSM/BaseState.h#L11-L54)
- [CtrlFSM.h:21-46](file://deploy/include/FSM/CtrlFSM.h#L21-L46)

### FSMState：状态通用逻辑与DSL条件解析
- 初始化
  - 从 param::config["FSM"][state_string]["transitions"] 读取目标状态与条件表达式。
  - 使用 unitree::common::dsl::Parser 解析表达式并 Compile 生成可执行函数。
  - 将条件函数与目标状态ID注册到 registered_checks。
  - 自动注册超时检查：lowstate->isTimeout() 时切换到 Passive。
- pre_run/post_run
  - pre_run：更新低层状态与键盘输入。
  - post_run：解锁并发布低层命令。

```mermaid
flowchart TD
Init(["FSMState构造"]) --> ReadTrans["读取transitions配置"]
ReadTrans --> ParseExpr["解析DSL表达式"]
ParseExpr --> Compile["编译为可执行函数"]
Compile --> RegisterCheck["注册到registered_checks"]
RegisterCheck --> TimeoutCheck["注册超时检查(->Passive)"]
TimeoutCheck --> Done(["完成"])
```

图表来源
- [FSMState.h:12-54](file://deploy/include/FSM/FSMState.h#L12-L54)

章节来源
- [FSMState.h:12-54](file://deploy/include/FSM/FSMState.h#L12-L54)

### 具体状态类
- State_FixStand
  - enter：设置关节增益与初始位置，记录时间起点。
  - run：基于 ts_/qs_ 进行线性插值计算目标关节角度并写入命令。
- State_Passive
  - 构造：可选设置电机模式。
  - enter：设置kd并将kp置零，清零dq与tau。
  - run：将目标q设为当前关节角，实现“跟随”被动模式。
- State_RLBase
  - 构造：加载策略目录与ONNX模型，初始化 RL 环境。
  - enter：设置增益，启动策略线程周期性执行 env->step()。
  - run：从 action_manager 获取动作并写入命令。
  - exit：停止策略线程并 join。

章节来源
- [State_FixStand.h:12-51](file://deploy/include/FSM/State_FixStand.h#L12-L51)
- [State_Passive.h:11-45](file://deploy/include/FSM/State_Passive.h#L11-L45)
- [State_RLBase.h:15-57](file://deploy/include/FSM/State_RLBase.h#L15-L57)
- [State_RLBase.cpp:6-32](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L32)

### 主循环执行流程与状态转换
- 主循环周期 dt=1ms，由 RecurrentThread 驱动。
- 每周期执行顺序：pre_run -> run -> post_run。
- 状态转换评估：遍历 registered_checks，首个为真的条件决定 nextStateMode；若非当前状态则执行 exit -> 切换 -> enter。

```mermaid
flowchart TD
Enter(["进入run_"]) --> PreRun["pre_run()"]
PreRun --> Run["run()"]
Run --> PostRun["post_run()"]
PostRun --> EvalChecks{"遍历registered_checks"}
EvalChecks --> |找到条件| CheckTarget{"目标状态!=当前?"}
CheckTarget --> |是| Exit["exit()"]
Exit --> Switch["切换currentState"]
Switch --> NewEnter["enter()"]
NewEnter --> End(["结束周期"])
CheckTarget --> |否| End
EvalChecks --> |无条件| End
```

图表来源
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)

章节来源
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)

## 依赖关系分析
- 外部依赖
  - unitree::common::RecurrentThread：周期性线程执行 run_。
  - unitree::common::thread/recurrent_thread.hpp：线程抽象。
  - spdlog：日志输出。
  - yaml-cpp：配置解析。
  - isaaclab：RL环境与动作管理器（State_RLBase）。
- 内部依赖
  - CtrlFSM 依赖 BaseState/FSMState 及具体状态类。
  - FSMState 依赖 param 配置与 unitree dsl 解析器。
  - 具体状态类依赖低层命令/状态对象（lowcmd/lowstate）与外设（keyboard）。

```mermaid
graph TB
CtrlFSM["CtrlFSM.h"] --> BaseState["BaseState.h"]
CtrlFSM --> FSMState["FSMState.h"]
FSMState --> Param["param.h"]
FSMState --> DSL["unitree common dsl"]
State_RLBase["State_RLBase.h"] --> Isaaclab["isaaclab"]
State_RLBase --> LowCmd["LowCmd_t/LowState_t"]
State_FixStand["State_FixStand.h"] --> LowCmd
State_Passive["State_Passive.h"] --> LowCmd
```

图表来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)

章节来源
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)

## 性能与实时性
- 主循环周期：dt=1ms，确保高频控制。
- 线程模型：RecurrentThread 单线程周期性执行，避免竞争；RL策略线程独立运行，通过共享数据访问需保证一致性。
- 内存管理：状态对象以智能指针管理，析构时清理；状态切换不释放旧状态，仅替换指针。
- 建议优化：
  - 减少 registered_checks 数量与复杂度，避免每周期高开销计算。
  - 在 run() 中尽量使用轻量操作，避免阻塞。
  - 合理设置增益参数，防止控制抖动或超调。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 状态重复注册
  - 现象：add() 检测到重复状态ID，打印错误并退出。
  - 排查：检查 config.yaml 中 id 是否唯一，确认 REGISTER_FSM 是否正确。
- 未知状态类型
  - 现象：配置构造时找不到对应工厂函数，抛出 runtime_error。
  - 排查：确认 type 与类名匹配（如 "RLBase" -> "State_RLBase"），并确保 REGISTER_FSM 已生效。
- 通道占用
  - 现象：init_fsm_state() 检测到 lowcmd 通道被占用，提示关闭其他进程。
  - 排查：关闭占用 DDS 通道的进程，重试连接。
- 超时保护
  - 现象：lowstate->isTimeout() 触发，自动切换到 Passive。
  - 排查：检查通信链路、网络配置与设备连接。
- 策略线程未正确退出
  - 现象：State_RLBase::exit() 未 join 导致资源泄漏。
  - 排查：确保 exit() 中 policy_thread_running=false 且 joinable() 时 join。

章节来源
- [CtrlFSM.h:59-71](file://deploy/include/FSM/CtrlFSM.h#L59-L71)
- [CtrlFSM.h:38-46](file://deploy/include/FSM/CtrlFSM.h#L38-L46)
- [main.cpp:12-25](file://deploy/robots/b2/main.cpp#L12-L25)
- [FSMState.h:48-54](file://deploy/include/FSM/FSMState.h#L48-L54)
- [State_RLBase.h:51-57](file://deploy/include/FSM/State_RLBase.h#L51-L57)

## 结论
CtrlFSM 提供了一个清晰、可扩展的状态机框架，支持通过 YAML 配置动态启用状态、通过 DSL 表达式灵活定义转换条件，并结合 Unitree 运行时与 RL 环境实现复杂控制任务。其主循环严格遵循 enter/pre_run/run/post_run/exit 的生命周期，配合线程安全与内存管理策略，满足实时控制的稳定性需求。REGISTER_FSM 宏简化了状态注册过程，便于扩展新的状态类。

[本节为总结，不直接分析具体文件]

## 附录：使用示例与最佳实践

### 如何创建与使用 CtrlFSM 实例
- 步骤概览
  - 定义状态类：继承 FSMState，实现 enter/run/exit 等生命周期方法。
  - 注册状态：在类末尾添加 REGISTER_FSM(State_YourClass)。
  - 配置启用：在 config.yaml 的 FSM._ 下声明启用的状态及其 id/type。
  - 初始化与启动：在 main 中加载配置，创建 CtrlFSM 并调用 start()。
- 参考路径
  - 状态类定义与注册：[State_FixStand.h:12-59](file://deploy/include/FSM/State_FixStand.h#L12-L59)、[State_Passive.h:11-49](file://deploy/include/FSM/State_Passive.h#L11-L49)、[State_RLBase.h:15-67](file://deploy/include/FSM/State_RLBase.h#L15-L67)
  - 配置启用与转换条件：[config.yaml:1-31](file://deploy/robots/b2/config/config.yaml#L1-L31)
  - 主程序初始化与启动：[main.cpp:27-55](file://deploy/robots/b2/main.cpp#L27-L55)

### 状态转换条件编写
- 使用 DSL 表达式：例如 LT + A.on_pressed、start.on_pressed 等。
- 自动超时保护：所有状态均注册 lowstate->isTimeout() 切换到 Passive。
- 自定义条件：在状态构造中添加 registered_checks.emplace_back(...)。

章节来源
- [FSMState.h:17-54](file://deploy/include/FSM/FSMState.h#L17-L54)
- [config.yaml:11-30](file://deploy/robots/b2/config/config.yaml#L11-L30)

### 线程安全与内存管理要点
- 主循环单线程执行，避免竞争。
- RL策略线程独立运行，注意共享数据的同步与线程退出。
- 状态对象由智能指针管理，切换时不释放旧对象，析构时统一清理。

章节来源
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
- [State_RLBase.h:28-57](file://deploy/include/FSM/State_RLBase.h#L28-L57)