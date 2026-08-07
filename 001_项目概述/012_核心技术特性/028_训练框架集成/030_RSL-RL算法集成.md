# RSL-RL算法集成

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [train.py](file://scripts/rsl_rl/train.py)
- [play.py](file://scripts/rsl_rl/play.py)
- [cli_args.py](file://scripts/rsl_rl/cli_args.py)
- [rsl_rl_ppo_cfg.py（ locomotion）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)
- [rsl_rl_ppo_cfg.py（ mimic）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py)
- [velocity_env_cfg.py（Go2）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [velocity_env_cfg.py（G1 29dof）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [tracking_env_cfg.py（mimic G1 29dof）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py)
- [parser_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py)
- [__init__.py（locomotion mdp）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/__init__.py)
- [__init__.py（mimic mdp）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/__init__.py)
- [extension.toml](file://source/unitree_rl_lab/config/extension.toml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与调优建议](#性能与调优建议)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置示例与参数说明](#附录配置示例与参数说明)

## 简介
本文件为 Unitree RL Lab 中 RSL-RL 算法集成的权威文档，面向 IsaacLab 环境下的强化学习训练与推理。内容涵盖：
- RSL-RL 框架与 IsaacLab 的集成方式
- PPO 算法的配置项（网络结构、学习率调度、批量大小等）
- 分布式训练的参数与通信机制
- 扩展与自定义算法配置的方法
- 性能调优最佳实践与常见问题解决方案
- 具体配置示例与参数说明

本项目基于 IsaacLab 构建，提供 Go2、H1、G1-29dof 等机器人的速度跟踪与动作模仿任务，并通过 RSL-RL 的 OnPolicyRunner 进行策略训练与部署。

## 项目结构
仓库采用“任务+环境+算法”分层组织：
- scripts/rsl_rl：训练与推理入口脚本、CLI 参数解析
- source/unitree_rl_lab/unitree_rl_lab/tasks：按任务域划分（locomotion、mimic），每个任务包含 MDP 定义、机器人环境配置、以及 RSL-RL 的 PPO 配置
- source/unitree_rl_lab/unitree_rl_lab/utils：工具函数（如配置解析）
- deploy：部署相关代码（C++/ONNX 运行时等）
- docker：容器化支持
- README：安装、使用与部署说明

```mermaid
graph TB
A["scripts/rsl_rl/train.py"] --> B["isaaclab_tasks + unitree_rl_lab.tasks"]
A --> C["RSL-RL OnPolicyRunner"]
A --> D["IsaacLab 环境实例"]
E["scripts/rsl_rl/play.py"] --> F["加载已训练检查点"]
E --> D
B --> G["locomotion/mimic 环境配置"]
G --> H["MDP: 观测/奖励/终止/事件/命令"]
G --> I["RSL-RL PPO 配置"]
```

图表来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [tracking_env_cfg.py（mimic G1 29dof）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)

章节来源
- [README.md:1-151](file://README.md#L1-L151)
- [train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)

## 核心组件
- 训练入口 train.py：负责解析 CLI、初始化 IsaacSim、构造环境、包装为 RslRlVecEnvWrapper、创建 OnPolicyRunner 并执行 learn()
- 推理入口 play.py：解析环境与算法配置、加载检查点、导出 ONNX/JIT 策略、执行推理循环
- CLI 参数 cli_args.py：统一添加 RSL-RL 相关参数（实验名、日志器、恢复路径等），并提供 parse/update 方法
- PPO 配置 rsl_rl_ppo_cfg.py：定义 BasePPORunnerCfg，包括步数、迭代次数、保存间隔、网络结构、PPO 超参
- 环境配置 velocity_env_cfg.py / tracking_env_cfg.py：定义场景、传感器、观测组、动作、命令、奖励、终止、事件、课程表等
- 配置解析 parser_cfg.py：用于 play 流程中加载环境配置并覆盖设备、num_envs、fabric 开关等

章节来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)
- [cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [rsl_rl_ppo_cfg.py（ locomotion）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（ mimic）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unittree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [tracking_env_cfg.py（mimic G1 29dof）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)
- [parser_cfg.py:5-47](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py#L5-L47)

## 架构总览
下图展示训练与推理的整体流程，以及 RSL-RL、IsaacLab、Unitree 任务配置之间的交互。

```mermaid
sequenceDiagram
participant User as "用户"
participant Train as "train.py"
participant Env as "IsaacLab 环境"
participant Wrapper as "RslRlVecEnvWrapper"
participant Runner as "OnPolicyRunner(RSL-RL)"
participant Log as "日志/导出"
User->>Train : 指定 --task, --num_envs, --distributed 等
Train->>Train : 解析CLI与Hydra配置
Train->>Env : gym.make(task, cfg=env_cfg)
Train->>Wrapper : 包装环境(clip_actions)
Train->>Runner : 创建并传入 agent_cfg.to_dict()
Runner->>Runner : learn(max_iterations)
Runner-->>Log : 保存检查点/记录日志/导出部署配置
Train-->>User : 训练完成
```

图表来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)

章节来源
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)

## 详细组件分析

### RSL-RL 训练流程（train.py）
- 启动 IsaacSim AppLauncher
- 校验 RSL-RL 版本（分布式要求最低版本）
- 通过 hydra_task_config 加载 env_cfg 与 agent_cfg
- 根据 CLI 覆盖 num_envs、max_iterations、device、seed
- 分布式模式设置 local_rank 与不同线程的 seed
- 构造环境、可选视频录制、包装为 RslRlVecEnvWrapper
- 创建 OnPolicyRunner，加载检查点（resume/distillation）
- dump 配置到 logs，复制环境配置文件，导出部署配置
- 调用 runner.learn() 开始训练

```mermaid
flowchart TD
Start(["启动"]) --> Parse["解析CLI与Hydra配置"]
Parse --> CheckVer{"是否启用分布式?"}
CheckVer --> |是| SetDist["设置local_rank/device/seed"]
CheckVer --> |否| SkipDist["保持默认设备与seed"]
SetDist --> MakeEnv["gym.make(task, cfg=env_cfg)"]
SkipDist --> MakeEnv
MakeEnv --> Wrap["RslRlVecEnvWrapper(clip_actions)"]
Wrap --> Runner["OnPolicyRunner(env, agent_cfg)"]
Runner --> LoadCKPT{"是否resume或蒸馏?"}
LoadCKPT --> |是| Load["加载检查点"]
LoadCKPT --> |否| SkipLoad["跳过加载"]
Load --> Learn["runner.learn()"]
SkipLoad --> Learn
Learn --> Export["导出部署配置/保存日志"]
Export --> End(["结束"])
```

图表来源
- [train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)

章节来源
- [train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)

### 推理流程（play.py）
- 解析环境与算法配置（parse_env_cfg + parse_rsl_rl_cfg）
- 确定检查点路径（本地/预训练）
- 构造环境并包装为 RslRlVecEnvWrapper
- 创建 OnPolicyRunner/DistillationRunner，加载检查点
- 获取推理策略与归一化器，导出 policy.pt/onnx
- 推理循环：policy(obs) -> env.step(actions)，支持实时回放

```mermaid
sequenceDiagram
participant User as "用户"
participant Play as "play.py"
participant Env as "IsaacLab 环境"
participant Runner as "OnPolicyRunner/DistillationRunner"
participant Export as "导出ONNX/JIT"
User->>Play : 指定 --task, --checkpoint/--use_pretrained_checkpoint
Play->>Play : 解析env_cfg与agent_cfg
Play->>Env : gym.make(task, cfg=env_cfg)
Play->>Runner : 创建并load(resume_path)
Runner->>Export : 导出policy.pt/onnx
loop 推理
Play->>Runner : policy(obs)
Runner-->>Play : actions
Play->>Env : step(actions)
Env-->>Play : obs, reward, done, info
end
```

图表来源
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)

章节来源
- [play.py:67-182](file://scripts/rsl_rl/play.py#L67-L182)

### PPO 算法配置（BasePPORunnerCfg）
- 训练规模：num_steps_per_env、max_iterations、save_interval
- 策略网络：actor/critic 隐藏层维度、激活函数、初始噪声标准差
- 算法超参：value_loss_coef、use_clipped_value_loss、clip_param、entropy_coef、num_learning_epochs、num_mini_batches、learning_rate、schedule、gamma、lam、desired_kl、max_grad_norm
- 经验归一化：empirical_normalization

注意：
- 批量大小由 num_steps_per_env × num_envs 决定；mini-batch 由 num_mini_batches 分割
- 学习率调度 schedule="adaptive"，结合 desired_kl 动态调整

章节来源
- [rsl_rl_ppo_cfg.py（ locomotion）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（ mimic）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)

### 环境配置（以 Go2/G1 29dof 为例）
- 场景与地形：TerrainImporterCfg、材质、光照
- 传感器：高度扫描 RayCaster、接触力 ContactSensor
- 观测组：policy/critic 两类观测，含角速度、投影重力、指令、关节相对位置/速度、上一动作等
- 动作：JointPositionAction（带缩放与偏移）
- 命令：UniformLevelVelocityCommandCfg（线速度/角速度范围与限制）
- 奖励：跟踪误差、能量、关节约束、脚部滑移、非期望接触等
- 终止：超时、基座接触、姿态异常、高度过低等
- 事件：物理属性随机化、质量扰动、重置、区间扰动
- 课程表：地形难度与速度等级渐进

章节来源
- [velocity_env_cfg.py（Go2）:68-113](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L113)
- [velocity_env_cfg.py（Go2）:188-203](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L188-L203)
- [velocity_env_cfg.py（Go2）:215-266](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L215-L266)
- [velocity_env_cfg.py（Go2）:269-344](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L269-L344)
- [velocity_env_cfg.py（Go2）:347-356](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L347-L356)
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [velocity_env_cfg.py（G1 29dof）:40-85](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L40-L85)
- [velocity_env_cfg.py（G1 29dof）:160-176](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L160-L176)
- [velocity_env_cfg.py（G1 29dof）:189-235](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L189-L235)
- [velocity_env_cfg.py（G1 29dof）:238-338](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L238-L338)
- [velocity_env_cfg.py（G1 29dof）:341-347](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L341-L347)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)

### 模仿任务（mimic）配置要点
- 命令：MotionCommandCfg，读取 npz 轨迹，锚点体选择与位姿/速度范围
- 观测：policy 与 privileged（critic）两组，包含运动指令、锚点位姿/朝向、本体状态、关节状态等
- 奖励：跟踪误差（全局/相对）、加速度/扭矩/动作平滑、关节限位、非期望接触
- 终止：超时、锚点位置/朝向越界、末端位置越界

章节来源
- [tracking_env_cfg.py（mimic G1 29dof）:83-122](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L83-L122)
- [tracking_env_cfg.py（mimic G1 29dof）:134-171](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L134-L171)
- [tracking_env_cfg.py（mimic G1 29dof）:219-277](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L219-L277)
- [tracking_env_cfg.py（mimic G1 29dof）:280-305](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L280-L305)
- [tracking_env_cfg.py（mimic G1 29dof）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)

### 配置解析与覆盖（parser_cfg.py）
- 从注册表加载 env_cfg
- 强制要求配置为类而非字典
- 覆盖 sim.device、sim.use_fabric、scene.num_envs

章节来源
- [parser_cfg.py:5-47](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py#L5-L47)

### 分布式训练配置与通信机制
- 通过 --distributed 启用多 GPU/节点训练
- 设置 device 为 cuda:{local_rank}，并为不同线程设置不同 seed
- 训练脚本对 RSL-RL 版本有最低要求（分布式需满足特定版本）
- 通信机制由 RSL-RL 内部实现（例如基于 torch.distributed 或 Ray），本仓库通过命令行参数与 runner 初始化间接启用

章节来源
- [train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [train.py:136-143](file://scripts/rsl_rl/train.py#L136-L143)

### 扩展与自定义算法配置
- 新增任务：在 tasks/<domain>/robots/<robot>/<task>_env_cfg.py 中定义环境配置类，并在 __post_init__ 中设置 decimation、episode_length_s、sim.dt 等
- 新增算法配置：在 agents/rsl_rl_ppo_cfg.py 中继承 BasePPORunnerCfg 并覆盖所需超参
- 修改 MDP：在 mdp 子模块中扩展 observations/rewards/terminations/events/commands
- 注册新任务：确保 extension.toml 与 isaaclab_tasks 注册表能识别新的 entry_point_key（如 rsl_rl_cfg_entry_point、env_cfg_entry_point、play_env_cfg_entry_point）

章节来源
- [velocity_env_cfg.py（Go2）:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [velocity_env_cfg.py（G1 29dof）:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [tracking_env_cfg.py（mimic G1 29dof）:313-345](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L313-L345)
- [extension.toml:17-23](file://source/unitree_rl_lab/config/extension.toml#L17-L23)

## 依赖关系分析
- 运行期依赖：IsaacLab、isaaclab_tasks、isaaclab_rl、rsl-rl-lib
- 插件式注册：通过 isaaclab_tasks.utils.parse_cfg.load_cfg_from_registry 加载 env_cfg 与 agent_cfg
- 训练/推理入口均依赖 AppLauncher 启动仿真应用

```mermaid
graph LR
Train["train.py"] --> RL["RSL-RL OnPolicyRunner"]
Train --> EnvCfg["isaaclab_tasks.envs.*"]
Train --> TaskCfg["unitree_rl_lab.tasks.*"]
Play["play.py"] --> RL
Play --> EnvCfg
TaskCfg --> MDP["locomotion/mimic mdp"]
TaskCfg --> AgentCfg["rsl_rl_ppo_cfg.py"]
```

图表来源
- [train.py:95-111](file://scripts/rsl_rl/train.py#L95-L111)
- [play.py:53-64](file://scripts/rsl_rl/play.py#L53-L64)
- [__init__.py（locomotion mdp）:1-8](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/__init__.py#L1-L8)
- [__init__.py（mimic mdp）:1-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/__init__.py#L1-L12)

章节来源
- [extension.toml:17-23](file://source/unitree_rl_lab/config/extension.toml#L17-L23)
- [train.py:95-111](file://scripts/rsl_rl/train.py#L95-L111)
- [play.py:53-64](file://scripts/rsl_rl/play.py#L53-L64)

## 性能与调优建议
- 并行与环境数量
  - 增大 num_envs 可提升采样效率，但需保证显存充足
  - num_steps_per_env × num_envs 决定每次更新的样本量
- 网络结构
  - actor/critic 隐藏层维度过大可能导致过拟合或训练不稳定，建议从 [512,256,128] 起步
- 学习率与调度
  - schedule="adaptive" 配合 desired_kl 自动调节，若 KL 发散可降低 learning_rate 或增大 clip_param
- 批量与 epoch
  - num_mini_batches 越大，单次更新更稳定但内存占用更高
  - num_learning_epochs 不宜过大，避免过拟合
- 奖励权重
  - 合理平衡跟踪误差与能耗/平滑/约束惩罚，避免主导项掩盖关键行为
- 观测噪声与历史长度
  - 适度增加噪声增强鲁棒性；history_length 影响时序建模能力与输入维度
- 仿真步长与渲染间隔
  - sim.dt 与 decimation 影响稳定性与帧率，需与传感器更新周期匹配

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 分布式版本不匹配
  - 现象：提示需要安装特定版本的 rsl-rl-lib
  - 解决：按脚本提示安装正确版本
- 检查点加载失败
  - 现象：无法找到 resume_path 或 load_checkpoint
  - 解决：确认 --load_run 与 --checkpoint 路径，或使用 --use_pretrained_checkpoint
- Fabric 与 USD 读写
  - 现象：调试时看不到 USD 变化
  - 解决：play 时使用 --disable_fabric 禁用 fabric，改用 USD I/O（较慢）
- 视频录制无输出
  - 现象：未生成视频
  - 解决：确保 --video 开启且 video_folder 存在，检查 step_trigger 逻辑
- 任务未注册
  - 现象：找不到 task_name 对应的 env_cfg/agent_cfg
  - 解决：确认 extension.toml 与 isaaclab_tasks 注册表，确保 entry_point_key 正确

章节来源
- [train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [play.py:83-92](file://scripts/rsl_rl/play.py#L83-L92)
- [play.py:23-26](file://scripts/rsl_rl/play.py#L23-L26)
- [play.py:103-112](file://scripts/rsl_rl/play.py#L103-L112)

## 结论
Unitree RL Lab 将 IsaacLab 的环境管理能力与 RSL-RL 的高效策略优化相结合，提供了开箱即用的速度跟踪与动作模仿任务。通过清晰的配置结构与模块化设计，用户可以快速扩展新任务、定制算法超参与环境细节，并利用分布式训练加速收敛。遵循本文的调优建议与故障排查步骤，可在仿真与部署阶段获得稳定高效的训练体验。

[本节为总结，不直接分析具体文件]

## 附录：配置示例与参数说明
- 训练命令示例
  - python scripts/rsl_rl/train.py --headless --task Unitree-G1-29dof-Velocity --num_envs 4096 --max_iterations 50000 --seed 0 --distributed
- 推理命令示例
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --checkpoint logs/rsl_rl/unitree-g1-29dof-velocity/.../policy.pth --video
- 关键 CLI 参数
  - --task：任务名称（需已在注册表中注册）
  - --num_envs：环境数量
  - --max_iterations：最大训练迭代次数
  - --seed：随机种子（-1 表示随机采样）
  - --distributed：启用分布式训练
  - --video/--video_length/--video_interval：训练/推理视频录制
  - --resume/--load_run/--checkpoint：恢复训练或加载检查点
  - --logger/--log_project_name：日志器与项目名（wandb/neptune）
  - --disable_fabric：禁用 fabric，使用 USD I/O（调试用）
- PPO 超参参考
  - num_steps_per_env：每环境步数（默认 24）
  - max_iterations：最大迭代（默认 50000/30000）
  - save_interval：保存间隔（默认 100/500）
  - policy.actor_hidden_dims/critic_hidden_dims：网络结构（默认 [512,256,128]）
  - algorithm.learning_rate：学习率（默认 1e-3）
  - algorithm.schedule：学习率调度（默认 adaptive）
  - algorithm.num_mini_batches：小批数量（默认 4）
  - algorithm.num_learning_epochs：学习轮次（默认 5）
  - algorithm.clip_param/entropy_coef/value_loss_coef：PPO 裁剪/熵/价值损失系数
  - algorithm.gamma/lam/desired_kl/max_grad_norm：折扣因子/GAE/KL目标/梯度裁剪

章节来源
- [README.md:66-86](file://README.md#L66-L86)
- [cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [rsl_rl_ppo_cfg.py（ locomotion）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)
- [rsl_rl_ppo_cfg.py（ mimic）:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/agents/rsl_rl_ppo_cfg.py#L10-L37)