# Python API

<cite>
**本文引用的文件**   
- [unitree_actuators.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py)
- [unitree.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py)
- [observations.py（locomotion）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py)
- [rewards.py（locomotion）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py)
- [curriculums.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py)
- [rsl_rl_ppo_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)
- [velocity_env_cfg.py（Go2）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [__init__.py（Go2 环境注册）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py)
- [__init__.py（G1-29dof 环境注册）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/__init__.py)
- [commands.py（mimic MotionCommand）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py)
- [observations.py（mimic）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py)
- [rewards.py（mimic）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py)
- [events.py（mimic）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/events.py)
- [terminations.py（mimic）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py)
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
10. [附录：API 参考与使用示例](#附录api-参考与使用示例)

## 简介
本文件为 Unitree RL Lab 的 Python API 详细文档，聚焦以下公共接口与扩展点：
- 执行器类 UnitreeActuator 及其配置类 UnitreeActuatorCfg 及多种型号预设
- 观测空间函数（ locomotion 与 mimic 两套）
- 奖励函数集合（ locomotion 与 mimic 两套）
- 算法配置 BasePPORunnerCfg（基于 RSL-RL PPO）
- 运动指令 MotionCommand 与相关观测、奖励、终止条件
- 与 IsaacLab 框架的集成方式与环境注册

文档面向不同技术背景的读者，提供从高层架构到代码级细节的分层说明，并给出错误处理与扩展建议。

## 项目结构
Unitree RL Lab 以“任务 + MDP + 资产”分层组织：
- assets/robots：机器人资产与执行器定义
- tasks/locomotion：四足/双足行走任务（速度跟踪等），包含 MDP（命令、观测、奖励、课程）、Agent（RSL-RL PPO 配置）、具体机器人环境配置
- tasks/mimic：动作模仿任务，包含自定义命令 MotionCommand、观测、奖励、事件与终止条件
- scripts：训练/回放脚本与工具

```mermaid
graph TB
subgraph "资产与执行器"
A["unitree_actuators.py<br/>UnitreeActuator, UnitreeActuatorCfg"]
B["unitree.py<br/>UnitreeArticulationCfg, 各机型配置"]
end
subgraph "行走任务(locomotion)"
C["velocity_env_cfg.py<br/>RobotEnvCfg, ObservationsCfg, RewardsCfg..."]
D["rsl_rl_ppo_cfg.py<br/>BasePPORunnerCfg"]
E["mdp: observations/rewards/curriculums"]
F["robots/go2/__init__.py<br/>gym.register"]
G["robots/g1/29dof/__init__.py<br/>gym.register"]
end
subgraph "模仿任务(mimic)"
H["commands.py<br/>MotionCommand, MotionCommandCfg"]
I["mdp: observations/rewards/events/terminations"]
end
A --> B
B --> C
C --> D
C --> E
C --> F
C --> G
H --> I
```

图表来源 
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)
- [observations.py（locomotion）:1-20](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L1-L20)
- [rewards.py（locomotion）:1-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L226)
- [curriculums.py:1-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L1-L62)
- [__init__.py（Go2）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py#L1-L13)
- [__init__.py（G1-29dof）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/__init__.py#L1-L13)
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)
- [observations.py（mimic）:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)
- [rewards.py（mimic）:1-83](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py#L1-L83)
- [events.py（mimic）:1-94](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/events.py#L1-L94)
- [terminations.py（mimic）:1-63](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py#L1-L63)

章节来源
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)
- [observations.py（locomotion）:1-20](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L1-L20)
- [rewards.py（locomotion）:1-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L226)
- [curriculums.py:1-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L1-L62)
- [__init__.py（Go2）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py#L1-L13)
- [__init__.py（G1-29dof）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/__init__.py#L1-L13)
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)
- [observations.py（mimic）:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)
- [rewards.py（mimic）:1-83](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py#L1-L83)
- [events.py（mimic）:1-94](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/events.py#L1-L94)
- [terminations.py（mimic）:1-63](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py#L1-L63)

## 核心组件
本节概述所有公共类的接口规范、继承关系与关键参数。

- UnitreeActuator 与 UnitreeActuatorCfg
  - 作用：实现 Unitree 关节的扭矩-速度曲线与摩擦模型，覆盖多型号预设
  - 继承：DelayedPDActuator / DelayedPDActuatorCfg
  - 关键属性：X1, X2, Y1, Y2, Fs, Fd, Va, armature
  - 关键方法：compute(control_action, joint_pos, joint_vel) -> ArticulationActions
  - 默认值与类型见配置文件段

- 观测空间函数（locomotion）
  - gait_phase(env, period) -> torch.Tensor：生成步态相位观测（sin/cos 二维）

- 奖励函数（locomotion）
  - energy, stand_still, orientation_l2, upward, joint_position_penalty, feet_stumble, feet_height_body, foot_clearance_reward, feet_too_near, feet_contact_without_cmd, air_time_variance_penalty, feet_gait, joint_mirror 等

- 课程函数（locomotion）
  - lin_vel_cmd_levels, ang_vel_cmd_levels：根据奖励表现自适应调整速度指令范围

- 算法配置（RSL-RL PPO）
  - BasePPORunnerCfg：封装 runner/policy/algorithm 常用超参

- 模仿任务命令与观测/奖励/终止
  - MotionCommand/MotionCommandCfg：加载并驱动运动轨迹，计算相对位姿与误差指标
  - 观测：robot_anchor_*、motion_anchor_*、robot_body_* 等
  - 奖励：指数形式的位姿/速度误差奖励，接触时间奖励
  - 终止：锚点位置/姿态越界、肢体相对位置越界等

章节来源
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [observations.py（locomotion）:1-20](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L1-L20)
- [rewards.py（locomotion）:1-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L226)
- [curriculums.py:1-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L1-L62)
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)
- [observations.py（mimic）:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)
- [rewards.py（mimic）:1-83](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py#L1-L83)
- [terminations.py（mimic）:1-63](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py#L1-L63)

## 架构总览
下图展示 IsaacLab ManagerBasedRLEnv 在 Unitree RL Lab 中的典型调用链：环境配置 -> 命令/观测/奖励/终止 -> 执行器 -> 仿真步进。

```mermaid
sequenceDiagram
participant User as "用户代码"
participant Env as "ManagerBasedRLEnv"
participant Cmd as "命令管理器(base_velocity/MotionCommand)"
participant Obs as "观测组(policy/critic)"
participant Rew as "奖励项集合"
participant Act as "执行器(UnitreeActuator)"
participant Sim as "IsaacSim/PhysX"
User->>Env : reset()
Env->>Cmd : 初始化命令(UniformLevelVelocityCommand/MotionCommand)
Env->>Obs : 构建观测(关节角/速、重力投影、指令等)
loop 每步
User->>Env : step(action)
Env->>Act : compute(action, pos, vel)
Act-->>Env : 应用扭矩(含摩擦与T-N曲线限制)
Env->>Sim : 推进仿真(dt)
Env->>Obs : 采样观测
Env->>Rew : 计算奖励
Env-->>User : 返回(obs, reward, terminated, truncated, info)
end
```

图表来源 
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)

## 详细组件分析

### UnitreeActuator 与 UnitreeActuatorCfg
- 设计要点
  - 基于 DelayedPDActuator，叠加 T-N 曲线限幅与摩擦模型
  - 支持多型号预设（M107_15/24、Go2HV、N7520_14p3/22p5、N5010_16、N5020_16、W4010_25）
- 关键属性与默认值
  - X1: 满扭矩最大转速(rad/s)，默认 1e9
  - X2: 空载转速(rad/s)，默认 1e9
  - Y1: 同向峰值扭矩(N·m)，必需
  - Y2: 反向峰值扭矩(N·m)，可选，默认 None
  - Fs/Fd/Va: 静/动摩擦系数与激活速度，默认 0.0/0.0/0.01
  - armature: 等效转动惯量，部分预设提供
- 关键方法
  - compute(control_action, joint_pos, joint_vel) -> ArticulationActions：计算期望扭矩，施加摩擦与限幅，返回关节力矩控制
- 继承关系
  - UnitreeActuatorCfg -> DelayedPDActuatorCfg
  - UnitreeActuator -> DelayedPDActuator

```mermaid
classDiagram
class DelayedPDActuatorCfg
class UnitreeActuatorCfg {
+float X1
+float X2
+float Y1
+float|None Y2
+float Fs
+float Fd
+float Va
+float armature
}
class DelayedPDActuator
class UnitreeActuator {
+torch.Tensor armature
+compute(control_action, joint_pos, joint_vel) ArticulationActions
-_clip_effort(effort) torch.Tensor
-_compute_effort_limit(max_effort) torch.Tensor
}
UnitreeActuatorCfg --|> DelayedPDActuatorCfg
UnitreeActuator --|> DelayedPDActuator
```

图表来源 
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)

章节来源
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)

### 观测空间（locomotion）
- gait_phase(env, period) -> torch.Tensor
  - 输入：环境句柄、周期
  - 输出：[num_envs, 2] 的 sin/cos 相位观测
  - 用途：为策略提供周期性步态信息

章节来源
- [observations.py（locomotion）:1-20](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L1-L20)

### 奖励函数（locomotion）
- 类别与用途
  - 关节能耗/静止惩罚：energy, stand_still
  - 基座姿态/速度：orientation_l2, upward, base_linear_velocity, base_angular_velocity
  - 关节约束：joint_vel_l2, joint_acc_l2, joint_torques_l2, action_rate_l2, dof_pos_limits
  - 脚端交互：feet_stumble, feet_height_body, foot_clearance_reward, feet_too_near, feet_contact_without_cmd, air_time_variance_penalty, feet_gait
  - 其他：joint_mirror（对称性）
- 典型参数
  - command_name：命令名称（如 base_velocity）
  - sensor_cfg/asset_cfg：SceneEntityCfg 指定传感器或资产
  - threshold/std/tanh_mult：阈值、标准差、tanh 缩放等

章节来源
- [rewards.py（locomotion）:1-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L226)

### 课程函数（locomotion）
- lin_vel_cmd_levels(env, env_ids, reward_term_name) -> torch.Tensor
- ang_vel_cmd_levels(env, env_ids, reward_term_name) -> torch.Tensor
- 行为：按 episode 统计奖励均值，若超过权重阈值则扩大速度指令范围（受 limit_ranges 限制）

章节来源
- [curriculums.py:1-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L1-L62)

### 算法配置（RSL-RL PPO）
- BasePPORunnerCfg
  - num_steps_per_env, max_iterations, save_interval, experiment_name
  - policy：隐藏层维度、激活函数、初始噪声
  - algorithm：学习率、折扣因子、KL 目标、梯度裁剪等

章节来源
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)

### 模仿任务：MotionCommand 与配套 MDP
- MotionCommand/MotionCommandCfg
  - 加载 .npz 运动数据，维护 time_steps、相对位姿、失败分箱与自适应采样
  - 暴露 anchor/body/joint 的位置、姿态、线/角速度等属性
  - 可视化：anchor 与 body 的目标/当前标记
- 观测（mimic）
  - robot_anchor_ori_w, robot_anchor_lin_vel_w, robot_anchor_ang_vel_w
  - robot_body_pos_b, robot_body_ori_b
  - motion_anchor_pos_b, motion_anchor_ori_b
- 奖励（mimic）
  - 指数形式误差：anchor 位置/姿态、body 相对位置/姿态、线/角速度
  - feet_contact_time：接触时间奖励
- 终止（mimic）
  - bad_anchor_pos/z_only, bad_anchor_ori, bad_motion_body_pos/z_only
- 事件（mimic）
  - randomize_joint_default_pos, randomize_rigid_body_com

```mermaid
flowchart TD
Start(["初始化 MotionCommand"]) --> Load["加载运动数据(.npz)<br/>设置时间步缓存"]
Load --> UpdateStep{"time_steps >= 长度?"}
UpdateStep --> |是| Resample["自适应重采样(失败分箱+核平滑)"]
UpdateStep --> |否| ComputeRel["计算相对位姿/速度"]
Resample --> ComputeRel
ComputeRel --> Metrics["更新误差指标/采样熵"]
Metrics --> End(["返回命令与指标"])
```

图表来源 
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)

章节来源
- [commands.py（mimic）:1-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L378)
- [observations.py（mimic）:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)
- [rewards.py（mimic）:1-83](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py#L1-L83)
- [events.py（mimic）:1-94](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/events.py#L1-L94)
- [terminations.py（mimic）:1-63](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py#L1-L63)

### 环境配置与注册（以 Go2 为例）
- RobotEnvCfg：场景、传感器、观察组、动作、命令、奖励、终止、事件、课程
- RobotPlayEnvCfg：推理模式简化配置
- gym.register：将环境 ID 映射到 ManagerBasedRLEnv 与配置入口

章节来源
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [__init__.py（Go2）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py#L1-L13)
- [__init__.py（G1-29dof）:1-13](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/__init__.py#L1-L13)

## 依赖关系分析
- 资产与执行器
  - unitree.py 引用 unitree_actuators.py 中的执行器配置
- 环境与 MDP
  - velocity_env_cfg.py 引用 mdp 模块的观测/奖励/课程函数
  - 通过 SceneEntityCfg 绑定传感器与资产
- 算法
  - rsl_rl_ppo_cfg.py 依赖 isaaclab_rl.rsl_rl 的配置类

```mermaid
graph LR
UAct["unitree_actuators.py"] --> UArt["unitree.py"]
UArt --> VCfg["velocity_env_cfg.py"]
VCfg --> MDP["mdp: observations/rewards/curriculums"]
VCfg --> Algo["rsl_rl_ppo_cfg.py"]
```

图表来源 
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)

章节来源
- [unitree_actuators.py:1-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L236)
- [unitree.py:1-718](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L718)
- [velocity_env_cfg.py:1-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L416)
- [rsl_rl_ppo_cfg.py:1-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L1-L37)

## 性能考虑
- 执行器
  - T-N 曲线限幅与摩擦模型在每步进行张量运算，注意批量维度与设备一致性
  - 合理设置 Va 避免数值不稳定；Y2 未设置时回退 Y1
- 观测与奖励
  - 大量张量操作应避免不必要的拷贝；利用 clip/scale 减少数值溢出
  - 接触传感器 track_air_time 需开启，否则 air_time_variance_penalty 会抛出异常
- 课程
  - 自适应范围更新频率由 episode 长度控制，避免过于频繁导致震荡
- 算法
  - 合适的 learning_rate、gamma、lam 与 KL 目标有助于稳定训练

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见异常
  - air_time_variance_penalty：当 ContactSensor.track_air_time=False 时抛出 RuntimeError
  - MotionCommand：路径无效或 .npz 缺失将触发断言
  - 命令/观测访问：command_name 不存在或传感器名不匹配将导致 KeyError
- 定位建议
  - 检查 SceneEntityCfg 的 name/body_names/joint_names 是否与场景一致
  - 确认传感器更新周期与仿真 dt 匹配
  - 打印 env.reward_manager._episode_sums 与 env.command_manager.get_term(...) 验证中间状态

章节来源
- [rewards.py（locomotion）:155-166](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L155-L166)
- [commands.py（mimic）:31-33](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L31-L33)

## 结论
Unitree RL Lab 在 IsaacLab 基础上提供了完整的 Unitree 机器人 RL 训练管线：从执行器建模、环境配置、MDP 设计到 RSL-RL 算法配置。通过模块化设计，用户可以快速替换执行器、观测、奖励与课程，适配不同机型与任务需求。

[本节为总结，不直接分析具体文件]

## 附录：API 参考与使用示例

### UnitreeActuator 与 UnitreeActuatorCfg
- 属性
  - X1: float，默认 1e9，单位 rad/s
  - X2: float，默认 1e9，单位 rad/s
  - Y1: float，必需，单位 N·m
  - Y2: float|None，默认 None，单位 N·m
  - Fs: float，默认 0.0
  - Fd: float，默认 0.0
  - Va: float，默认 0.01
  - armature: float，部分预设提供
- 方法
  - compute(control_action, joint_pos, joint_vel) -> ArticulationActions
- 使用示例（伪代码）
  - 在 ArticulationCfg.actuators 中配置 UnitreeActuatorCfg_Go2HV 等预设
  - 在仿真循环中传入 control_action、joint_pos、joint_vel 获取 applied_effort

章节来源
- [unitree_actuators.py:91-119](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L91-L119)
- [unitree_actuators.py:121-236](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L121-L236)
- [unitree_actuators.py:44-73](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L44-L73)

### 观测空间（locomotion）
- gait_phase(env, period) -> torch.Tensor
- 使用示例（伪代码）
  - 在 ObservationsCfg.PolicyCfg 中添加 ObsTerm(func=gait_phase, params={"period": T})

章节来源
- [observations.py（locomotion）:10-19](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L10-L19)

### 奖励函数（locomotion）
- 常用项
  - energy(env, asset_cfg)
  - stand_still(env, command_name, asset_cfg)
  - orientation_l2(env, desired_gravity, asset_cfg)
  - upward(env, asset_cfg)
  - joint_position_penalty(env, asset_cfg, stand_still_scale, velocity_threshold)
  - feet_stumble(env, sensor_cfg)
  - feet_height_body(env, command_name, asset_cfg, target_height, tanh_mult)
  - foot_clearance_reward(env, asset_cfg, target_height, std, tanh_mult)
  - feet_too_near(env, threshold, asset_cfg)
  - feet_contact_without_cmd(env, sensor_cfg, command_name)
  - air_time_variance_penalty(env, sensor_cfg)
  - feet_gait(env, period, offset, sensor_cfg, threshold, command_name)
  - joint_mirror(env, asset_cfg, mirror_joints)
- 使用示例（伪代码）
  - 在 RewardsCfg 中通过 RewTerm(func=..., weight=..., params={...}) 添加

章节来源
- [rewards.py（locomotion）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)

### 课程函数（locomotion）
- lin_vel_cmd_levels(env, env_ids, reward_term_name)
- ang_vel_cmd_levels(env, env_ids, reward_term_name)
- 使用示例（伪代码）
  - 在 CurriculumCfg 中注册 CurrTerm(func=...)

章节来源
- [curriculums.py:11-61](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L11-L61)

### 算法配置（RSL-RL PPO）
- BasePPORunnerCfg
  - 关键超参：num_steps_per_env, max_iterations, save_interval, policy.hidden_dims, algorithm.learning_rate/gamma/clip_param/entropy_coef 等
- 使用示例（伪代码）
  - 在 gym.register 的 kwargs 中指定 rsl_rl_cfg_entry_point="...:BasePPORunnerCfg"

章节来源
- [rsl_rl_ppo_cfg.py:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [__init__.py（Go2）:3-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py#L3-L12)

### 模仿任务：MotionCommand 与配套 MDP
- MotionCommand/MotionCommandCfg
  - 关键属性：asset_name, motion_file, anchor_body_name, body_names, pose_range, velocity_range, joint_position_range, adaptive_* 系列
  - 关键方法：_update_command(), _resample_command(), _adaptive_sampling()
- 观测（mimic）
  - robot_anchor_ori_w, robot_anchor_lin_vel_w, robot_anchor_ang_vel_w
  - robot_body_pos_b, robot_body_ori_b
  - motion_anchor_pos_b, motion_anchor_ori_b
- 奖励（mimic）
  - motion_global_anchor_position_error_exp, motion_global_anchor_orientation_error_exp
  - motion_relative_body_position_error_exp, motion_relative_body_orientation_error_exp
  - motion_global_body_linear_velocity_error_exp, motion_global_body_angular_velocity_error_exp
  - feet_contact_time
- 终止（mimic）
  - bad_anchor_pos, bad_anchor_pos_z_only, bad_anchor_ori
  - bad_motion_body_pos, bad_motion_body_pos_z_only
- 事件（mimic）
  - randomize_joint_default_pos, randomize_rigid_body_com

章节来源
- [commands.py（mimic）:30-378](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L30-L378)
- [observations.py（mimic）:14-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L14-L84)
- [rewards.py（mimic）:20-83](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/rewards.py#L20-L83)
- [terminations.py（mimic）:22-63](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/terminations.py#L22-L63)
- [events.py（mimic）:15-94](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/events.py#L15-L94)

### 与 IsaacLab 的集成与扩展点
- 资产扩展
  - 新增机型：在 unitree.py 中定义新的 UnitreeArticulationCfg，并在 actuators 中引用 unitree_actuators 中的预设
- 执行器扩展
  - 继承 DelayedPDActuator 并重写 compute，实现新的扭矩-速度曲线或摩擦模型
- 观测/奖励/课程扩展
  - 在对应 mdp 文件中新增函数，并在环境配置的 ObservationsCfg/RewardsCfg/CurriculumCfg 中注册
- 环境注册
  - 在 robots/<name>/__init__.py 中通过 gym.register 暴露新环境 ID

章节来源
- [unitree.py:24-129](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L129)
- [unitree_actuators.py:11-73](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L11-L73)
- [velocity_env_cfg.py:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [__init__.py（Go2）:3-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/__init__.py#L3-L12)