# RSL-RL算法集成

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [train.py](file://scripts/rsl_rl/train.py)
- [play.py](file://scripts/rsl_rl/play.py)
- [cli_args.py](file://scripts/rsl_rl/cli_args.py)
- [rsl_rl_ppo_cfg.py（移动）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)
- [rsl_rl_ppo_cfg.py（模仿）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py)
- [velocity_env_cfg.py（G1 29dof）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [velocity_env_cfg.py（Go2）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [tracking_env_cfg.py（G1 29dof 舞蹈）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py)
- [rewards.py（移动）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py)
- [observations.py（移动）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py)
- [curriculums.py（移动）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py)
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
本文件系统性介绍 Unitree RL Lab 中 RSL-RL 算法集成的工作原理，重点覆盖：
- PPO 算法的配置选项、网络结构与训练超参数设置
- OnPolicyRunner、策略网络与价值网络的架构配置方法
- 不同机器人任务（速度跟踪、动作模仿）的 PPO 参数调优示例
- 分布式训练的配置与实现细节
- 算法选择指南与性能优化建议
- 面向初学者的算法基础概念与面向高级用户的自定义集成方法

## 项目结构
本项目基于 IsaacLab 构建，提供多种 Unitree 机器人的强化学习环境，并通过 scripts/rsl_rl 下的脚本完成训练与推理。关键目录与职责如下：
- scripts/rsl_rl：训练与推理入口、命令行参数解析、RSL-RL 配置加载与更新
- source/unitree_rl_lab/unitree_rl_lab/tasks：按任务划分的环境配置与 MDP 定义（观察、奖励、终止、事件、课程学习等）
- source/unitree_rl_lab/unitree_rl_lab/assets：机器人模型与执行器配置
- deploy：部署到真实或仿真平台（Mujoco/ONNXRuntime）的相关代码

```mermaid
graph TB
subgraph "训练与推理入口"
A["scripts/rsl_rl/train.py"]
B["scripts/rsl_rl/play.py"]
C["scripts/rsl_rl/cli_args.py"]
end
subgraph "环境与MDP配置"
D["tasks/locomotion/.../velocity_env_cfg.py"]
E["tasks/mimic/.../tracking_env_cfg.py"]
F["tasks/locomotion/mdp/rewards.py"]
G["tasks/locomotion/mdp/observations.py"]
H["tasks/locomotion/mdp/curriculums.py"]
end
subgraph "算法配置"
I["tasks/locomotion/agents/rsl_rl_ppo_cfg.py"]
J["tasks/mimic/agents/rsl_rl_ppo_cfg.py"]
end
A --> C
A --> D
A --> I
B --> C
B --> D
B --> I
D --> F
D --> G
D --> H
E --> F
E --> G
```

图表来源 
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-153](file://scripts/rsl_rl/play.py#L67-L153)
- [cli_args.py:42-98](file://scripts/rsl_rl/cli_args.py#L42-L98)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [tracking_env_cfg.py（G1 29dof 舞蹈）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

章节来源
- [README.md:1-151](file://README.md#L1-L151)

## 核心组件
- 训练入口 train.py：负责初始化仿真应用、加载任务与环境配置、解析并更新 RSL-RL 配置、创建 OnPolicyRunner、执行 learn() 训练流程，支持视频录制与分布式训练
- 推理入口 play.py：加载已训练检查点、导出策略为 ONNX/JIT、在仿真环境中运行推理并可录制视频
- 命令行参数 cli_args.py：统一添加 RSL-RL 相关参数（实验名、日志、恢复路径等），并提供配置解析与更新逻辑
- 算法配置 rsl_rl_ppo_cfg.py：定义 BasePPORunnerCfg，包含 PPO 算法超参数（学习率、裁剪系数、KL目标、折扣因子等）与 Actor-Critic 网络结构（隐藏层维度、激活函数、初始噪声标准差）
- 环境配置 velocity_env_cfg.py / tracking_env_cfg.py：定义场景、传感器、命令、观察、动作、奖励、终止、事件与课程学习等；区分训练与推理模式（PlayEnvCfg）

章节来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-153](file://scripts/rsl_rl/play.py#L67-L153)
- [cli_args.py:42-98](file://scripts/rsl_rl/cli_args.py#L42-L98)
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [tracking_env_cfg.py（G1 29dof 舞蹈）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)

## 架构总览
下图展示从命令行到训练/推理的关键调用链与数据流，包括环境包装、OnPolicyRunner 实例化、策略网络与价值网络的使用以及检查点加载与导出。

```mermaid
sequenceDiagram
participant CLI as "命令行参数"
participant Train as "train.py"
participant Env as "IsaacLab环境"
participant Wrap as "RslRlVecEnvWrapper"
participant Runner as "OnPolicyRunner"
participant Alg as "PPO算法(Actor-Critic)"
participant Play as "play.py"
CLI->>Train : 解析参数(--task, --num_envs, --distributed, --seed...)
Train->>Train : 加载env_cfg与agent_cfg(Hydra注册表)
Train->>Train : 更新agent_cfg(覆盖CLI参数)
Train->>Env : gym.make(task, cfg=env_cfg)
Train->>Wrap : 包装为RslRlVecEnvWrapper
Train->>Runner : 实例化OnPolicyRunner(env, agent_cfg.to_dict())
Runner->>Alg : 初始化策略网络(Actor)与价值网络(Critic)
Runner->>Runner : learn(max_iterations)
Note over Runner,Alg : 采样轨迹、计算优势、更新策略与价值网络
CLI->>Play : 解析参数(--checkpoint/--use_pretrained_checkpoint)
Play->>Play : 获取resume_path与log_dir
Play->>Runner : 实例化并load(resume_path)
Play->>Runner : get_inference_policy(device)
Play->>Play : export_policy_as_jit/onnx
Play->>Env : 循环推理step(actions)
```

图表来源 
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-153](file://scripts/rsl_rl/play.py#L67-L153)
- [cli_args.py:42-98](file://scripts/rsl_rl/cli_args.py#L42-L98)

## 详细组件分析

### PPO 算法配置与网络结构
- 运行器配置 BasePPORunnerCfg：
  - num_steps_per_env：每环境步数
  - max_iterations：最大训练迭代次数
  - save_interval：保存间隔
  - policy：Actor-Critic 网络结构（隐藏层维度、激活函数、初始噪声标准差）
  - algorithm：PPO 超参数（裁剪系数、KL目标、学习率调度、折扣因子、优势估计参数等）
- 移动任务与模仿任务的默认配置略有差异（如 entropy_coef、max_iterations）

```mermaid
classDiagram
class BasePPORunnerCfg {
+int num_steps_per_env
+int max_iterations
+int save_interval
+policy : RslRlPpoActorCriticCfg
+algorithm : RslRlPpoAlgorithmCfg
}
class RslRlPpoActorCriticCfg {
+float init_noise_std
+int[] actor_hidden_dims
+int[] critic_hidden_dims
+string activation
}
class RslRlPpoAlgorithmCfg {
+float value_loss_coef
+bool use_clipped_value_loss
+float clip_param
+float entropy_coef
+int num_learning_epochs
+int num_mini_batches
+float learning_rate
+string schedule
+float gamma
+float lam
+float desired_kl
+float max_grad_norm
}
BasePPORunnerCfg --> RslRlPpoActorCriticCfg : "使用"
BasePPORunnerCfg --> RslRlPpoAlgorithmCfg : "使用"
```

图表来源 
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

章节来源
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

### 环境配置与MDP设计（以速度跟踪为例）
- 场景与传感器：地形生成器、接触传感器、高度扫描仪、光照
- 命令系统：UniformLevelVelocityCommandCfg（线速度与角速度范围与限制）
- 观察组：
  - Policy：基座角速度、投影重力、速度命令、相对关节位置/速度、上一动作（可加噪声、历史长度、拼接）
  - Critic：额外包含基座线速度、关节力矩等特权信息
- 动作：JointPositionAction（带缩放与默认偏移）
- 奖励项：速度跟踪、姿态保持、能耗、关节限位、足端滑动与离地高度、步态对齐、非期望接触惩罚等
- 终止条件：超时、基座过低、不良姿态
- 课程学习：地形难度与速度命令范围渐进提升

```mermaid
flowchart TD
Start(["环境初始化"]) --> Scene["配置场景与传感器"]
Scene --> Commands["配置速度命令范围"]
Commands --> Observations["构造Policy/Critic观察"]
Observations --> Actions["定义关节位置动作"]
Actions --> Rewards["组合奖励项(跟踪/能耗/步态/约束)"]
Rewards --> Terminations["定义终止条件"]
Terminations --> Curriculum["启用课程学习(地形/速度)"]
Curriculum --> End(["就绪"])
```

图表来源 
- [velocity_env_cfg.py（G1 29dof）:40-177](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L40-L177)
- [velocity_env_cfg.py（Go2）:68-202](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L202)
- [rewards.py（移动）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)
- [curriculums.py（移动）:11-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L11-L62)

章节来源
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [rewards.py（移动）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)
- [curriculums.py（移动）:11-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L11-L62)

### 动作模仿任务（舞蹈）配置要点
- 命令系统：MotionCommandCfg，指定运动轨迹文件、锚点体、位姿/速度范围、关节位置范围
- 观察组：Policy 包含运动命令、锚点方向、基座角速度、相对关节状态、上一动作；Privileged 包含锚点位置/方向、各体位姿/速度、基座速度、关节状态与动作
- 奖励项：锚点位置/方向误差、各体相对位置/方向误差、速度误差、接触时间、非期望接触惩罚
- 终止条件：锚点位置/方向越界、末端位置越界

```mermaid
flowchart TD
Start(["模仿任务初始化"]) --> MotionCmd["配置MotionCommandCfg(轨迹/锚点/范围)"]
MotionCmd --> ObsPolicy["Policy观察(命令/锚点/关节/上一动作)"]
MotionCmd --> ObsPriv["Privileged观察(锚点/体位姿/速度/关节/动作)"]
ObsPolicy --> Rewards["误差类奖励(位置/方向/速度)"]
ObsPriv --> Rewards
Rewards --> Terminations["锚点/末端越界终止"]
Terminations --> End(["就绪"])
```

图表来源 
- [tracking_env_cfg.py（G1 29dof 舞蹈）:84-170](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L84-L170)
- [tracking_env_cfg.py（G1 29dof 舞蹈）:219-305](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L219-L305)

章节来源
- [tracking_env_cfg.py（G1 29dof 舞蹈）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)

### 训练与推理流程（OnPolicyRunner）
- 训练流程：
  - 通过 Hydra 加载 env_cfg 与 agent_cfg
  - 根据 CLI 覆盖 seed、device、num_envs、max_iterations
  - 若启用 distributed，设置多 GPU/节点设备与随机种子多样性
  - 创建环境并包装为 RslRlVecEnvWrapper
  - 实例化 OnPolicyRunner，记录 Git 信息，加载检查点（如需）
  - 保存环境与代理配置到日志目录，导出部署配置
  - 调用 runner.learn() 开始训练
- 推理流程：
  - 解析任务与 agent_cfg，确定 resume_path（本地或预训练）
  - 创建环境并包装，实例化 OnPolicyRunner/DistillationRunner
  - 加载检查点，获取推理策略，导出为 ONNX/JIT
  - 进入推理循环，支持实时模式与视频录制

```mermaid
sequenceDiagram
participant T as "train.py"
participant H as "Hydra配置加载"
participant E as "gym.make()"
participant W as "RslRlVecEnvWrapper"
participant R as "OnPolicyRunner"
participant L as "runner.learn()"
T->>H : 加载env_cfg与agent_cfg
T->>T : 更新agent_cfg(覆盖CLI)
T->>E : 创建环境
T->>W : 包装环境
T->>R : 实例化Runner
R->>L : 开始训练
```

图表来源 
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-153](file://scripts/rsl_rl/play.py#L67-L153)

章节来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-153](file://scripts/rsl_rl/play.py#L67-L153)

### 分布式训练配置与实现细节
- 触发方式：--distributed 参数
- 设备与种子：将 env_cfg.sim.device 与 agent_cfg.device 设置为 cuda:{local_rank}，并根据 local_rank 调整 seed 以保证多样性
- 版本检查：当启用分布式时，要求 rsl-rl-lib 版本不低于指定最低版本（脚本内自动提示安装）
- 注意：分布式训练需确保多进程/多节点通信与资源分配正确

章节来源
- [train.py:71-84](file://scripts/rsl_rl/train.py#L71-L84)
- [train.py:135-143](file://scripts/rsl_rl/train.py#L135-L143)

### 参数调优方法与示例
- 移动任务（速度跟踪）：
  - 提高跟踪精度：增大 track_lin_vel_xy / track_ang_vel_z 权重，适当降低 action_rate_l2 权重
  - 增强鲁棒性：增加噪声强度（观察项 noise）、引入推搡事件（push_robot）、启用课程学习（terrain_levels、lin_vel_cmd_levels）
  - 稳定训练：调整 clip_param、desired_kl、learning_rate 与 schedule（adaptive）
- 模仿任务（舞蹈）：
  - 提高轨迹跟随：增大 motion_* 误差项权重，调整 std 控制敏感度
  - 减少抖动：增大 action_rate_l2 与 joint_torques_l2 权重，限制关节加速度
  - 避免异常姿态：严格设定终止阈值（anchor_pos/ori、ee_body_pos）

章节来源
- [velocity_env_cfg.py（G1 29dof）:238-337](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L238-L337)
- [velocity_env_cfg.py（Go2）:269-343](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L269-L343)
- [tracking_env_cfg.py（G1 29dof 舞蹈）:219-305](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L219-L305)
- [curriculums.py（移动）:11-62](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/curriculums.py#L11-L62)

### 初学者入门：算法基础概念
- PPO（近端策略优化）：通过裁剪损失与 KL 约束进行策略更新，保证训练稳定性
- Actor-Critic：Actor 输出动作分布，Critic 评估状态价值，二者联合优化
- 优势估计：常用 GAE（广义优势估计），由 gamma 与 lam 控制偏差-方差权衡
- 经验回放与批次：num_steps_per_env、num_learning_epochs、num_mini_batches 决定采样与更新节奏
- 探索与利用：init_noise_std 控制初始探索强度，entropy_coef 鼓励探索

章节来源
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

### 高级用户：自定义算法集成
- 扩展 Runner：在 play.py 中支持 DistillationRunner，可按需新增其他 Runner 类型
- 自定义 Agent 配置：继承 BasePPORunnerCfg，修改 policy 与 algorithm 字段
- 自定义环境：在 tasks 下新建环境配置，定义观察、动作、奖励、终止与事件，并在 Hydra 注册表中注册 entry_point
- 导出部署：使用 export_policy_as_jit/onnx 导出策略，便于跨平台部署

章节来源
- [play.py:119-153](file://scripts/rsl_rl/play.py#L119-L153)
- [rsl_rl_ppo_cfg.py（移动）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（模仿）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

## 依赖关系分析
- 训练与推理脚本依赖 isaaclab_tasks 与 unitree_rl_lab.tasks 注册的任务与环境
- 算法配置依赖 isaaclab_rl.rsl_rl 提供的 RslRlOnPolicyRunnerCfg、RslRlPpoActorCriticCfg、RslRlPpoAlgorithmCfg
- 环境配置依赖 isaaclab.managers 与 isaaclab.sensors 等模块定义观察、奖励、终止与事件

```mermaid
graph LR
Train["train.py"] --> Tasks["isaaclab_tasks"]
Train --> UnitreeTasks["unitree_rl_lab.tasks"]
Train --> RslRlCfg["isaaclab_rl.rsl_rl"]
Play["play.py"] --> RslRlCfg
EnvCfg["velocity_env_cfg.py / tracking_env_cfg.py"] --> Managers["isaaclab.managers"]
EnvCfg --> Sensors["isaaclab.sensors"]
```

图表来源 
- [train.py:95-111](file://scripts/rsl_rl/train.py#L95-L111)
- [play.py:53-64](file://scripts/rsl_rl/play.py#L53-L64)
- [velocity_env_cfg.py（G1 29dof）:1-23](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L23)
- [tracking_env_cfg.py（G1 29dof 舞蹈）:1-27](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L27)

章节来源
- [train.py:95-111](file://scripts/rsl_rl/train.py#L95-L111)
- [play.py:53-64](file://scripts/rsl_rl/play.py#L53-L64)

## 性能考虑
- 并行环境数量：scene.num_envs 越大，GPU 利用率越高，但显存占用也更高；Play 模式通常减小为 32 或更少
- 物理与渲染：decimation 与 sim.render_interval 影响仿真步长与渲染频率；dt 越小越精确但更慢
- 传感器更新：contact_forces 与 height_scanner 的 update_period 应与物理步长匹配
- 训练超参：num_steps_per_env、num_learning_epochs、num_mini_batches 影响样本效率与收敛速度
- 分布式训练：合理设置 local_rank 与 seed，避免冲突与退化

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 版本不兼容：启用分布式时需满足 rsl-rl-lib 最低版本要求，脚本会提示安装命令
- 检查点加载失败：确认 resume_path 与 load_run/load_checkpoint 配置正确；play.py 支持 use_pretrained_checkpoint
- 观察/奖励维度不一致：检查 ObservationsCfg 与 RewardsCfg 中的 term 名称与参数是否匹配
- 课程学习未生效：确认 curriculum 配置与 terrain_generator.curriculum 开关一致
- 视频录制无输出：确保 --video 开启且 video_folder 有写入权限

章节来源
- [train.py:71-84](file://scripts/rsl_rl/train.py#L71-L84)
- [play.py:83-92](file://scripts/rsl_rl/play.py#L83-L92)
- [velocity_env_cfg.py（G1 29dof）:390-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L390-L396)

## 结论
Unitree RL Lab 通过清晰的模块化设计与标准化的 RSL-RL 集成，提供了从环境配置、MDP 设计到训练/推理的一体化解决方案。PPO 算法配置灵活，网络结构与超参数可调，配合课程学习与分布式训练，能够高效支撑多种机器人任务。初学者可从基础概念入手逐步掌握，高级用户可通过扩展 Runner 与自定义环境实现算法集成与定制。

[本节为总结，不直接分析具体文件]

## 附录
- 快速启动训练与推理命令参考 README.md
- 部署到 Mujoco/ONNXRuntime 的流程参见 README.md 的 Deploy 部分

章节来源
- [README.md:66-86](file://README.md#L66-L86)
- [README.md:88-141](file://README.md#L88-L141)