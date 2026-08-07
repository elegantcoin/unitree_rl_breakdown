# Sim2Sim和Sim2Real技术

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [tracking_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py)
- [unitree.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py)
- [export_deploy_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py)
- [train.py](file://scripts/rsl_rl/train.py)
- [play.py](file://scripts/rsl_rl/play.py)
- [csv_to_npz.py](file://scripts/mimic/csv_to_npz.py)
- [replay_npz.py](file://scripts/mimic/replay_npz.py)
- [config.yaml](file://deploy/robots/g1_29dof/config/config.yaml)
- [main.cpp](file://deploy/robots/g1_29dof/main.cpp)
- [CtrlFSM.h](file://deploy/include/FSM/CtrlFSM.h)
- [State_RLBase.cpp](file://deploy/robots/g1_29dof/src/State_RLBase.cpp)
- [State_Mimic.cpp](file://deploy/robots/g1_29dof/src/State_Mimic.cpp)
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
10. [附录：迁移流程与调试方法](#附录迁移流程与调试方法)

## 简介
本仓库为Unitree机器人在IsaacLab上的强化学习环境集合，覆盖Go2、H1、G1-29dof等机型。文档聚焦于Sim2Sim（仿真到仿真）与Sim2Real（仿真到实物）的迁移技术，包括：
- IsaacLab与Mujoco之间的模型转换和数据一致性保证
- 域随机化、系统辨识与自适应控制策略
- 参数调优方法与工具（运动学参数校准、动力学参数估计）
- 部署时的实时性要求与性能优化
- 数据格式转换与轨迹回放细节
- 完整的迁移流程与调试方法

## 项目结构
仓库按“任务配置 + 资产定义 + 训练/推理脚本 + 部署C++控制器”组织：
- 任务与环境配置：位于 source/unitree_rl_lab/unitree_rl_lab/tasks/*，包含速度跟踪与模仿任务的环境配置
- 机器人资产与执行器：source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py
- 训练与推理：scripts/rsl_rl/train.py、scripts/rsl_rl/play.py
- 数据转换与回放：scripts/mimic/csv_to_npz.py、scripts/mimic/replay_npz.py
- 部署控制器：deploy/robots/g1_29dof 下的C++主程序、FSM状态机与RL/Mimic状态实现

```mermaid
graph TB
subgraph "训练与仿真"
A["IsaacLab环境配置<br/>velocity_env_cfg.py / tracking_env_cfg.py"]
B["机器人资产与执行器<br/>unitree.py"]
C["训练入口<br/>train.py"]
D["推理入口<br/>play.py"]
end
subgraph "数据与回放"
E["CSV转NPZ<br/>csv_to_npz.py"]
F["NPZ回放<br/>replay_npz.py"]
end
subgraph "部署控制器"
G["C++主程序<br/>main.cpp"]
H["FSM状态机<br/>CtrlFSM.h"]
I["RL基类状态<br/>State_RLBase.cpp"]
J["模仿状态<br/>State_Mimic.cpp"]
K["部署配置<br/>config.yaml"]
end
A --> B
C --> A
D --> A
E --> F
C --> D
D --> G
G --> H
H --> I
H --> J
I --> K
J --> K
```

**图表来源** 
- [velocity_env_cfg.py:1-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L407)
- [tracking_env_cfg.py:1-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L345)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [State_Mimic.cpp:1-211](file://deploy/robots/g1_29dof/src/State_Mimic.cpp#L1-L211)
- [config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)

**章节来源**
- [README.md:1-151](file://README.md#L1-L151)

## 核心组件
- 环境与任务配置
  - 速度跟踪任务：定义场景、传感器、事件（域随机化）、命令、动作、观测、奖励、终止条件与课程学习
  - 模仿任务：基于运动轨迹（npz/csv）生成指令，提供锚点与多体相对位姿观测，强调姿态与速度误差奖励
- 机器人资产与执行器
  - 统一 ArticulationCfg 扩展，支持USD/URDF导入，关节名映射至SDK命名，执行器类型（ImplicitPD/IdealPD）与参数分组
- 训练与推理
  - train.py：构建环境、记录日志、导出部署配置、训练并保存检查点
  - play.py：加载检查点、导出ONNX/JIT、推理循环与可选实时模式
- 数据转换与回放
  - csv_to_npz.py：从CSV读取动作序列，插值重采样，计算速度与角速度，输出npz供训练使用
  - replay_npz.py：在IsaacSim中回放npz轨迹，验证数据一致性与可视化
- 部署控制器
  - main.cpp：初始化DDS、连接机器人、启动FSM
  - CtrlFSM.h：周期性运行当前状态，处理状态切换检查
  - State_RLBase.cpp：加载deploy.yaml与ONNX策略，将策略输出写入电机命令
  - State_Mimic.cpp：加载运动文件，计算参考姿态与观测，线程化策略执行

**章节来源**
- [velocity_env_cfg.py:1-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L407)
- [tracking_env_cfg.py:1-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L345)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [State_Mimic.cpp:1-211](file://deploy/robots/g1_29dof/src/State_Mimic.cpp#L1-L211)

## 架构总览
整体架构分为三层：训练仿真层（IsaacLab）、数据与回放层（脚本工具）、部署控制层（C++ FSM + ONNX策略）。训练阶段通过环境配置与随机化增强鲁棒性；推理阶段导出ONNX并在部署端加载；数据层负责轨迹格式转换与一致性校验。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Train as "训练脚本(train.py)"
participant Env as "IsaacLab环境(velocity/tracking)"
participant Export as "导出部署配置(export_deploy_cfg.py)"
participant Play as "推理脚本(play.py)"
participant Deploy as "部署控制器(main.cpp+FSM)"
participant Robot as "实体机器人"
Dev->>Train : 指定任务与超参
Train->>Env : 创建环境并训练
Train->>Export : 导出deploy.yaml与策略导出路径
Train-->>Dev : 保存检查点与日志
Dev->>Play : 加载检查点并导出ONNX/JIT
Play->>Deploy : 提供deploy.yaml与policy.onnx
Deploy->>Robot : DDS通信下发关节命令
Note over Deploy,Robot : 状态机管理Passive/FixStand/Velocity/Mimic
```

**图表来源** 
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)

## 详细组件分析

### 组件A：速度跟踪环境（IsaacLab）
- 场景与传感器：地面地形、接触传感器、高度扫描仪（可选）
- 事件与随机化：摩擦系数、恢复系数、质量扰动、外部力矩、重置分布、区间推搡
- 命令与动作：均匀速度命令、关节位置动作（含缩放与偏移）
- 观测与噪声：基础角速度、投影重力、速度命令、相对关节位置/速度、上一动作；支持历史长度与噪声注入
- 奖励与终止：跟踪线/角速度、存活、能量、滑移、足端间隙、不良接触、姿态与高度限制
- 课程学习：地形难度与速度命令等级渐进

```mermaid
flowchart TD
Start(["进入环境"]) --> InitScene["初始化场景与传感器"]
InitScene --> Randomize["启动随机化事件<br/>摩擦/质量/外力"]
Randomize --> StepLoop{"步进循环"}
StepLoop --> |是| Observe["采集观测<br/>加噪/历史拼接"]
Observe --> Command["生成速度命令"]
Command --> Action["动作映射与缩放"]
Action --> Physics["物理步进与渲染"]
Physics --> Reward["计算奖励与终止"]
Reward --> NextStep["更新步计数/课程"]
NextStep --> StepLoop
StepLoop --> |否| End(["结束"])
```

**图表来源** 
- [velocity_env_cfg.py:1-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L407)

**章节来源**
- [velocity_env_cfg.py:1-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L407)

### 组件B：模仿任务（IsaacLab）
- 命令源：从npz/csv生成的MotionCommand，包含锚点位姿与多体相对位姿/速度
- 观测：运动命令、锚点方向、基础角速度、相对关节位置/速度、上一动作
- 奖励：锚点全局位置/方向误差、多体相对位姿/方向/速度误差、关节加速度与扭矩惩罚、不良接触
- 终止：超时、锚点位置/方向越界、末端肢体位置越界

```mermaid
classDiagram
class MotionCommand {
+anchor_pos_w
+anchor_quat_w
+robot_anchor_pos_w
+robot_anchor_quat_w
+robot_body_pos_w
+robot_body_quat_w
}
class Observations {
+motion_command()
+motion_anchor_ori_b()
+base_ang_vel()
+joint_pos_rel()
+joint_vel_rel()
+last_action()
}
class Rewards {
+motion_global_anchor_position_error_exp()
+motion_global_anchor_orientation_error_exp()
+motion_relative_body_position_error_exp()
+motion_relative_body_orientation_error_exp()
+motion_global_body_linear_velocity_error_exp()
+motion_global_body_angular_velocity_error_exp()
}
MotionCommand <.. Observations : "提供命令与参考"
MotionCommand <.. Rewards : "用于误差计算"
```

**图表来源** 
- [tracking_env_cfg.py:1-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L345)
- [observations.py:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)

**章节来源**
- [tracking_env_cfg.py:1-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L345)
- [observations.py:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)

### 组件C：机器人资产与执行器
- 统一ArticulationCfg扩展，支持USD/URDF两种导入方式
- 关节名映射：joint_sdk_names确保仿真与SDK命名一致
- 执行器分组：按关节族设置刚度、阻尼、臂惯量、力/速限，便于域随机化与参数估计

```mermaid
classDiagram
class UnitreeArticulationCfg {
+joint_sdk_names : list[str]
+soft_joint_pos_limit_factor : float
}
class UnitreeUsdFileCfg {
+activate_contact_sensors : bool
+rigid_props
+articulation_props
}
class UnitreeUrdfFileCfg {
+fix_base : bool
+replace_cylinders_with_capsules : bool
+joint_drive
+rigid_props
+replace_asset(meshes_dir, urdf_path)
}
class Actuators {
+IdealPDActuatorCfg
+ImplicitActuatorCfg
}
UnitreeArticulationCfg --> UnitreeUsdFileCfg : "spawn"
UnitreeArticulationCfg --> UnitreeUrdfFileCfg : "spawn"
UnitreeArticulationCfg --> Actuators : "actuator groups"
```

**图表来源** 
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)

**章节来源**
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)

### 组件D：训练与推理流程
- 训练：创建环境、记录日志、导出deploy.yaml、训练并保存检查点
- 推理：加载检查点、导出ONNX/JIT、推理循环、可选real-time延时控制

```mermaid
sequenceDiagram
participant T as "train.py"
participant E as "环境"
participant X as "export_deploy_cfg.py"
participant P as "play.py"
participant O as "ONNX/JIT"
T->>E : gym.make(task, cfg)
T->>X : export_deploy_cfg(env, log_dir)
T->>T : runner.learn(...)
T-->>P : 保存检查点与deploy.yaml
P->>P : 加载检查点并导出O
P->>P : 推理循环(step_dt/real-time)
```

**图表来源** 
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)

**章节来源**
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)

### 组件E：数据格式转换与轨迹回放
- CSV→NPZ：读取CSV帧，插值重采样到目标fps，计算线性/角速度与关节速度，输出npz
- NPZ回放：在IsaacSim中逐帧设置根状态与关节状态，仅渲染不步进物理

```mermaid
flowchart TD
LoadCSV["加载CSV帧"] --> Interp["时间插值与Slerp旋转"]
Interp --> ComputeVel["数值微分求速度"]
ComputeVel --> SaveNPZ["保存npz(joint_pos/vel,body_pos/quat/lin_vel/ang_vel)"]
SaveNPZ --> Replay["replay_npz.py读取npz并回放"]
```

**图表来源** 
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)

**章节来源**
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)

### 组件F：部署控制器与状态机
- main.cpp：初始化DDS、等待低层通道、检查机器人型号、启动FSM
- CtrlFSM.h：周期性调用pre_run/run/post_run，检测切换条件并切换状态
- State_RLBase.cpp：加载deploy.yaml与ONNX策略，将策略输出映射到关节命令
- State_Mimic.cpp：加载运动文件，计算参考姿态与观测，线程化策略执行，超时/姿态异常切换

```mermaid
stateDiagram-v2
[*] --> Passive
Passive --> FixStand : "LT + up"
FixStand --> Passive : "LT + B"
FixStand --> Velocity : "RB + X"
Velocity --> Passive : "LT + B"
Velocity --> Mimic_Dance_102 : "LT(2s) + down"
Velocity --> Mimic_Gangnam_Style : "LT(2s) + left"
Mimic_Dance_102 --> Passive : "LT + B"
Mimic_Dance_102 --> Velocity : "RB + X"
Mimic_Gangnam_Style --> Passive : "LT + B"
Mimic_Gangnam_Style --> Velocity : "RB + X"
```

**图表来源** 
- [config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [State_Mimic.cpp:1-211](file://deploy/robots/g1_29dof/src/State_Mimic.cpp#L1-L211)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

**章节来源**
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [CtrlFSM.h:1-117](file://deploy/include/FSM/CtrlFSM.h#L1-L117)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [State_Mimic.cpp:1-211](file://deploy/robots/g1_29dof/src/State_Mimic.cpp#L1-L211)
- [config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)

## 依赖关系分析
- 训练脚本依赖IsaacLab环境与RSL-RL Runner，导出deploy.yaml与策略文件
- 部署控制器依赖deploy.yaml（关节映射、步长、动作/观测配置）与ONNX策略
- 资产模块依赖USD/URDF资源路径与执行器参数
- 数据脚本依赖IsaacSim AppLauncher与数学工具

```mermaid
graph LR
Train["train.py"] --> EnvCfg["velocity/tracking env config"]
Train --> ExportCfg["export_deploy_cfg.py"]
ExportCfg --> DeployYaml["deploy.yaml"]
Play["play.py"] --> Checkpoint["检查点"]
Play --> ONNX["policy.onnx/jit"]
Deploy["main.cpp + FSM"] --> DeployYaml
Deploy --> ONNX
Assets["unitree.py"] --> EnvCfg
Data["csv_to_npz.py / replay_npz.py"] --> EnvCfg
```

**图表来源** 
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)

**章节来源**
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)

## 性能与实时性
- 仿真步长与渲染间隔：decimation与sim.dt决定物理步长，render_interval影响可视化开销
- 传感器更新周期：接触传感器与高度扫描仪按最小更新周期或decimation倍率更新
- 推理实时性：play.py支持real-time模式，根据step_dt进行sleep补偿
- 部署控制：FSM以固定dt运行，策略线程按期望步长时间调度，避免抖动
- 性能优化建议：减少渲染频率、关闭不必要的传感器、批量环境并行、GPU加速（PhysX GPU patch count）

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- 训练失败或无法导出deploy.yaml：检查env_cfg与action/observation管理器是否启用对应项；确认log_dir权限
- 部署时策略加载失败：确认deploy.yaml中的joint_ids_map、step_dt、actions/observations与策略导出一致
- 状态机未切换：检查config.yaml中的transition表达式与按键映射；确认registered_checks逻辑
- 轨迹回放异常：核对csv_to_npz.py的输入fps与输出fps设置；确认npz字段顺序与单位一致
- 实时性不足：降低渲染分辨率、关闭视频录制、调整real-time sleep策略

**章节来源**
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [config.yaml:1-90](file://deploy/robots/g1_29dof/config/config.yaml#L1-L90)
- [csv_to_npz.py:1-332](file://scripts/mimic/csv_to_npz.py#L1-L332)
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)

## 结论
本项目提供了从IsaacLab训练到Mujoco验证再到实体部署的完整Sim2Sim/Sim2Real流水线。通过丰富的域随机化、严格的资产与执行器建模、标准化的数据转换与回放工具，以及健壮的部署状态机，实现了高鲁棒性的迁移与稳定可靠的实物控制。建议在训练中加强参数随机化范围与课程学习，在部署前进行Mujoco一致性验证与实时性压测，以确保迁移效果。

[本节为总结，无需特定文件引用]

## 附录：迁移流程与调试方法
- Sim2Sim（IsaacLab → Mujoco）
  - 准备：下载unitree_model或unitree_ros资源，配置UNITREE_MODEL_DIR/UNITREE_ROS_DIR
  - 训练：使用train.py训练策略，导出deploy.yaml与policy.onnx
  - 验证：在Mujoco中加载相同模型与策略，复现实验场景，对比轨迹与性能指标
  - 一致性保证：核对joint_sdk_names映射、执行器参数、传感器配置与步长
- Sim2Real（部署到实体）
  - 编译部署控制器，安装unitree_sdk2，配置网络接口
  - 运行g1_ctrl，选择Velocity或Mimic模式，按键切换状态
  - 监控：观察状态切换条件、姿态异常保护、超时退出
- 参数调优与系统辨识
  - 运动学参数校准：通过轨迹回放与视觉标定，修正初始姿态与关节零点
  - 动力学参数估计：利用激励轨迹与接触传感器数据，拟合摩擦、惯量与阻尼
  - 自适应控制：在部署端引入在线增益调节或扰动观测器，提升鲁棒性
- 数据格式与回放
  - CSV→NPZ：确保帧率一致、四元数wxyz顺序正确、速度计算采用中心差分
  - NPZ回放：仅渲染不步进物理，验证轨迹平滑性与单位一致性

[本节为流程与方法说明，无需特定文件引用]