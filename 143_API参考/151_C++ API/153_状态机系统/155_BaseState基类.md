# BaseState基类

<cite>
**本文引用的文件**   
- [BaseState.h](file://deploy/include/FSM/BaseState.h)
- [FSMState.h](file://deploy/include/FSM/FSMState.h)
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [State_Passive.h](file://deploy/include/FSM/State_Passive.h)
- [State_FixStand.h](file://deploy/include/FSM/State_FixStand.h)
- [State_RLBase.cpp](file://deploy/robots/b2/src/State_RLBase.cpp)
- [param.h](file://deploy/include/param.h)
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
10. [附录：自定义状态实现示例与最佳实践](#附录自定义状态实现示例与最佳实践)

## 简介
本文件为BaseState基类的权威API文档，面向机器人控制中的有限状态机（FSM）子系统。内容涵盖：
- BaseState的公共接口、构造函数参数(state, state_string)的作用与状态标识机制
- 生命周期方法enter()、pre_run()、run()、post_run()、exit()的执行顺序与职责
- 状态管理方法getStateString()、getState()、isState()的功能与使用场景
- registered_checks成员变量的作用与注册方式
- FSMStringMap全局映射表的作用与状态ID到字符串的转换机制
- 如何继承BaseState创建自定义状态类的完整流程与注意事项

## 项目结构
FSM相关头文件位于deploy/include/FSM目录下，具体包括BaseState、FSMState、CtrlFSM以及若干具体状态类（如State_RLBase、State_Passive、State_FixStand）。BaseState是所有状态的抽象基类；FSMState在其之上提供通用能力（如从配置解析transition条件、注册超时检查等）；CtrlFSM负责调度当前状态的生命周期并执行状态切换逻辑。

```mermaid
graph TB
subgraph "FSM核心"
A["BaseState<br/>定义状态基类"]
B["FSMState<br/>扩展通用行为"]
C["CtrlFSM<br/>运行时调度器"]
end
subgraph "具体状态"
D["State_RLBase<br/>强化学习基态"]
E["State_Passive<br/>被动模式"]
F["State_FixStand<br/>固定站立轨迹"]
end
A --> B
B --> D
B --> E
B --> F
C --> A
C --> B
```

图表来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)

## 核心组件
- BaseState：所有状态的抽象基类，维护状态ID与字符串映射，暴露生命周期钩子与状态查询接口，并提供registered_checks用于注册状态切换条件。
- FSMState：在BaseState基础上，自动从配置加载transitions，编译DSL表达式为可调用函数，并统一注册超时检查。
- CtrlFSM：周期性线程驱动的状态机调度器，按顺序调用pre_run->run->post_run，并在每步检查registered_checks决定是否切换状态。

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

## 架构总览
下图展示了状态机的整体运行流程：CtrlFSM在每个周期内调用当前状态的pre_run、run、post_run，然后遍历registered_checks判断是否需要切换到目标状态。若需要切换，则先调用旧状态的exit，再设置新状态并调用其enter。

```mermaid
sequenceDiagram
participant T as "CtrlFSM : : run_"
participant S as "当前状态(BaseState)"
participant N as "目标状态(BaseState)"
T->>S : pre_run()
T->>S : run()
T->>S : post_run()
T->>S : 遍历registered_checks
alt 满足切换条件
T->>S : exit()
T->>T : 更新currentState为N
T->>N : enter()
else 不切换
T-->>T : 继续下一周期
end
```

图表来源
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)
- [BaseState.h:21-32](file://deploy/include/FSM/BaseState.h#L21-L32)

## 详细组件分析

### BaseState类API详解
- 构造函数
  - 参数state：整型状态ID，唯一标识一个状态实例。
  - 参数state_string：状态名称字符串，用于日志、调试与配置映射。
  - 行为：将{state, state_string}插入全局映射表FSMStringMap，便于双向查找。
- 生命周期方法（虚函数，默认空实现，子类按需重写）
  - enter()：进入状态时的初始化逻辑（例如设置增益、启动线程、重置变量）。
  - pre_run()：每个周期开始前执行（如更新传感器、键盘输入等）。
  - run()：状态主循环逻辑（如计算控制量、下发指令）。
  - post_run()：每个周期结束后执行（如解锁并发布底层命令）。
  - exit()：退出状态时的清理逻辑（如停止线程、释放资源）。
- 状态管理方法
  - getStateString()：根据当前state_在FSMStringMap中查找对应的字符串名称。
  - getState()：返回当前状态ID。
  - isState(int state)：判断当前状态是否等于给定state。
- 状态检查条件注册
  - registered_checks：std::vector<std::pair<std::function<bool()>, int>>，元素为“条件函数 -> 目标状态ID”。在CtrlFSM每步中依次执行这些函数，一旦返回true即触发切换到对应目标状态。

章节来源
- [BaseState.h:16-35](file://deploy/include/FSM/BaseState.h#L16-L35)

### FSMStringMap全局映射表
- 类型：boost::bimap<int, std::string>，支持int<->string的双向查找。
- 作用：
  - 在BaseState构造时插入{state, state_string}。
  - 在FSMState中通过right侧查找目标状态名对应的ID，用于构建transition。
  - 在CtrlFSM初始化阶段从配置加载启用FSM列表，建立id->name映射。
- 使用场景：
  - 将人类可读的状态名与机器内部整数ID解耦，提高可配置性与可维护性。
  - 在运行时进行状态名与ID之间的快速转换。

章节来源
- [BaseState.h:11-19](file://deploy/include/FSM/BaseState.h#L11-L19)
- [FSMState.h:25-33](file://deploy/include/FSM/FSMState.h#L25-L33)
- [CtrlFSM.h:26-31](file://deploy/include/FSM/CtrlFSM.h#L26-L31)

### 生命周期方法的执行顺序与用途
- 执行顺序（由CtrlFSM::run_保证）：
  1) currentState->pre_run()
  2) currentState->run()
  3) currentState->post_run()
  4) 遍历registered_checks，若满足条件则切换状态：
     - 调用旧状态exit()
     - 更新currentState为新状态
     - 调用新状态enter()
- 用途建议：
  - enter：一次性初始化（如设置电机增益、启动策略线程、读取初始位置）。
  - pre_run：高频数据刷新（如低层状态更新、键盘输入更新）。
  - run：核心控制逻辑（如动作生成、轨迹跟踪）。
  - post_run：输出发布（如解锁并发送底层命令）。
  - exit：资源回收（如停止策略线程、释放句柄）。

章节来源
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)
- [FSMState.h:56-65](file://deploy/include/FSM/FSMState.h#L56-L65)

### 状态管理方法的使用场景
- getStateString()：用于日志记录、调试输出、错误提示等需要人类可读名称的场景。
- getState()：用于内部逻辑比较或统计。
- isState(int)：用于快速判断当前是否为某状态，常用于条件分支或安全检查。

章节来源
- [BaseState.h:29-31](file://deploy/include/FSM/BaseState.h#L29-L31)

### registered_checks成员变量的作用与注册方式
- 数据结构：vector<pair<函数指针, 目标状态ID>>。
- 作用：集中式声明状态切换条件，避免在run中硬编码分支。
- 注册方式：
  - 在FSMState构造函数中，从配置读取transitions，解析为目标状态ID，并将DSL编译后的函数封装为条件加入registered_checks。
  - 同时注册统一的超时检查（lowstate->isTimeout()），超时后切换到Passive。
  - 在具体状态类（如State_RLBase）中，可在构造函数中追加业务相关的检查条件（如姿态异常切换到Passive）。

章节来源
- [FSMState.h:17-54](file://deploy/include/FSM/FSMState.h#L17-L54)
- [State_RLBase.cpp:18-24](file://deploy/robots/b2/src/State_RLBase.cpp#L18-L24)

### 工厂宏与状态注册机制
- REGISTER_FSM(Derived)：自动生成工厂函数与静态注册器，将Derived类型的构造器注册到全局FsmMap中，键名为"State_" + 类名。
- getFsmMap()：获取全局工厂映射表，供CtrlFSM在初始化时动态创建状态实例。
- 使用方式：在每个具体状态类的头文件末尾添加REGISTER_FSM(YourState)。

章节来源
- [BaseState.h:37-54](file://deploy/include/FSM/BaseState.h#L37-L54)
- [CtrlFSM.h:38-44](file://deploy/include/FSM/CtrlFSM.h#L38-L44)

## 依赖关系分析
- BaseState依赖：
  - boost::bimap（用于FSMStringMap）
  - std::any、std::utility（基础库）
- FSMState依赖：
  - BaseState
  - Types.h、param.h（配置与类型）
  - Keyboard设备接口（用于键盘输入更新）
  - unitree_joystick_dsl.hpp（DSL解析与编译）
- CtrlFSM依赖：
  - BaseState
  - spdlog（日志）
  - yaml-cpp（配置解析）
  - unitree::common::RecurrentThread（周期性调度）

```mermaid
classDiagram
class BaseState {
+BaseState(state, state_string)
+enter()
+pre_run()
+run()
+post_run()
+exit()
+getStateString() string
+getState() int
+isState(state) bool
+registered_checks vector
-state_ int
}
class FSMState {
+FSMState(state, state_string)
+pre_run()
+post_run()
+static lowcmd
+static lowstate
+static keyboard
}
class State_RLBase {
+State_RLBase(state_mode, state_string)
+enter()
+run()
+exit()
}
class State_Passive {
+State_Passive(state, state_string)
+enter()
+run()
}
class State_FixStand {
+State_FixStand(state, state_string)
+enter()
+run()
}
class CtrlFSM {
+start()
+add(state)
-run_()
}
FSMState --|> BaseState
State_RLBase --|> FSMState
State_Passive --|> FSMState
State_FixStand --|> FSMState
CtrlFSM --> BaseState : "调度"
```

图表来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)

## 性能考量
- 状态切换开销：每次切换都会调用exit与enter，应避免在enter中进行昂贵初始化，必要时采用懒加载或缓存。
- registered_checks评估：每周期都会顺序执行所有条件函数，应保持条件函数轻量高效，避免阻塞或重IO。
- 线程安全：State_RLBase在enter中启动策略线程，在exit中等待线程结束，需确保多线程访问共享资源的同步。
- 周期性调度：CtrlFSM以固定dt运行，确保run与post_run执行时间稳定，避免抖动影响控制稳定性。

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- 状态未找到警告：当配置中transitions的目标状态未在FSMStringMap中注册时，会打印警告并跳过该transition。请确认状态已正确构造并注册。
- 重复状态ID错误：CtrlFSM::add会检测重复状态ID并退出程序。请确保各状态ID唯一。
- 超时切换：FSMState默认注册了超时检查，若底层状态长时间无响应，将自动切换到Passive。检查底层通信与心跳。
- 策略线程未退出：State_RLBase::exit中join策略线程，若未正确设置running标志可能导致卡死。确保enter中启动、exit中停止。

章节来源
- [FSMState.h:25-33](file://deploy/include/FSM/FSMState.h#L25-L33)
- [CtrlFSM.h:63-71](file://deploy/include/FSM/CtrlFSM.h#L63-L71)
- [FSMState.h:47-54](file://deploy/include/FSM/FSMState.h#L47-L54)
- [State_RLBase.h:28-57](file://deploy/include/FSM/State_RLBase.h#L28-L57)

## 结论
BaseState作为FSM的核心抽象，提供了清晰的状态生命周期与切换机制。配合FSMState的配置化transition与CtrlFSM的周期性调度，形成了可扩展、易维护的状态机框架。通过registered_checks与FSMStringMap，系统实现了灵活的条件切换与可读的状态标识。遵循本文档的实践，可以快速构建高质量的机器人控制状态类。

[本节为总结性内容，无需特定文件引用]

## 附录：自定义状态实现示例与最佳实践

### 继承BaseState/FSMState的步骤
1. 新建状态类，继承自FSMState（推荐）或直接继承BaseState（较少见）。
2. 在构造函数中调用父类构造函数，传入state与state_string。
3. 根据需要重写enter()、run()、post_run()、exit()。
4. 在构造函数或合适位置向registered_checks追加条件函数与目标状态ID。
5. 在头文件末尾使用REGISTER_FSM(YourState)完成工厂注册。

章节来源
- [FSMState.h:12-14](file://deploy/include/FSM/FSMState.h#L12-L14)
- [BaseState.h:45-54](file://deploy/include/FSM/BaseState.h#L45-L54)

### 示例：基于State_RLBase的自定义RL状态
- 参考State_RLBase的实现，在构造函数中加载策略配置与环境，并在registered_checks中添加业务条件（如姿态异常切换到Passive）。
- 在run()中获取策略输出的动作并写入底层命令。

章节来源
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_RLBase.cpp:6-32](file://deploy/robots/b2/src/State_RLBase.cpp#L6-L32)

### 示例：被动状态State_Passive
- 在enter中设置关节阻尼与增益，使机器人处于被动跟随模式。
- 在run中将目标位置设置为当前实际位置，实现零力矩跟随。

章节来源
- [State_Passive.h:11-46](file://deploy/include/FSM/State_Passive.h#L11-L46)

### 示例：固定站立状态State_FixStand
- 在enter中读取初始位置并设置增益。
- 在run中使用线性插值器按时间序列生成目标位置。

章节来源
- [State_FixStand.h:12-51](file://deploy/include/FSM/State_FixStand.h#L12-L51)

### 配置化transition与DSL条件
- 在config.yaml中为每个状态定义transitions，键为目标状态名，值为DSL表达式。
- FSMState会在构造时解析并编译DSL，生成可调用函数并注册到registered_checks。
- 同时注册超时检查，确保系统在异常情况下回到Passive。

章节来源
- [FSMState.h:17-54](file://deploy/include/FSM/FSMState.h#L17-L54)

### 常见陷阱与建议
- 确保所有状态ID唯一且已在FSMStringMap中注册。
- 避免在registered_checks中执行耗时操作。
- 在多线程状态下（如State_RLBase的策略线程），注意同步与资源释放。
- 使用getStateString()进行日志记录，便于问题定位。

章节来源
- [BaseState.h:29-31](file://deploy/include/FSM/BaseState.h#L29-L31)
- [CtrlFSM.h:82-113](file://deploy/include/FSM/CtrlFSM.h#L82-L113)