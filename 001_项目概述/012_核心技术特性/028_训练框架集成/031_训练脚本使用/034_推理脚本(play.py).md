# 推理脚本(play.py)

<cite>
**本文引用的文件**   
- [scripts/rsl_rl/play.py](file://scripts/rsl_rl/play.py)
- [scripts/rsl_rl/train.py](file://scripts/rsl_rl/train.py)
- [scripts/rsl_rl/cli_args.py](file://scripts/rsl_rl/cli_args.py)
- [source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/agents/rsl_rl_ppo_cfg.py)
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
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：命令示例与最佳实践](#附录命令示例与最佳实践)

## 简介
本文件为推理脚本 play.py 的综合文档，面向希望加载已训练模型进行演示、测试与部署的工程师与研究者。内容涵盖：
- 推理模式与可视化能力（屏幕显示、视频录制）
- 模型加载流程与参数配置（环境选择、设备、渲染选项）
- 与训练脚本 train.py 的兼容性（模型格式、配置文件读取）
- 不同机器人模型的推理命令示例
- 性能优化建议与常见问题解决方案
- 在仿真环境中验证训练效果的方法

## 项目结构
play.py 位于 scripts/rsl_rl 目录下，是 Isaac Lab + RSL-RL 生态中的推理入口。其关键依赖包括：
- AppLauncher：启动 Isaac Sim 仿真应用
- gymnasium：构建与包装环境
- rsl_rl.runners.OnPolicyRunner：加载策略并执行推理
- isaaclab_tasks：任务注册与环境配置解析
- unitree_rl_lab.tasks：Unitree 机器人任务定义与配置
- parser_cfg：解析环境配置（设备、num_envs、fabric 开关等）
- cli_args：RSL-RL 参数解析与覆盖

```mermaid
graph TB
A["play.py<br/>推理入口"] --> B["AppLauncher<br/>启动Isaac Sim"]
A --> C["gymnasium.make<br/>创建环境"]
A --> D["parser_cfg.parse_env_cfg<br/>解析环境配置"]
A --> E["cli_args.parse_rsl_rl_cfg<br/>解析RSL-RL配置"]
A --> F["OnPolicyRunner<br/>加载策略与推理"]
A --> G["RecordVideo<br/>视频录制包装器"]
A --> H["RslRlVecEnvWrapper<br/>环境包装"]
A --> I["export_policy_as_jit/onnx<br/>导出策略"]
```

图表来源
- [scripts/rsl_rl/play.py:10-44](file://scripts/rsl_rl/play.py#L10-L44)
- [scripts/rsl_rl/play.py:48-64](file://scripts/rsl_rl/play.py#L48-L64)
- [scripts/rsl_rl/play.py:67-96](file://scripts/rsl_rl/play.py#L67-L96)
- [scripts/rsl_rl/play.py:114-152](file://scripts/rsl_rl/play.py#L114-L152)

章节来源
- [scripts/rsl_rl/play.py:1-190](file://scripts/rsl_rl/play.py#L1-L190)
- [scripts/rsl_rl/cli_args.py:16-98](file://scripts/rsl_rl/cli_args.py#L16-L98)
- [source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py:1-47](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py#L1-L47)

## 核心组件
- 推理主循环：初始化环境、加载策略、执行推理步、可选实时延迟控制、可选视频录制
- 配置解析：通过 parse_env_cfg 和 parse_rsl_rl_cfg 分别解析环境与算法配置
- 模型导出：自动导出 JIT(.pt) 与 ONNX(.onnx) 策略文件到日志目录下的 exported 子目录
- 多智能体适配：若环境为 DirectMARLEnv，则自动转换为单智能体实例
- 预训练检查点：支持从 Nucleus 获取预训练权重（若可用）

章节来源
- [scripts/rsl_rl/play.py:67-190](file://scripts/rsl_rl/play.py#L67-L190)
- [scripts/rsl_rl/cli_args.py:42-98](file://scripts/rsl_rl/cli_args.py#L42-L98)
- [source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py:5-47](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py#L5-L47)

## 架构总览
下图展示了 play.py 的端到端推理流程，包括环境创建、策略加载、推理循环与导出。

```mermaid
sequenceDiagram
participant User as "用户"
participant Play as "play.py"
participant App as "AppLauncher"
participant Env as "gymnasium环境"
participant Runner as "OnPolicyRunner"
participant Policy as "策略(神经网络)"
participant Export as "导出模块"
User->>Play : 传入任务名、设备、是否录制等参数
Play->>App : 启动Isaac Sim
Play->>Env : gym.make(task, cfg=env_cfg, render_mode)
Play->>Play : 解析环境配置(parse_env_cfg)
Play->>Play : 解析RSL-RL配置(parse_rsl_rl_cfg)
Play->>Runner : 构造并加载检查点(runner.load)
Play->>Policy : 获取推理策略(policy = runner.get_inference_policy)
loop 推理循环
Play->>Policy : 前向计算(actions = policy(obs))
Play->>Env : 执行一步(env.step(actions))
alt 启用视频录制
Play->>Export : RecordVideo记录帧
end
alt 实时模式
Play->>Play : 根据dt计算sleep_time并休眠
end
end
Play->>Export : 导出JIT/ONNX策略到exported目录
Play-->>User : 结束并关闭仿真
```

图表来源
- [scripts/rsl_rl/play.py:67-190](file://scripts/rsl_rl/play.py#L67-L190)
- [scripts/rsl_rl/play.py:96-152](file://scripts/rsl_rl/play.py#L96-L152)

## 详细组件分析

### 推理主循环与可视化
- 视频录制：当 --video 时，自动开启摄像头渲染，使用 gym.wrappers.RecordVideo 按步骤触发录制，录制长度由 --video_length 控制
- 屏幕显示：默认以 rgb_array 模式渲染；如需窗口显示，可通过 AppLauncher 的参数控制（例如 headless=false）
- 实时模式：--real-time 会在每步后根据仿真步长 dt 计算 sleep_time，保证接近真实时间推进

章节来源
- [scripts/rsl_rl/play.py:38-44](file://scripts/rsl_rl/play.py#L38-L44)
- [scripts/rsl_rl/play.py:96-112](file://scripts/rsl_rl/play.py#L96-L112)
- [scripts/rsl_rl/play.py:162-180](file://scripts/rsl_rl/play.py#L162-L180)

### 模型加载与策略导出
- 检查点优先级：优先 use_pretrained_checkpoint（Nucleus），其次命令行 --checkpoint，最后根据 log_root_path、load_run、load_checkpoint 自动定位
- 策略类支持：默认 OnPolicyRunner，也支持 DistillationRunner（通过 class_name 指定）
- 导出：自动导出 policy.pt(JIT) 与 policy.onnx(ONNX)，便于后续部署或跨平台推理

章节来源
- [scripts/rsl_rl/play.py:83-92](file://scripts/rsl_rl/play.py#L83-L92)
- [scripts/rsl_rl/play.py:119-127](file://scripts/rsl_rl/play.py#L119-L127)
- [scripts/rsl_rl/play.py:149-152](file://scripts/rsl_rl/play.py#L149-L152)

### 环境配置解析与设备选择
- parse_env_cfg：根据 task_name 加载对应环境的配置类，设置 device、use_fabric、num_envs 等
- fabric 开关：--disable_fabric 将禁用 Fabric，回退到 USD I/O，便于观察场景变化但会降速
- 设备：device 可设为 cuda:0 或 cpu，影响仿真与推理运行位置

章节来源
- [source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py:5-47](file://source/unitree_rl_lab/unitree_rl_lab/utils/parser_cfg.py#L5-L47)
- [scripts/rsl_rl/play.py:70-76](file://scripts/rsl_rl/play.py#L70-L76)

### 与训练脚本(train.py)的兼容性
- 日志目录约定：logs/rsl_rl/{experiment_name}，训练时保存 params/env.yaml、params/agent.yaml 以及 deploy.yaml（用于部署）
- 检查点路径：train.py 使用 get_checkpoint_path 生成 resume_path；play.py 同样使用该工具函数定位检查点
- 配置一致性：play.py 通过 parse_rsl_rl_cfg 加载与训练一致的 RSL-RL 配置，确保动作裁剪、归一化等一致

章节来源
- [scripts/rsl_rl/train.py:145-201](file://scripts/rsl_rl/train.py#L145-L201)
- [source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py:22-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L118)
- [scripts/rsl_rl/play.py:77-92](file://scripts/rsl_rl/play.py#L77-L92)

### 不同机器人模型的推理命令示例
- Unitree-G1-29dof-Velocity
- Unitree-Go2-Velocity
- Unitree-H1-Velocity

说明：
- 使用 --task 指定任务名称
- 可使用 --headless/--enable_cameras 控制渲染
- 可使用 --video 与 --video_length 录制演示视频
- 可使用 --real-time 模拟真实时间步

章节来源
- [README.md:76-86](file://README.md#L76-L86)
- [scripts/rsl_rl/play.py:19-37](file://scripts/rsl_rl/play.py#L19-L37)

## 依赖关系分析
- 外部库：isaaclab.app.AppLauncher、gymnasium、rsl_rl.runners.OnPolicyRunner、torch
- 内部模块：unitree_rl_lab.tasks（任务与配置）、isaaclab_tasks.utils（检查点与配置解析）、unitree_rl_lab.utils.parser_cfg（环境配置解析）
- 导出模块：isaaclab_rl.rsl_rl.export_policy_as_jit / export_policy_as_onnx

```mermaid
graph LR
Play["play.py"] --> RL["rsl_rl.runners.OnPolicyRunner"]
Play --> Gym["gymnasium"]
Play --> App["isaaclab.app.AppLauncher"]
Play --> Tasks["isaaclab_tasks.utils"]
Play --> UTasks["unitree_rl_lab.tasks"]
Play --> Parser["unitree_rl_lab.utils.parser_cfg"]
Play --> Export["isaaclab_rl.rsl_rl.export_*"]
```

图表来源
- [scripts/rsl_rl/play.py:48-64](file://scripts/rsl_rl/play.py#L48-L64)
- [scripts/rsl_rl/play.py:114-152](file://scripts/rsl_rl/play.py#L114-L152)

章节来源
- [scripts/rsl_rl/play.py:48-64](file://scripts/rsl_rl/play.py#L48-L64)
- [scripts/rsl_rl/play.py:114-152](file://scripts/rsl_rl/play.py#L114-L152)

## 性能考虑
- 减少环境数量：--num_envs 调低可减少内存占用与 GPU 压力
- 禁用 Fabric：--disable_fabric 会显著降低速度，仅在需要查看 USD 阶段时使用
- 关闭视频录制：--video 会增加 IO 开销，仅演示时启用
- 设备选择：GPU 推理更快，CPU 适合无 GPU 环境
- 实时模式：--real-time 避免过快仿真导致无法观测结果，但可能限制最大帧率

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 找不到检查点：确认 --checkpoint 路径正确或使用 --use_pretrained_checkpoint；检查 logs/rsl_rl 下是否存在对应 experiment_name 与 load_run
- 任务未注册：确认已通过 ./unitree_rl_lab.sh -i 安装并导入 unitree_rl_lab.tasks
- 渲染问题：--headless 与 --enable_cameras 冲突时需调整；--video 会自动启用摄像头渲染
- 多智能体错误：若环境为 DirectMARLEnv，play.py 会自动转换；如仍报错，检查任务配置是否正确
- 版本兼容：确保 rsl-rl-lib 版本与代码期望一致（训练脚本中有最低版本检查逻辑）

章节来源
- [scripts/rsl_rl/play.py:83-92](file://scripts/rsl_rl/play.py#L83-L92)
- [scripts/rsl_rl/train.py:64-84](file://scripts/rsl_rl/train.py#L64-L84)
- [scripts/rsl_rl/play.py:96-101](file://scripts/rsl_rl/play.py#L96-L101)

## 结论
play.py 提供了简洁而强大的推理入口，能够无缝对接训练产出的模型与配置，支持可视化、视频录制、实时模式与策略导出。通过合理的参数配置与性能优化，可在 Isaac Sim 中高效验证训练效果，并为后续部署提供标准化的策略文件。

[本节为总结性内容，不直接分析具体文件]

## 附录：命令示例与最佳实践
- 基础推理（G1-29dof）
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity
- 启用视频录制
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --video --video_length 200
- 指定设备与关闭头显
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --device cpu --headless
- 使用预训练检查点
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --use_pretrained_checkpoint
- 指定自定义检查点
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --checkpoint path/to/checkpoint.pth
- 实时模式
  - python scripts/rsl_rl/play.py --task Unitree-G1-29dof-Velocity --real-time

最佳实践
- 先在小 num_envs 下验证策略行为，再逐步增加规模
- 使用 --disable_fabric 仅在调试场景时使用
- 录制视频时合理设置 video_length，避免过大文件
- 导出策略后，用 ONNX/JIT 在不同平台验证一致性

章节来源
- [README.md:76-86](file://README.md#L76-L86)
- [scripts/rsl_rl/play.py:19-37](file://scripts/rsl_rl/play.py#L19-L37)
- [scripts/rsl_rl/play.py:96-112](file://scripts/rsl_rl/play.py#L96-L112)
- [scripts/rsl_rl/play.py:149-152](file://scripts/rsl_rl/play.py#L149-L152)