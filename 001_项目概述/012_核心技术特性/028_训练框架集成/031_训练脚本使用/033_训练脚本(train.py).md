# 训练脚本(train.py)

<cite>
**本文引用的文件**   
- [scripts/rsl_rl/train.py](file://scripts/rsl_rl/train.py)
- [scripts/rsl_rl/cli_args.py](file://scripts/rsl_rl/cli_args.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源建议](#性能与资源建议)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录：常用命令与参数速查](#附录常用命令与参数速查)

## 简介
本文件为 Unitree RL Lab 中训练脚本 train.py 的权威文档。该脚本基于 IsaacLab + RSL-RL，提供对 Unitree Go2、H1、G1-29dof 等机器人的强化学习训练入口，涵盖环境初始化、RSL-RL 集成、训练循环管理、分布式训练、视频录制、日志与配置保存、中断恢复等功能。

## 项目结构
与本脚本直接相关的代码组织如下：
- 训练入口与流程控制：scripts/rsl_rl/train.py
- RSL-RL CLI 参数扩展与覆盖：scripts/rsl_rl/cli_args.py
- PPO 算法默认超参（Runner 配置基类）：source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py
- 各机器人任务的环境配置：source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/*/velocity_env_cfg.py
- 部署配置导出工具：source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py
- 安装与快速使用示例：README.md

```mermaid
graph TB
A["train.py<br/>训练入口"] --> B["cli_args.py<br/>RSL-RL参数扩展"]
A --> C["AppLauncher<br/>IsaacSim应用启动"]
A --> D["OnPolicyRunner<br/>RSL-RL训练器"]
A --> E["gym.make(task)<br/>构建环境实例"]
E --> F["velocity_env_cfg.py<br/>Go2/H1/G1环境配置"]
A --> G["export_deploy_cfg.py<br/>导出deploy.yaml"]
A --> H["日志目录<br/>logs/rsl_rl/{experiment_name}/{timestamp}"]
```

图表来源 
- [scripts/rsl_rl/train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py:369-421](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py#L369-L421)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)
- [source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py:22-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L118)

章节来源
- [scripts/rsl_rl/train.py:1-215](file://scripts/rsl_rl/train.py#L1-L215)
- [README.md:66-86](file://README.md#L66-L86)

## 核心组件
- 命令行参数解析与合并
  - 基础参数：--task、--num_envs、--max_iterations、--seed、--distributed、--video、--video_length、--video_interval
  - RSL-RL 参数：通过 cli_args.add_rsl_rl_args(parser) 注入，如 --experiment_name、--run_name、--resume、--load_run、--checkpoint、--logger、--log_project_name
  - AppLauncher 参数：由 AppLauncher.add_app_launcher_args(parser) 注入，用于控制仿真后端（如 headless、设备选择等）
- 环境初始化
  - 使用 gym.make(task, cfg=env_cfg, render_mode=...) 创建环境；当启用视频时自动开启渲染模式
  - 多智能体环境会被转换为单智能体以适配 RSL-RL
- RSL-RL 集成
  - 通过 RslRlVecEnvWrapper 包装环境，支持动作裁剪等
  - OnPolicyRunner 负责策略学习与检查点加载/保存
- 分布式训练
  - 当 --distributed 启用时，按 local_rank 分配 GPU 设备，并为不同进程设置差异化随机种子
- 日志与配置保存
  - 日志根目录 logs/rsl_rl/{experiment_name}/，子目录为时间戳或 run_name
  - 保存 env.yaml、agent.yaml、deploy.yaml 以及环境配置文件副本
- 训练循环
  - runner.learn(num_learning_iterations=..., init_at_random_ep_len=True) 驱动训练
- 中断恢复
  - 支持 resume + load_run + checkpoint 组合从指定运行/检查点恢复

章节来源
- [scripts/rsl_rl/train.py:25-51](file://scripts/rsl_rl/train.py#L25-L51)
- [scripts/rsl_rl/train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)

## 架构总览
下图展示了 train.py 的关键执行流与模块交互：

```mermaid
sequenceDiagram
participant U as "用户"
participant T as "train.py"
participant AL as "AppLauncher"
participant GM as "gym.make"
participant WR as "RslRlVecEnvWrapper"
participant OR as "OnPolicyRunner"
participant FS as "文件系统(日志/配置)"
U->>T : 传入CLI参数
T->>AL : 初始化仿真应用(AppLauncher)
T->>GM : 创建环境(gym.make(task,cfg))
alt 启用视频
T->>GM : 设置render_mode="rgb_array"
T->>T : 包装RecordVideo
end
T->>WR : 包装环境(RslRlVecEnvWrapper)
T->>OR : 构造OnPolicyRunner(env, agent_cfg, log_dir)
T->>FS : 写入env.yaml/agent.yaml/deploy.yaml
T->>OR : runner.learn(max_iterations)
OR-->>T : 训练完成/保存检查点
T->>AL : 关闭仿真应用
```

图表来源 
- [scripts/rsl_rl/train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [scripts/rsl_rl/train.py:158-184](file://scripts/rsl_rl/train.py#L158-L184)
- [scripts/rsl_rl/train.py:194-204](file://scripts/rsl_rl/train.py#L194-L204)

## 详细组件分析

### 命令行参数与用法
- 通用参数
  - --task：任务名称，仅允许包含“Unitree”且不含“Isaac”的任务ID（由脚本在运行时扫描注册表生成）
  - --num_envs：仿真环境数量，覆盖环境配置中的 scene.num_envs
  - --max_iterations：最大训练迭代次数，覆盖 agent_cfg.max_iterations
  - --seed：随机种子；若设为 -1 则随机采样一个种子
  - --distributed：启用分布式训练（多GPU/多节点），需满足最低 RSL-RL 版本要求
  - --video：训练过程中录制视频
  - --video_length：每次录制的步数长度
  - --video_interval：每隔多少步录制一次视频
- RSL-RL 参数（由 cli_args.py 注入）
  - --experiment_name：实验文件夹名（默认由任务名派生）
  - --run_name：日志目录后缀
  - --resume：是否从检查点恢复
  - --load_run：恢复的运行目录名
  - --checkpoint：具体检查点文件名
  - --logger：记录器类型（wandb/tensorboard/neptune）
  - --log_project_name：wandb/neptune 的项目名
- AppLauncher 参数（由 AppLauncher.add_app_launcher_args 注入）
  - 常见包括 headless、device 等，用于控制仿真后端与设备

章节来源
- [scripts/rsl_rl/train.py:25-51](file://scripts/rsl_rl/train.py#L25-L51)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [README.md:66-86](file://README.md#L66-L86)

### 环境初始化与配置
- 任务发现与选择
  - 脚本会遍历 gym.registry，筛选出符合命名规则的任务作为可选 --task 值
- 环境构建
  - 根据 task 与 env_cfg 调用 gym.make 创建环境；当启用视频时，render_mode 设置为 rgb_array
  - 若环境为多智能体（DirectMARLEnv），将转换为单智能体以适配 RSL-RL
- 环境配置
  - 各机器人环境配置位于 robots/*/velocity_env_cfg.py，定义了场景、传感器、观测、奖励、终止条件、课程学习等
  - 默认环境数量较大（例如 4096），可通过 --num_envs 覆盖

章节来源
- [scripts/rsl_rl/train.py:20-24](file://scripts/rsl_rl/train.py#L20-L24)
- [scripts/rsl_rl/train.py:158-163](file://scripts/rsl_rl/train.py#L158-L163)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py:369-421](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/h1/velocity_env_cfg.py#L369-L421)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py:358-407](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L407)

### RSL-RL 集成与训练循环
- 包装与环境适配
  - RslRlVecEnvWrapper 包裹环境，支持 clip_actions 等策略相关设置
- 训练器
  - OnPolicyRunner 接收 env、agent_cfg、log_dir、device，并负责学习循环与检查点管理
- 学习循环
  - runner.learn(num_learning_iterations=agent_cfg.max_iterations, init_at_random_ep_len=True)
- 配置更新
  - 通过 cli_args.update_rsl_rl_cfg 将 CLI 参数覆盖到 agent_cfg（如 seed、resume、logger、project name 等）
- 默认超参
  - BasePPORunnerCfg 定义 PPO 默认超参（网络结构、优化器、采样步数、迭代次数等）

章节来源
- [scripts/rsl_rl/train.py:180-204](file://scripts/rsl_rl/train.py#L180-L204)
- [scripts/rsl_rl/cli_args.py:62-98](file://scripts/rsl_rl/cli_args.py#L62-L98)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py:10-37](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py#L10-L37)

### 分布式训练模式(--distributed)
- 设备分配
  - 将 env_cfg.sim.device 与 agent_cfg.device 设置为 cuda:{local_rank}
- 随机种子多样性
  - 每个进程的 seed = base_seed + local_rank，保证不同进程间随机性差异
- 版本校验
  - 启用分布式时需满足最低 RSL-RL 版本（脚本内硬编码最低版本，不满足时会提示安装命令并退出）

章节来源
- [scripts/rsl_rl/train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [scripts/rsl_rl/train.py:136-144](file://scripts/rsl_rl/train.py#L136-L144)

### 视频录制功能(--video, --video_length, --video_interval)
- 启用逻辑
  - 当 --video 为真时，强制 enable_cameras=True，并在 gym.make 时设置 render_mode="rgb_array"
- 录制封装
  - 使用 gym.wrappers.RecordVideo，参数包括 video_folder、step_trigger（每 video_interval 步触发）、video_length、disable_logger
- 输出位置
  - 录制视频保存在 {log_dir}/videos/train 下

章节来源
- [scripts/rsl_rl/train.py:53-58](file://scripts/rsl_rl/train.py#L53-L58)
- [scripts/rsl_rl/train.py:168-178](file://scripts/rsl_rl/train.py#L168-L178)

### 日志输出目录结构与配置保存机制
- 目录结构
  - 根目录：logs/rsl_rl/{experiment_name}/
  - 运行目录：{time-stamp}[_{run_name}]
  - 参数目录：params/
    - env.yaml：环境配置
    - agent.yaml：Agent/RSL-RL 配置
    - deploy.yaml：部署所需配置（关节映射、步长、刚度/阻尼、默认位姿、命令范围、动作与观测维度等）
  - 视频目录：videos/train/（启用 --video 时）
- 保存时机
  - 在 runner.learn 之前写入 env.yaml、agent.yaml，并调用 export_deploy_cfg 生成 deploy.yaml
  - 同时复制环境配置文件到 params 目录，便于复现实验

章节来源
- [scripts/rsl_rl/train.py:145-155](file://scripts/rsl_rl/train.py#L145-L155)
- [scripts/rsl_rl/train.py:194-201](file://scripts/rsl_rl/train.py#L194-L201)
- [source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py:22-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L118)

### 中断恢复与检查点加载
- 恢复开关
  - --resume 启用恢复；或当算法为 Distillation 时自动尝试加载
- 定位检查点
  - get_checkpoint_path(log_root_path, load_run, load_checkpoint) 确定检查点路径
- 加载流程
  - runner.load(resume_path) 加载模型权重与训练状态

章节来源
- [scripts/rsl_rl/train.py:164-191](file://scripts/rsl_rl/train.py#L164-L191)

### 不同机器人环境的完整训练命令示例
以下为可直接使用的命令模板（请根据实际环境与硬件调整 --num_envs、--max_iterations、--seed 等）：
- Go2 速度跟踪任务
  - python scripts/rsl_rl/train.py --headless --task Unitree-Go2-Velocity --num_envs 1024 --max_iterations 50000 --seed 0
- H1 速度跟踪任务
  - python scripts/rsl_rl/train.py --headless --task Unitree-H1-Velocity --num_envs 1024 --max_iterations 50000 --seed 0
- G1-29dof 速度跟踪任务
  - python scripts/rsl_rl/train.py --headless --task Unitree-G1-29dof-Velocity --num_envs 1024 --max_iterations 50000 --seed 0

说明：
- --headless 由 AppLauncher 参数注入，适合服务器无头环境
- --task 的值来自 gym.registry 过滤后的任务列表（含“Unitree”且不含“Isaac”）
- 如需录制训练过程视频，可追加 --video --video_length 200 --video_interval 2000

章节来源
- [README.md:66-86](file://README.md#L66-L86)
- [scripts/rsl_rl/train.py:20-24](file://scripts/rsl_rl/train.py#L20-L24)

## 依赖关系分析
- 外部依赖
  - isaaclab.app.AppLauncher：仿真应用生命周期管理
  - rsl_rl.runners.OnPolicyRunner：策略学习与检查点管理
  - gymnasium：环境接口与 RecordVideo 包装器
  - torch：深度学习框架（启用 TF32/CUDNN 加速选项）
- 内部依赖
  - cli_args：RSL-RL 参数扩展与覆盖
  - velocity_env_cfg：各机器人环境配置
  - export_deploy_cfg：导出部署配置

```mermaid
graph LR
T["train.py"] --> CL["cli_args.py"]
T --> AL["AppLauncher"]
T --> OR["OnPolicyRunner"]
T --> GM["gym.make"]
GM --> EC["velocity_env_cfg.py"]
T --> ED["export_deploy_cfg.py"]
```

图表来源 
- [scripts/rsl_rl/train.py:120-204](file://scripts/rsl_rl/train.py#L120-L204)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py:367-416](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L416)
- [source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py:22-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L118)

## 性能与资源建议
- 环境数量与显存
  - 默认 num_envs 较大（如 4096），可根据 GPU 显存适当降低，避免 OOM
- 分布式训练
  - 多卡或多节点训练需确保 RSL-RL 版本满足最低要求；合理设置 local_rank 与 seed
- 训练加速
  - 脚本已启用 torch.backends.cuda.matmul.allow_tf32、cudnn.allow_tf32 等选项以提升性能
- 视频录制开销
  - 启用 --video 会增加 I/O 与存储压力，建议在验证阶段按需开启

[本节为通用指导，无需特定文件引用]

## 故障排除指南
- 分布式训练失败或版本不匹配
  - 现象：提示需要安装特定版本的 rsl-rl-lib
  - 处理：按脚本输出的安装命令升级至最低兼容版本后重试
- 找不到任务或 --task 无效
  - 现象：--task 无法选择期望任务
  - 处理：确认任务注册成功（可通过 ./unitree_rl_lab.sh -l 或 isaaclab 提供的任务列表命令查看）
- 显存不足导致崩溃
  - 现象：训练启动即 OOM
  - 处理：降低 --num_envs，或减少环境复杂度（地形、传感器）
- 视频录制无输出
  - 现象：未生成 videos/train 目录或为空
  - 处理：确认 --video 已启用，并确保有足够磁盘空间与正确的日志目录权限
- 恢复训练失败
  - 现象：--resume 后加载检查点报错
  - 处理：检查 --load_run 与 --checkpoint 是否正确指向已有运行目录与检查点文件

章节来源
- [scripts/rsl_rl/train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [scripts/rsl_rl/train.py:164-191](file://scripts/rsl_rl/train.py#L164-L191)
- [README.md:66-86](file://README.md#L66-L86)

## 结论
train.py 提供了统一、可扩展的训练入口，结合 IsaacLab 与 RSL-RL，实现对 Unitree 系列机器人的高效强化学习训练。通过完善的命令行参数、分布式支持、视频录制与日志配置管理，用户可以便捷地搭建、监控与复现实验。建议根据硬件条件合理设置环境数量与训练规模，并结合日志与检查点机制进行持续优化与故障排查。

[本节为总结性内容，无需特定文件引用]

## 附录：常用命令与参数速查
- 基本训练
  - python scripts/rsl_rl/train.py --headless --task <TaskName> --num_envs <N> --max_iterations <M> --seed <S>
- 启用视频录制
  - 追加 --video --video_length <L> --video_interval <I>
- 分布式训练
  - 追加 --distributed（需满足最低 RSL-RL 版本）
- 恢复训练
  - 追加 --resume --load_run <RunName> --checkpoint <CheckpointFile>
- 日志与记录器
  - --logger {wandb,tensorboard,neptune} --log_project_name <ProjectName>
  - --experiment_name <ExpName> --run_name <RunSuffix>

章节来源
- [scripts/rsl_rl/train.py:25-51](file://scripts/rsl_rl/train.py#L25-L51)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [README.md:66-86](file://README.md#L66-L86)