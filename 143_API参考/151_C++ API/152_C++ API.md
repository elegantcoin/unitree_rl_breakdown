# C++ API

<cite>
**本文引用的文件**   
- [BaseState.h](file://deploy/include/FSM/BaseState.h)
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [FSMState.h](file://deploy/include/FSM/FSMState.h)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [State_FixStand.h](file://deploy/include/FSM/State_FixStand.h)
- [State_Passive.h](file://deploy/include/FSM/State_Passive.h)
- [param.h](file://deploy/include/param.h)
- [unitree_articulation.h](file://deploy/include/unitree_articulation.h)
- [unitree_joystick_dsl.hpp](file://deploy/include/unitree_joystick_dsl.hpp)
- [LinearInterpolator.h](file://deploy/include/LinearInterpolator.h)
- [State_RLBase.cpp](file://deploy/robots/b2/src/State_RLBase.cpp)
- [main.cpp](file://deploy/robots/b2/main.cpp)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与线程安全](#性能与线程安全)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：自定义状态实现示例](#附录自定义状态实现示例)

## 简介
本文件为 Unitree RL Lab 的 C++ API 文档，聚焦于状态机系统与控制器接口。内容涵盖：
- 状态机基类 BaseState、派生类 FSMState 与具体状态 State_RLBase、State_FixStand、State_Passive 的完整公共接口说明
- 控制器 CtrlFSM 的构造、启动、状态注册与切换机制
- 基于 DSL 的条件表达式（手柄按键组合）驱动的状态转换
- 与 ONNX Runtime 和 Unitree SDK2 的集成方式
- 内存管理、线程安全与性能优化最佳实践
- 完整的代码示例路径，展示如何实现自定义状态和处理硬件通信

## 项目结构
部署端关键头文件位于 deploy/include/FSM，包含状态机框架与常用状态；机器人特定实现位于 deploy/robots/*/src 与 main.cpp；参数与工具在 deploy/include/param.h 等文件中。

```mermaid
graph TB
subgraph "状态机框架"
A["BaseState.h"]
B["FSMState.h"]
C["CtrlFSM.h"]
D["State_RLBase.h"]
E["State_FixStand.h"]
F["State_Passive.h"]
end
subgraph "运行时支持"
G["param.h"]
H["unitree_joystick_dsl.hpp"]
I["LinearInterpolator.h"]
J["unitree_articulation.h"]
end
subgraph "机器人示例"
K["b2/main.cpp"]
L["b2/src/State_RLBase.cpp"]
end
A --> B
B --> C
B --> D
B --> E
B --> F
C --> G
B --> H
E --> I
D --> J
K --> C
K --> G
L --> D
```

图表来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [unitree_joystick_dsl.hpp:1-342](file://deploy/include/unitree_joystick_dsl.hpp#L1-L342)
- [LinearInterpolator.h:1-32](file://deploy/include/LinearInterpolator.h#L1-L32)
- [unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [main.cpp:1-55](file://deploy/robots/b2/main.cpp#L1-L55)
- [State_RLBase.cpp:1-32](file://deploy/robots/b2/src/State_RLBase.cpp#L1-L32)

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [unitree_joystick_dsl.hpp:1-342](file://deploy/include/unitree_joystick_dsl.hpp#L1-L342)
- [LinearInterpolator.h:1-32](file://deploy/include/LinearInterpolator.h#L1-L32)
- [unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [main.cpp:1-55](file://deploy/robots/b2/main.cpp#L1-L55)
- [State_RLBase.cpp:1-32](file://deploy/robots/b2/src/State_RLBase.cpp#L1-L32)

## 核心组件
- BaseState：状态机抽象基类，定义 enter/pre_run/run/post_run/exit 生命周期钩子，以及状态标识与条件检查注册表。
- FSMState：扩展 BaseState，提供低层命令/状态句柄、键盘输入更新、超时保护与基于 YAML 的过渡条件解析。
- CtrlFSM：控制循环与状态调度器，使用 RecurrentThread 周期性执行当前状态的 run 序列并处理状态切换。
- State_RLBase：强化学习策略运行状态，封装 isaaclab::ManagerBasedRLEnv 与 OrtRunner，独立线程执行策略推理。
- State_FixStand：固定姿态插值状态，按时间戳线性插值关节角度。
- State_Passive：被动模式状态，将电机置于跟随位置或指定模式。

章节来源
- [BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [FSMState.h:1-70](file://deploy/include/FSM/FSMState.h#L1-L70)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)

## 架构总览
状态机通过 YAML 配置加载启用的状态类型，利用工厂宏自动注册派生状态类。CtrlFSM 以固定周期调用当前状态的 pre_run/run/post_run，并在每个周期末尾评估 registered_checks 决定是否切换到目标状态。FSMState 统一处理低层通信数据刷新与发布，State_RLBase 在独立线程中运行策略推理，避免阻塞控制主循环。

```mermaid
sequenceDiagram
participant Main as "main.cpp"
participant Param as "param.h"
participant FSM as "CtrlFSM.h"
participant State as "FSMState.h / BaseState.h"
participant RT as "RecurrentThread"
participant Env as "isaaclab : : ManagerBasedRLEnv"
participant ORT as "OrtRunner"
participant HW as "Unitree DDS(LowCmd/LowState)"
Main->>Param : helper(argc, argv)
Main->>FSM : new CtrlFSM(config["FSM"])
FSM->>FSM : start()
FSM->>RT : create thread(dt=1ms)
loop 每周期
RT->>State : pre_run()
RT->>State : run()
RT->>State : post_run()
RT->>State : evaluate registered_checks()
alt 需要切换
State-->>State : exit()
State-->>State : enter()
end
end
Note over State,Env : State_RLBase : : enter 启动策略线程
State->>Env : step()/reset()
Env->>ORT : policy.onnx 推理
Env-->>State : action
State->>HW : 写入 motor_cmd 并发布
```

图表来源
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
- [FSMState.h:56-65](file://deploy/include/FSM/FSMState.h#L56-L65)
- [State_RLBase.h:15-47](file://deploy/include/FSM/State_RLBase.h#L15-L47)
- [State_RLBase.cpp:1-32](file://deploy/robots/b2/src/State_RLBase.cpp#L1-L32)
- [main.cpp:27-42](file://deploy/robots/b2/main.cpp#L27-L42)

## 详细组件分析

### BaseState 基类
- 职责：定义状态生命周期与通用能力（状态ID、字符串映射、条件检查注册）。
- 构造函数：接收状态ID与状态名，维护全局字符串映射。
- 虚函数：enter/pre_run/run/post_run/exit，供派生类重写。
- 成员：
  - state_：int 状态ID
  - registered_checks：vector<pair<function<bool()>, int>> 条件检查列表
- 方法：
  - getStateString/getState/isState：查询状态信息
- 设计要点：
  - 使用 bimap 维护 ID 与名称的双向映射
  - REGISTER_FSM 宏用于自动注册派生状态到工厂映射

章节来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [BaseState.h:37-55](file://deploy/include/FSM/BaseState.h#L37-L55)

### FSMState 中间态
- 职责：统一低层通信对象、键盘更新、超时保护与过渡条件解析。
- 静态成员：
  - lowcmd：LowCmd_t 智能指针，用于下发指令
  - lowstate：LowState_t 共享指针，用于读取传感器与关节状态
  - keyboard：Keyboard 共享指针，用于键盘输入
- 构造函数：
  - 从 YAML 读取 transitions，解析 DSL 表达式，生成可执行谓词并注册到 registered_checks
  - 默认注册“超时”条件，自动切换到 Passive
- 生命周期：
  - pre_run：刷新 lowstate 与 keyboard
  - post_run：解锁并发布 lowcmd
- 设计要点：
  - 使用 unitree::common::dsl::Parser 与 Compile 将字符串表达式编译为函数
  - 所有状态共享 lowcmd/lowstate/keyboard，需保证线程安全访问

章节来源
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [unitree_joystick_dsl.hpp:194-342](file://deploy/include/unitree_joystick_dsl.hpp#L194-L342)

### CtrlFSM 控制器
- 职责：状态机调度与执行循环。
- 构造函数：
  - 接受初始状态或 YAML 配置节点，根据配置动态创建状态实例
- 方法：
  - add(state)：添加新状态，检测重复ID
  - start()：初始化当前状态并启动 RecurrentThread
  - 析构：清理状态容器
- 内部循环 run_：
  - 依次调用 pre_run/run/post_run
  - 遍历 registered_checks，若满足则触发状态切换（exit -> 切换 -> enter）
- 设计要点：
  - dt=0.001s 固定周期
  - 使用 spdlog 记录日志
  - 通过 getFsmMap() 查找状态类型并实例化

章节来源
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)

### State_RLBase 强化学习状态
- 职责：运行 isaaclab::ManagerBasedRLEnv 与 OrtRunner，输出动作至电机。
- 构造函数：
  - 解析 policy_dir，加载 deploy.yaml，构建 Articulation 与 OrtRunner
  - 注册 bad_orientation 条件，异常时切换到 Passive
- enter：
  - 设置增益（kp/kd/dq/tau）
  - 启动独立策略线程，按 env.step_dt 定时调用 step()
- run：
  - 获取 action_manager 的输出，映射到 joint_ids_map 对应的电机指令
- exit：
  - 停止策略线程并 join
- 设计要点：
  - 策略线程与控制主循环分离，避免阻塞
  - 使用 unique_ptr/env 管理资源

章节来源
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_RLBase.cpp:1-32](file://deploy/robots/b2/src/State_RLBase.cpp#L1-L32)

### State_FixStand 固定姿态状态
- 职责：按时间戳对关节角度进行线性插值，进入固定站立姿态。
- 构造函数：
  - 从 YAML 读取 ts_/qs_ 与 kp/kd
- enter：
  - 设置增益，记录初始位置 q0 与起始时间 t0_
- run：
  - 计算当前时间 t，调用 linear_interpolate 得到目标角度并写入 motor_cmd
- 设计要点：
  - 使用 LinearInterpolator 进行分段线性插值

章节来源
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [LinearInterpolator.h:1-32](file://deploy/include/LinearInterpolator.h#L1-L32)

### State_Passive 被动状态
- 职责：将电机置于被动模式或跟随位置，保障安全。
- 构造函数：
  - 可选设置电机 mode
- enter：
  - 设置 kp=0、kd=给定值、dq=0、tau=0
- run：
  - 将 motor_cmd.q 设置为当前 motor_state.q，实现跟随
- 设计要点：
  - 作为默认安全状态，适用于超时或异常恢复

章节来源
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)

### 与 Unitree SDK2 的集成
- LowCmd/LowState：通过 FSMState::lowcmd/lowstate 共享，由 main.cpp 初始化并等待连接。
- BaseArticulation：适配 isaaclab::Articulation，从 LowState 提取 IMU、关节位置/速度，并加锁保证线程安全。
- ChannelFactory：在 main.cpp 中初始化 DDS 网络接口。

章节来源
- [main.cpp:10-25](file://deploy/robots/b2/main.cpp#L10-L25)
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)

### 与 ONNX Runtime 的集成
- OrtRunner：在 State_RLBase 与 State_Mimic 中通过 policy.onnx 加载模型，作为 isaaclab::ManagerBasedRLEnv 的算法后端。
- 部署流程：
  - 解析 policy_dir，定位 exported/policy.onnx
  - 将 OrtRunner 赋值给 env->alg
  - 在策略线程中调用 env->step() 完成推理与动作输出

章节来源
- [State_RLBase.cpp:12-16](file://deploy/robots/b2/src/State_RLBase.cpp#L12-L16)

## 依赖关系分析
- BaseState 被 FSMState 继承；FSMState 被 State_RLBase、State_FixStand、State_Passive 继承。
- CtrlFSM 依赖 BaseState 与 YAML 配置，并通过 getFsmMap() 动态实例化状态。
- FSMState 依赖 param.h（YAML）、unitree_joystick_dsl.hpp（DSL 解析）、unitree 低层通信类型。
- State_RLBase 依赖 isaaclab::ManagerBasedRLEnv 与 OrtRunner，以及 unitree_articulation.h。
- main.cpp 负责初始化 param、DDS、低层通信对象，并启动 CtrlFSM。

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
+registered_checks : vector<pair<function,bool>, int>
}
class FSMState {
+pre_run()
+post_run()
<<static>> lowcmd : unique_ptr<LowCmd_t>
<<static>> lowstate : shared_ptr<LowState_t>
<<static>> keyboard : shared_ptr<Keyboard>
}
class CtrlFSM {
+add(shared_ptr<BaseState>)
+start()
-run_()
}
class State_RLBase {
+enter()
+run()
+exit()
}
class State_FixStand {
+enter()
+run()
}
class State_Passive {
+enter()
+run()
}
class BaseArticulation {
+update()
}
FSMState --|> BaseState
State_RLBase --|> FSMState
State_FixStand --|> FSMState
State_Passive --|> FSMState
CtrlFSM --> BaseState : "调度"
State_RLBase --> BaseArticulation : "使用"
```

图表来源
- [BaseState.h:13-35](file://deploy/include/FSM/BaseState.h#L13-L35)
- [FSMState.h:9-70](file://deploy/include/FSM/FSMState.h#L9-L70)
- [CtrlFSM.h:11-117](file://deploy/include/FSM/CtrlFSM.h#L11-L117)
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [unitree_articulation.h:11-46](file://deploy/include/unitree_articulation.h#L11-L46)

## 性能与线程安全
- 控制周期：CtrlFSM 使用 1ms 周期，确保实时性。
- 策略线程：State_RLBase 在独立线程中运行 env->step()，避免阻塞控制主循环。
- 锁机制：BaseArticulation::update 使用 mutex 保护 LowState 数据访问。
- 内存管理：使用 std::unique_ptr/std::shared_ptr 管理环境、状态与通信对象，避免泄漏。
- 日志与调试：spdlog 输出关键事件，便于定位问题。
- 建议：
  - 避免在 run() 中进行耗时操作，尽量将计算卸载到策略线程
  - 合理设置步长与休眠策略，减少 CPU 抖动
  - 谨慎修改 registered_checks，避免频繁切换导致抖动

章节来源
- [CtrlFSM.h:80-113](file://deploy/include/FSM/CtrlFSM.h#L80-L113)
- [State_RLBase.h:28-47](file://deploy/include/FSM/State_RLBase.h#L28-L47)
- [unitree_articulation.h:21-41](file://deploy/include/unitree_articulation.h#L21-L41)

## 故障排查指南
- 通道占用：main.cpp 检查 LowCmd 通道是否被其他进程占用，否则退出。
- 连接等待：等待 LowState 连接成功后再初始化 FSM。
- 未知状态类型：CtrlFSM 构造时若找不到状态类型会抛出异常。
- 超时保护：FSMState 默认注册超时条件，自动切换到 Passive。
- 日志查看：启用 log 选项生成 log.txt，结合 spdlog 输出定位问题。

章节来源
- [main.cpp:10-25](file://deploy/robots/b2/main.cpp#L10-L25)
- [CtrlFSM.h:38-46](file://deploy/include/FSM/CtrlFSM.h#L38-L46)
- [FSMState.h:47-54](file://deploy/include/FSM/FSMState.h#L47-L54)
- [param.h:155-162](file://deploy/include/param.h#L155-L162)

## 结论
该状态机系统通过清晰的层次结构与 DSL 条件表达式，实现了灵活、可扩展的机器人控制流程。BaseState/FSMState 提供了统一的接口与基础设施，CtrlFSM 负责调度与切换，State_RLBase 等具体状态封装了业务逻辑。与 Unitree SDK2 和 ONNX Runtime 的集成使得策略推理与硬件通信高效解耦。遵循本文的最佳实践可实现稳定、高性能的部署。

## 附录：自定义状态实现示例
以下示例展示如何创建一个自定义状态并接入状态机：

- 步骤概览
  - 新建派生自 FSMState 的类，实现 enter/run/exit
  - 在构造函数中注册 transition 条件（可通过 YAML 或代码）
  - 使用 REGISTER_FSM 宏自动注册到工厂映射
  - 在 YAML 配置中添加该状态，并确保 id 唯一
  - 在 main.cpp 中初始化低层通信后，CtrlFSM 会自动加载并运行

- 参考实现路径
  - 自定义状态类定义与注册：[State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)、[State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)、[State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
  - 状态切换与调度：[CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
  - 低层通信与发布：[FSMState.h:56-65](file://deploy/include/FSM/FSMState.h#L56-L65)
  - 策略推理与 ONNX：[State_RLBase.cpp:12-16](file://deploy/robots/b2/src/State_RLBase.cpp#L12-L16)
  - 程序入口与初始化：[main.cpp:27-42](file://deploy/robots/b2/main.cpp#L27-L42)

- 硬件通信要点
  - 使用 FSMState::lowcmd 写入 motor_cmd，并在 post_run 中发布
  - 使用 FSMState::lowstate 读取 motor_state 与 IMU 数据
  - 在 BaseArticulation::update 中加锁保护共享数据

章节来源
- [State_RLBase.h:10-67](file://deploy/include/FSM/State_RLBase.h#L10-L67)
- [State_FixStand.h:9-59](file://deploy/include/FSM/State_FixStand.h#L9-L59)
- [State_Passive.h:8-49](file://deploy/include/FSM/State_Passive.h#L8-L49)
- [CtrlFSM.h:48-113](file://deploy/include/FSM/CtrlFSM.h#L48-L113)
- [FSMState.h:56-65](file://deploy/include/FSM/FSMState.h#L56-L65)
- [State_RLBase.cpp:12-16](file://deploy/robots/b2/src/State_RLBase.cpp#L12-L16)
- [main.cpp:27-42](file://deploy/robots/b2/main.cpp#L27-L42)