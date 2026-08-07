# Sim2Real实物部署

<cite>
**本文引用的文件**   
- [deploy/include/param.h](file://deploy/include/param.h)
- [deploy/include/unitree_articulation.h](file://deploy/include/unitree_articulation.h)
- [deploy/include/FSM/CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [deploy/include/FSM/BaseState.h](file://deploy/include/FSM/BaseState.h)
- [deploy/include/FSM/State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [deploy/include/FSM/State_Passive.h](file://deploy/include/FSM/State_Passive.h)
- [deploy/include/FSM/State_FixStand.h](file://deploy/include/FSM/State_FixStand.h)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h](file://deploy/include/isaaclab/envs/manager_based_rl_env.h)
- [deploy/include/isaaclab/utils/utils.h](file://deploy/include/isaaclab/utils/utils.h)
- [deploy/robots/go2/main.cpp](file://deploy/robots/go2/main.cpp)
- [deploy/robots/go2/config/config.yaml](file://deploy/robots/go2/config/config.yaml)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [scripts/rsl_rl/play.py](file://scripts/rsl_rl/play.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与实时性](#性能与实时性)
8. [域随机化策略](#域随机化策略)
9. [系统辨识方法](#系统辨识方法)
10. [自适应控制算法](#自适应控制算法)
11. [部署配置管理](#部署配置管理)
12. [部署流程](#部署流程)
13. [故障排查指南](#故障排查指南)
14. [结论](#结论)

## 简介
本文件面向Sim2Real（仿真到实物）的机器人控制部署，围绕Unitree RL Lab工程中的C++控制器、状态机、IsaacLab环境配置以及RSL-RL推理导出链路展开。重点说明：
- 域随机化策略：传感器噪声注入、动力学参数扰动与环境变化模拟
- 系统辨识方法：惯性参数估计、摩擦系数识别、通信延迟测量
- 自适应控制算法：在线参数调整、鲁棒控制、容错机制
- 实时性要求：控制频率保证、内存管理与计算资源优化
- 部署配置管理：参数校准、设备初始化、运行监控
- 具体部署流程与故障排查方法

## 项目结构
本项目将训练与部署解耦：
- Python侧（IsaacLab + RSL-RL）负责环境构建、域随机化、训练与策略导出（ONNX/JIT）
- C++侧（deploy）负责硬件通信、状态机调度、策略推理执行与关节控制

```mermaid
graph TB
subgraph "训练与导出(Python)"
A["velocity_env_cfg.py<br/>环境配置与域随机化"]
B["play.py<br/>加载检查点并导出策略(ONNX/JIT)"]
end
subgraph "部署(C++)"
C["main.cpp<br/>入口: DDS初始化, FSM启动"]
D["CtrlFSM.h<br/>状态机调度(1ms周期)"]
E["State_RLBase.h<br/>RL策略线程(step_dt定时)"]
F["ManagerBasedRLEnv.h<br/>观察/动作管理器, 策略调用"]
G["unitree_articulation.h<br/>底层关节/IMU数据同步"]
H["param.h<br/>参数与日志, 命令行解析"]
I["config.yaml<br/>FSM与策略路径等配置"]
end
A --> B
B --> I
C --> H
C --> I
C --> D
D --> E
E --> F
F --> G
```

**图表来源** 
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/robots/go2/config/config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)

**章节来源**
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [deploy/robots/go2/config/config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)

## 核心组件
- 参数与日志(param.h)
  - 命令行解析、版本信息、日志输出、配置文件加载、策略目录自动选择
- 状态机(CtrlFSM.h, BaseState.h)
  - 基于配置的动态注册与切换；固定周期(约1ms)驱动pre_run/run/post_run
- 状态实现(State_Passive.h, State_FixStand.h, State_RLBase.h)
  - 被动态、固定姿态插值态、RL基线态（含策略线程）
- IsaacLab环境封装(manager_based_rl_env.h)
  - 观察/动作管理器、step循环、robot更新、策略act调用
- Unitree关节抽象(unitree_articulation.h)
  - IMU与关节状态同步至Articulation数据
- 入口(main.cpp)
  - DDS初始化、低层通道检测、等待连接、FSM启动

**章节来源**
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/include/FSM/BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/FSM/State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [deploy/include/FSM/State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)

## 架构总览
下图展示从Python训练导出到C++部署执行的端到端流程，包括策略加载、状态机调度、观察/动作管线与底层通信。

```mermaid
sequenceDiagram
participant User as "用户"
participant Train as "play.py(训练/导出)"
participant Env as "velocity_env_cfg.py(环境)"
participant Deploy as "main.cpp(部署入口)"
participant FSM as "CtrlFSM(状态机)"
participant RL as "State_RLBase(策略线程)"
participant Mgr as "ManagerBasedRLEnv(观察/动作)"
participant Art as "BaseArticulation(IMU/关节)"
participant HW as "Unitree DDS(硬件)"
User->>Train : 运行play.py导出策略
Train->>Env : 加载任务配置
Train-->>User : 生成exported/policy.onnx/.pt
User->>Deploy : 启动控制器
Deploy->>Deploy : param : : helper解析参数/日志
Deploy->>HW : 初始化DDS并等待连接
Deploy->>FSM : 构造并启动FSM
FSM->>RL : 进入Velocity(RLBase)
RL->>Mgr : reset()
loop step_dt周期
RL->>Mgr : step()
Mgr->>Art : update()
Art-->>Mgr : IMU/关节状态
Mgr->>RL : obs
RL->>RL : 推理action
RL->>Mgr : process_action(action)
Mgr->>HW : 下发motor_cmd
end
```

**图表来源** 
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

## 详细组件分析

### 参数与日志(param.h)
- 功能要点
  - 获取可执行路径、确定项目与配置目录
  - 加载config.yaml，支持相对/绝对策略目录解析，自动选择最新exported
  - 命令行参数：help/version/log/network
  - 日志：控制台+滚动文件，按级别输出
- 复杂度与健壮性
  - 文件系统操作与YAML解析异常处理
  - 多线程安全：日志器为单例，避免竞争

**章节来源**
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)

### 状态机(CtrlFSM.h, BaseState.h)
- 设计模式
  - 工厂注册宏REGISTER_FSM，运行时根据配置创建状态实例
  - 状态转换通过registered_checks回调集合判定
- 实时性
  - RecurrentThread以固定周期(dt≈1ms)驱动run_，确保确定性调度
- 扩展性
  - 新增状态只需继承BaseState并注册

```mermaid
classDiagram
class BaseState {
+enter()
+pre_run()
+run()
+post_run()
+exit()
+getStateString() string
+isState(int) bool
+registered_checks
}
class CtrlFSM {
+start()
+add(state)
-run_()
-states
-currentState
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
CtrlFSM --> BaseState : "管理多个状态"
State_Passive --|> BaseState
State_FixStand --|> BaseState
State_RLBase --|> BaseState
```

**图表来源** 
- [deploy/include/FSM/BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/FSM/State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [deploy/include/FSM/State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)

**章节来源**
- [deploy/include/FSM/BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)

### RL基线状态(State_RLBase.h)
- 职责
  - 进入时设置关节增益(kp/kd/dq/tau)
  - 启动独立策略线程，以env.step_dt为周期执行reset与step
  - 退出时安全停止线程
- 关键点
  - 使用sleep_until保证稳定周期
  - 与ManagerBasedRLEnv协作完成obs→action→motor_cmd闭环

**章节来源**
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)

### IsaacLab环境封装(manager_based_rl_env.h)
- 职责
  - 解析cfg：step_dt、joint_ids_map、默认位姿、刚度阻尼
  - 初始化ObservationManager与ActionManager
  - step流程：robot.update → observation_manager.compute → alg.act → action_manager.process_action
- 实时性
  - step_dt由配置决定，需与策略线程一致

**章节来源**
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)

### Unitree关节抽象(unitree_articulation.h)
- 职责
  - 从LowState读取IMU四元数/角速度，映射到Articulation数据
  - 同步关节位置/速度到data.joint_pos/joint_vel
- 并发安全
  - 使用互斥锁保护lowstate访问

**章节来源**
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

### 入口与通信(main.cpp)
- 流程
  - 解析参数、初始化DDS网络接口
  - 检测低层通道占用，等待连接
  - 构造并启动FSM
- 错误处理
  - 通道占用时提示关闭其他进程并shutdown

**章节来源**
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)

### 工具函数(utils.h)
- CSV读取工具，便于导入轨迹或标定数据

**章节来源**
- [deploy/include/isaaclab/utils/utils.h:1-52](file://deploy/include/isaaclab/utils/utils.h#L1-L52)

## 依赖关系分析
- 模块耦合
  - main.cpp依赖param.h与config.yaml
  - CtrlFSM依赖BaseState及具体状态类
  - State_RLBase依赖ManagerBasedRLEnv与底层通信对象
  - ManagerBasedRLEnv依赖ObservationManager/ActionManager与Algorithms
  - BaseArticulation依赖LowState消息
- 外部依赖
  - YAML、spdlog、Boost程序选项、Eigen、unitree DDS SDK、ONNXRuntime（第三方库）

```mermaid
graph LR
main["main.cpp"] --> param["param.h"]
main --> cfg["config.yaml"]
main --> fsm["CtrlFSM.h"]
fsm --> base["BaseState.h"]
fsm --> pass["State_Passive.h"]
fsm --> stand["State_FixStand.h"]
fsm --> rlbase["State_RLBase.h"]
rlbase --> env["ManagerBasedRLEnv.h"]
env --> art["unitree_articulation.h"]
```

**图表来源** 
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/FSM/BaseState.h:1-55](file://deploy/include/FSM/BaseState.h#L1-L55)
- [deploy/include/FSM/State_Passive.h:1-49](file://deploy/include/FSM/State_Passive.h#L1-L49)
- [deploy/include/FSM/State_FixStand.h:1-59](file://deploy/include/FSM/State_FixStand.h#L1-L59)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

**章节来源**
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/include/FSM/CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [deploy/include/isaaclab/envs/manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [deploy/include/unitree_articulation.h:1-46](file://deploy/include/unitree_articulation.h#L1-L46)

## 性能与实时性
- 控制频率保证
  - FSM周期约1ms；策略线程按env.step_dt定时推进，建议使用高精度时钟与sleep_until
- 内存管理
  - 避免在热路径中频繁分配；共享数据结构加锁保护；日志采用滚动文件
- 计算资源优化
  - 策略推理使用ONNXRuntime CPU后端；必要时限制线程数与批大小
  - 传感器更新对齐物理步长，减少不必要重算

[本节为通用指导，不直接分析具体文件]

## 域随机化策略
- 传感器噪声注入
  - 在ObservationsCfg中对各观测项添加均匀噪声（如base_ang_vel、projected_gravity、joint_rel等），增强对真实传感器误差的鲁棒性
- 动力学参数扰动
  - 启动事件随机化刚体材料（静/动摩擦、恢复系数）、基础质量分布，提升模型不确定性下的泛化能力
- 环境变化模拟
  - 地形生成器组合多种子地形，训练期逐步增加难度；推演期可通过Play配置简化场景

```mermaid
flowchart TD
Start(["训练环境初始化"]) --> Noise["观测噪声注入<br/>base_ang_vel/projected_gravity/joint_rel等"]
Noise --> DynRand["动力学随机化<br/>摩擦系数/恢复系数/质量分布"]
DynRand --> Terrain["地形生成器<br/>多子地形混合"]
Terrain --> Push["间隔扰动<br/>随机推力/速度冲击"]
Push --> End(["训练样本多样性增强"])
```

**图表来源** 
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)

**章节来源**
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)

## 系统辨识方法
- 惯性参数估计
  - 建议在仿真环境中进行离线辨识：利用已知激励轨迹与接触力/加速度数据，最小化预测与实际误差，得到质量/惯量近似
- 摩擦系数识别
  - 通过静态/动态摩擦实验（斜坡滑动、恒速拖动）拟合静/动摩擦曲线，用于仿真材质随机化的边界设定
- 通信延迟测量
  - 在部署端记录命令下发与状态回传时间戳，统计往返延迟分布；在控制环路中加入前馈补偿或相位裕度调整

[本节为方法论指导，不直接分析具体文件]

## 自适应控制算法
- 在线参数调整
  - 基于观测误差与跟踪偏差，在线调节kp/kd或奖励权重，保持稳定性与性能平衡
- 鲁棒控制
  - 结合域随机化训练出的策略，配合限幅与饱和保护，提高抗扰能力
- 容错机制
  - 状态机提供Passive/FixStand等安全态；检测到通信超时或异常时主动降级

[本节为方法论指导，不直接分析具体文件]

## 部署配置管理
- 参数校准
  - config.yaml定义FSM状态、过渡条件、关节增益、策略目录等；不同机型可复用同一框架
- 设备初始化
  - main中初始化DDS、等待连接、校验通道占用；失败则提示并退出
- 运行监控
  - spdlog统一日志输出，支持控制台与滚动文件；可按需开启log参数

**章节来源**
- [deploy/robots/go2/config/config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)

## 部署流程
- 训练与导出
  - 使用play.py加载任务与环境配置，导出policy.onnx与policy.pt至logs/rsl_rl/<experiment>/exported
- 部署准备
  - 确认config.yaml中policy_dir指向正确的exported目录；检查DDS网络接口
- 启动控制器
  - 运行Go2控制器二进制，进入Passive态；按键切换到FixStand，再切换到Velocity(RLBase)
- 运行监控
  - 查看日志与关节状态，验证策略线程是否按step_dt稳定运行

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Play as "play.py"
participant FS as "文件系统"
participant Ctrl as "Go2控制器"
participant CFG as "config.yaml"
Dev->>Play : python scripts/rsl_rl/play.py --task ...
Play-->>FS : 写入exported/policy.onnx/.pt
Dev->>Ctrl : ./bin/controller --network eth0 --log
Ctrl->>CFG : 读取FSM与policy_dir
Ctrl-->>Dev : 进入Passive -> FixStand -> Velocity
```

**图表来源** 
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [deploy/robots/go2/config/config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)

**章节来源**
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [deploy/robots/go2/config/config.yaml:1-31](file://deploy/robots/go2/config/config.yaml#L1-L31)
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)

## 故障排查指南
- 无法连接机器人
  - 检查DDS网络接口参数；确认无其他进程占用低层通道；查看日志提示
- 策略未生效
  - 确认config.yaml中policy_dir正确；检查exported目录是否存在onnx/pt文件；确认State_RLBase线程已启动
- 控制抖动或不稳
  - 调整FixStand与Velocity态的kp/kd；检查传感器噪声范围是否过大；评估通信延迟影响
- 日志问题
  - 启用--log参数；检查log目录权限；确认spdlog滚动文件大小限制合理

**章节来源**
- [deploy/robots/go2/main.cpp:1-55](file://deploy/robots/go2/main.cpp#L1-L55)
- [deploy/include/param.h:1-164](file://deploy/include/param.h#L1-L164)
- [deploy/include/FSM/State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)

## 结论
该部署方案将IsaacLab的域随机化训练与C++实时控制紧密结合：通过状态机保障安全与可切换性，通过ManagerBasedRLEnv统一管理观察/动作流，借助Unitree DDS实现低延迟通信。域随机化提升了策略鲁棒性，系统辨识与通信延迟测量进一步缩小Sim2Real差距。建议在实际部署中持续采集数据，迭代优化随机化边界与控制参数，以获得更稳定的实物表现。