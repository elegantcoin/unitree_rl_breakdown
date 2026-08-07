# Sim2Sim仿真验证

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [unitree.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py)
- [csv_to_npz.py](file://scripts/mimic/csv_to_npz.py)
- [replay_npz.py](file://scripts/mimic/replay_npz.py)
- [commands.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py)
- [observations.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py)
- [tracking_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py)
- [export_deploy_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与一致性考虑](#性能与一致性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：转换脚本使用示例](#附录：转换脚本使用示例)

## 简介
本文件面向“Sim2Sim”仿真验证，聚焦于在IsaacLab（基于Isaac Sim）与Mujoco之间进行模型与数据的一致性对齐、轨迹回放与验证。仓库提供了从URDF到USD的加载配置、BVH到CSV再到NPZ的运动数据处理流程、以及用于回放和可视化的工具脚本。同时包含部署参数导出能力，便于跨仿真器（如Mujoco）复现实验。

## 项目结构
围绕Sim2Sim的关键路径包括：
- 机器人资产定义与加载：支持直接加载USD或从ROS URDF转换
- 运动数据准备：BVH→CSV→NPZ，含时间重采样与速度估计
- 回放与可视化：NPZ回放、交互式场景渲染
- 指令与观测：运动命令、坐标系变换、误差指标
- 部署配置导出：将IsaacLab环境中的关节映射、步长、动作/观测配置导出为YAML，供其他仿真器使用

```mermaid
graph TB
A["机器人资产<br/>unitree.py"] --> B["IsaacLab 场景/仿真"]
C["BVH/CSV 数据<br/>csv_to_npz.py"] --> D["NPZ 轨迹<br/>commands.py/MotionLoader"]
D --> E["回放与可视化<br/>replay_npz.py"]
B --> F["指令与观测<br/>commands.py, observations.py"]
B --> G["部署配置导出<br/>export_deploy_cfg.py"]
G --> H["Mujoco/其他仿真器配置"]
```

图表来源
- [unitree.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L120)
- [csv_to_npz.py:1-120](file://scripts/mimic/csv_to_npz.py#L1-L120)
- [replay_npz.py:1-80](file://scripts/mimic/replay_npz.py#L1-L80)
- [commands.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L120)
- [observations.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L60)
- [export_deploy_cfg.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L60)

章节来源
- [README.md:1-151](file://README.md#L1-L151)

## 核心组件
- 机器人资产与物理参数
  - 提供多种Unitree机器人的ArticulationCfg，支持USD直载与URDF转换（替换圆柱为胶囊体、设置阻尼/刚度等）
  - 通过joint_sdk_names建立仿真关节名与SDK关节名的映射，保证控制接口一致
- 运动数据管线
  - csv_to_npz.py：读取CSV（由BVH导出），按输入/输出帧率重采样，计算线角速度与关节速度，保存NPZ
  - commands.py：MotionLoader封装NPZ读取与索引；MotionCommand负责坐标变换、相对位姿计算、自适应采样与指标统计
- 回放与可视化
  - replay_npz.py：加载NPZ并驱动IsaacLab场景，仅渲染不推进物理步进，便于快速验证
- 部署配置导出
  - export_deploy_cfg.py：导出step_dt、关节映射、默认位置、动作/观测配置等，便于在其他仿真器中复现

章节来源
- [unitree.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L120)
- [csv_to_npz.py:1-120](file://scripts/mimic/csv_to_npz.py#L1-L120)
- [commands.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L120)
- [replay_npz.py:1-80](file://scripts/mimic/replay_npz.py#L1-L80)
- [export_deploy_cfg.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L60)

## 架构总览
下图展示了从原始BVH到IsaacLab回放与部署配置的完整链路，以及与Mujoco的对接点。

```mermaid
sequenceDiagram
participant BVH as "BVH源"
participant CSV as "CSV中间格式"
participant NPZ as "NPZ轨迹"
participant IS as "IsaacLab场景"
participant CMD as "MotionCommand"
participant OBS as "观测函数"
participant DEP as "部署配置导出"
BVH->>CSV : 导出/预处理
CSV->>NPZ : csv_to_npz.py 重采样+速度估计
NPZ->>IS : replay_npz.py 加载并回放
IS->>CMD : 读取当前帧/周期
CMD-->>OBS : 提供anchor/body位姿与速度
IS->>DEP : 导出step_dt/关节映射/动作观测配置
DEP-->>Mujoco : 生成可移植配置
```

图表来源
- [csv_to_npz.py:1-120](file://scripts/mimic/csv_to_npz.py#L1-L120)
- [replay_npz.py:1-80](file://scripts/mimic/replay_npz.py#L1-L80)
- [commands.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L120)
- [observations.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L60)
- [export_deploy_cfg.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L60)

## 详细组件分析

### 机器人资产与物理参数映射（URDF→USD）
- 支持两种加载方式：
  - USD直载：通过UsdFileCfg指定usd_path
  - URDF转换：通过UrdfFileCfg启用转换选项（如replace_cylinders_with_capsules、JointDriveCfg）
- 物理属性对齐：
  - 刚体属性：重力、阻尼、最大速度等
  - 连杆根属性：自碰撞、求解器迭代次数
  - 执行器：IdealPDActuatorCfg/ImplicitActuatorCfg，按关节组配置刚度、阻尼、摩擦、臂惯量等
- 关节命名映射：
  - joint_sdk_names统一仿真关节名与SDK名称顺序，确保控制信号一一对应

```mermaid
classDiagram
class UnitreeArticulationCfg {
+list joint_sdk_names
+float soft_joint_pos_limit_factor
}
class UnitreeUsdFileCfg {
+bool activate_contact_sensors
+RigidBodyPropertiesCfg rigid_props
+ArticulationRootPropertiesCfg articulation_props
}
class UnitreeUrdfFileCfg {
+bool fix_base
+bool activate_contact_sensors
+bool replace_cylinders_with_capsules
+UrdfConverterCfg.JointDriveCfg joint_drive
+RigidBodyPropertiesCfg rigid_props
+replace_asset(meshes_dir, urdf_path)
}
UnitreeArticulationCfg --> UnitreeUsdFileCfg : "spawn=USD"
UnitreeArticulationCfg --> UnitreeUrdfFileCfg : "spawn=URDF"
```

图表来源
- [unitree.py:24-92](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L92)

章节来源
- [unitree.py:24-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L120)

### 运动数据准备与一致性（BVH→CSV→NPZ）
- 输入CSV格式：前3列基座位置，接下来4列四元数（wxyz），其余为关节角
- 关键处理：
  - 时间重采样：按input_fps与output_fps插值（线性位置、球面线性旋转）
  - 速度估计：对位置求梯度得线速度，对四元数序列求SO(3)导数得角速度，对关节角求梯度得关节速度
  - 设备与精度：统一转为torch.float32，避免精度漂移
- 输出NPZ字段：fps、joint_pos、joint_vel、body_pos_w、body_quat_w、body_lin_vel_w、body_ang_vel_w

```mermaid
flowchart TD
Start(["开始"]) --> LoadCSV["读取CSV<br/>解析位置/四元数/关节角"]
LoadCSV --> Resample["按目标FPS重采样<br/>线性插值位置/关节角<br/>SLERP四元数"]
Resample --> VelEst["数值微分估计速度<br/>线速度/角速度/关节速度"]
VelEst --> SaveNPZ["保存NPZ<br/>fps/各状态数组"]
SaveNPZ --> End(["结束"])
```

图表来源
- [csv_to_npz.py:107-195](file://scripts/mimic/csv_to_npz.py#L107-L195)

章节来源
- [csv_to_npz.py:1-120](file://scripts/mimic/csv_to_npz.py#L1-L120)
- [csv_to_npz.py:107-195](file://scripts/mimic/csv_to_npz.py#L107-L195)

### 指令与观测：坐标系转换与误差度量
- MotionLoader：封装NPZ读取，按时间步索引返回关节与多体位姿/速度
- MotionCommand：
  - 维护time_steps，周期性重置并自适应采样
  - 计算anchor与robot的相对位姿（世界系→锚点系），用于跟踪误差
  - 统计误差指标：anchor位置/姿态、body位姿/速度、关节位置/速度
- 观测函数：
  - robot_anchor_ori_w / lin_vel_w / ang_vel_w：提取锚点姿态与速度
  - robot_body_pos_b / ori_b：将body位姿转换到锚点局部系
  - motion_anchor_pos_b / ori_b：将运动锚点相对机器人锚点的位姿

```mermaid
sequenceDiagram
participant Env as "环境"
participant Cmd as "MotionCommand"
participant Obs as "观测函数"
participant Scene as "场景/机器人"
Env->>Cmd : _update_command()
Cmd->>Cmd : 更新time_steps/自适应采样
Cmd->>Scene : 读取robot_anchor_* / body_*
Cmd-->>Obs : 提供anchor/body位姿与速度
Obs-->>Env : 输出观测向量局部系/世界系
```

图表来源
- [commands.py:279-300](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L279-L300)
- [observations.py:14-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L14-L84)

章节来源
- [commands.py:30-120](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L30-L120)
- [observations.py:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)

### 轨迹回放与可视化
- replay_npz.py：
  - 加载NPZ，构造InteractiveScene，仅调用sim.render()不进行物理步进
  - 每帧写入root_state与joint_state，更新相机视角
- tracking_env_cfg.py：
  - 配置MotionCommand的motion_file、anchor_body_name、body_names
  - 定义奖励项与终止条件，用于训练时的轨迹跟踪质量评估

```mermaid
sequenceDiagram
participant User as "用户"
participant Script as "replay_npz.py"
participant Sim as "SimulationContext"
participant Scene as "InteractiveScene"
participant Loader as "MotionLoader"
User->>Script : 运行 --file xxx.npz
Script->>Sim : 初始化dt=0.02
Script->>Scene : 构建场景与机器人
Script->>Loader : 加载NPZ
loop 每帧
Script->>Loader : 获取当前时间步状态
Script->>Scene : write_root_state/joint_state
Script->>Sim : render()
Script->>Scene : update(dt)
end
```

图表来源
- [replay_npz.py:65-110](file://scripts/mimic/replay_npz.py#L65-L110)
- [tracking_env_cfg.py:87-121](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L87-L121)

章节来源
- [replay_npz.py:1-117](file://scripts/mimic/replay_npz.py#L1-L117)
- [tracking_env_cfg.py:1-121](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L121)

### 部署配置导出（跨仿真器一致性）
- export_deploy_cfg.py：
  - 导出step_dt = sim.dt × decimation
  - 导出joint_ids_map（仿真关节名→SDK关节名）
  - 导出默认刚度/阻尼/默认关节角
  - 导出actions/observations的配置（scale/clip/offset/history_length等）
- 用途：在Mujoco或其他仿真器中复现相同的控制接口与观测空间，保障Sim2Sim一致性

```mermaid
flowchart TD
Start(["启动导出"]) --> ReadEnv["读取环境/机器人实例"]
ReadEnv --> MapJoints["解析joint_sdk_names与仿真关节名映射"]
MapJoints --> ExportParams["导出step_dt/刚度/阻尼/默认位置"]
ExportParams --> ExportActions["导出动作term配置(scale/clip/offset)"]
ExportParams --> ExportObs["导出观测term配置(scale/clip/history)"]
ExportActions --> SaveYaml["保存deploy.yaml"]
ExportObs --> SaveYaml
SaveYaml --> End(["完成"])
```

图表来源
- [export_deploy_cfg.py:22-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L118)

章节来源
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)

## 依赖关系分析
- 资产层：unitree.py定义机器人ArticulationCfg与执行器参数，被任务与环境配置引用
- 数据层：csv_to_npz.py生成NPZ；commands.py的MotionLoader读取NPZ
- 交互层：replay_npz.py与tracking_env_cfg.py组合使用，前者回放，后者定义指令与观测
- 部署层：export_deploy_cfg.py从运行时环境导出配置，供外部仿真器使用

```mermaid
graph LR
U["unitree.py"] --> T["tracking_env_cfg.py"]
C["csv_to_npz.py"] --> N["NPZ文件"]
N --> M["commands.py(MotionLoader)"]
R["replay_npz.py"] --> M
T --> O["observations.py"]
T --> E["export_deploy_cfg.py"]
```

图表来源
- [unitree.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L1-L120)
- [csv_to_npz.py:1-120](file://scripts/mimic/csv_to_npz.py#L1-L120)
- [commands.py:1-120](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/commands.py#L1-L120)
- [replay_npz.py:1-80](file://scripts/mimic/replay_npz.py#L1-L80)
- [tracking_env_cfg.py:1-121](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L121)
- [observations.py:1-84](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/mdp/observations.py#L1-L84)
- [export_deploy_cfg.py:1-60](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L60)

章节来源
- [tracking_env_cfg.py:1-121](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L1-L121)

## 性能与一致性考虑
- 时间步长同步
  - IsaacLab仿真dt与decimation决定实际step_dt；导出配置时显式记录，确保Mujoco等仿真器采用相同步长
  - 回放脚本固定dt=0.02，便于快速可视化
- 数值精度
  - 运动数据统一float32，避免双精度带来的不一致
  - 四元数使用单位化与SLERP插值，保证旋转连续性
- 坐标系一致性
  - 世界系→锚点系的变换通过subtract_frame_transforms实现，观测函数输出局部系向量
  - 关节名映射严格保持顺序，避免控制错位
- 物理参数对齐
  - 通过UrdfFileCfg替换几何体与设置阻尼/刚度，尽量贴近真实电机特性
  - ArticulationRootProperties与RigidBodyProperties统一求解器与阻尼设置

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 无法找到NPZ文件
  - 确认csv_to_npz.py已正确生成对应路径的npz文件
  - 检查tracking_env_cfg.py中motion_file路径是否指向生成的npz
- 回放无动作或关节不动
  - 检查replay_npz.py中dt设置与NPZ帧率是否匹配
  - 确认scene.env_origins与root_states拼接是否正确
- 关节名不匹配导致控制错位
  - 核对unitree.py中joint_sdk_names与仿真关节名顺序一致
  - 使用export_deploy_cfg.py输出的joint_ids_map校验映射
- 角度/速度异常
  - 检查csv_to_npz.py的四元数顺序（wxyz）与插值方法
  - 确认数值微分间隔spacing与输出fps一致

章节来源
- [csv_to_npz.py:107-195](file://scripts/mimic/csv_to_npz.py#L107-L195)
- [replay_npz.py:65-110](file://scripts/mimic/replay_npz.py#L65-L110)
- [unitree.py:95-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L95-L120)
- [export_deploy_cfg.py:22-60](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L22-L60)

## 结论
本项目提供了完整的Sim2Sim验证链路：从URDF/USD资产定义、BVH→CSV→NPZ的数据准备、到IsaacLab回放与可视化、以及跨仿真器的部署配置导出。通过严格的坐标系转换、时间步长同步与数值精度控制，可在Mujoco等仿真器中复现实验结果，支撑策略迁移与验证。

[本节为总结性内容，不直接分析具体文件]

## 附录：转换脚本使用示例
- 从BVH/CSV生成NPZ
  - 命令：python scripts/mimic/csv_to_npz.py -f path/to/G1_Take_102.bvh_60hz.csv --input_fps 60
  - 说明：输入CSV来自BVH导出；输出同名npz位于同目录
- 回放NPZ轨迹
  - 命令：python scripts/mimic/replay_npz.py -f path/to/G1_Take_102.bvh_60hz.npz
  - 说明：仅渲染不推进物理，适合快速验证
- 导出部署配置
  - 在训练或推理环境中调用export_deploy_cfg(env, log_dir)，生成params/deploy.yaml
  - 内容包含step_dt、joint_ids_map、动作/观测配置，可直接用于Mujoco等仿真器

章节来源
- [tracking_env_cfg.py:87-121](file://source/unitree_rl_lab/unitree_rl_lab/tasks/mimic/robots/g1_29dof/dance_102/tracking_env_cfg.py#L87-L121)
- [csv_to_npz.py:1-40](file://scripts/mimic/csv_to_npz.py#L1-L40)
- [replay_npz.py:1-30](file://scripts/mimic/replay_npz.py#L1-L30)
- [export_deploy_cfg.py:109-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L109-L118)