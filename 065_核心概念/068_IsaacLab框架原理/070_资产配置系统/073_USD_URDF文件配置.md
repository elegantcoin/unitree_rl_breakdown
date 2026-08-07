# USD/URDF文件配置

<cite>
**本文引用的文件**   
- [unitree.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py)
- [velocity_env_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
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
10. [附录：完整配置示例与使用建议](#附录完整配置示例与使用建议)

## 简介
本文件围绕 UnitreeUsdFileCfg 与 UnitreeUrdfFileCfg 两个配置类，系统阐述其在 Isaac Lab 中的设计、物理属性配置（rigid_props、articulation_props）、以及 URDF 替换机制 replace_asset 的工作原理。同时对比 USD 与 URDF 两种资产格式的优劣势，并给出不同场景下的选择策略与完整配置示例路径，帮助读者快速上手与正确配置。

## 项目结构
- 资产与机器人配置集中在 source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py，其中定义了：
  - UnitreeArticulationCfg：继承自 ArticulationCfg，用于描述关节、初始状态、执行器与 SDK 关节名映射等。
  - UnitreeUsdFileCfg：继承自 sim_utils.UsdFileCfg，定义 USD 资产的加载与物理属性默认值。
  - UnitreeUrdfFileCfg：继承自 sim_utils.UrdfFileCfg，定义 URDF 资产的加载、转换选项与物理属性默认值，并提供 replace_asset 方法。
- 任务环境示例在 source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py，展示了如何引用 robot 配置并通过 replace 设置 prim_path 等场景参数。

```mermaid
graph TB
subgraph "资产与机器人配置"
A["UnitreeArticulationCfg<br/>定义关节/初始状态/执行器"]
B["UnitreeUsdFileCfg<br/>USD 加载与物理属性"]
C["UnitreeUrdfFileCfg<br/>URDF 加载/转换/replace_asset"]
end
subgraph "任务环境示例"
D["RobotSceneCfg<br/>引用 ROBOT_CFG.replace(...)"]
end
A --> B
A --> C
D --> A
```

图表来源 
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)
- [velocity_env_cfg.py:65](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L65)

章节来源
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)
- [velocity_env_cfg.py:65](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L65)

## 核心组件
- UnitreeUsdFileCfg
  - 用途：以 USD 作为机器人资产源，提供刚体与连杆根属性的默认配置。
  - 关键属性：
    - activate_contact_sensors：是否启用接触传感器。
    - rigid_props：RigidBodyPropertiesCfg，包含重力、加速度保留、线性/角阻尼、速度上限、穿透速度上限等。
    - articulation_props：ArticulationRootPropertiesCfg，包含自碰撞开关、求解器位置/速度迭代次数等。
- UnitreeUrdfFileCfg
  - 用途：以 URDF 作为机器人资产源，支持将圆柱体替换为胶囊体、关节驱动器增益配置、以及刚体与连杆根属性默认值。
  - 关键属性：
    - fix_base：是否固定基座。
    - activate_contact_sensors：是否启用接触传感器。
    - replace_cylinders_with_capsules：是否将圆柱体几何替换为胶囊体以提升碰撞稳定性。
    - joint_drive：UrdfConverterCfg.JointDriveCfg，包含 PD 增益（stiffness/damping）。
    - articulation_props 与 rigid_props：同 USD 版本，统一物理属性。
  - 方法：
    - replace_asset(meshes_dir, urdf_path)：通过符号链接在 /tmp 下构建临时资源目录，避免修改原始 URDF；将 asset_path 指向临时 URDF，meshes_dir 指向临时 meshes 目录。

章节来源
- [unitree.py:34-48](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L34-L48)
- [unitree.py:51-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L51-L91)

## 架构总览
下图展示 USD/URDF 配置类与 ArticulationCfg 的关系，以及任务环境如何引用这些配置。

```mermaid
classDiagram
class ArticulationCfg {
+spawn
+init_state
+actuators
+joint_sdk_names
}
class UnitreeArticulationCfg {
+soft_joint_pos_limit_factor
+joint_sdk_names
}
class UsdFileCfg {
+usd_path
}
class UrdfFileCfg {
+asset_path
+fix_base
+activate_contact_sensors
+replace_cylinders_with_capsules
+joint_drive
+articulation_props
+rigid_props
+replace_asset(meshes_dir, urdf_path)
}
class UnitreeUsdFileCfg {
+activate_contact_sensors
+rigid_props
+articulation_props
}
class UnitreeUrdfFileCfg {
+fix_base
+activate_contact_sensors
+replace_cylinders_with_capsules
+joint_drive
+articulation_props
+rigid_props
+replace_asset(meshes_dir, urdf_path)
}
UnitreeArticulationCfg --|> ArticulationCfg
UnitreeUsdFileCfg --|> UsdFileCfg
UnitreeUrdfFileCfg --|> UrdfFileCfg
UnitreeArticulationCfg --> UnitreeUsdFileCfg : "spawn=..."
UnitreeArticulationCfg --> UnitreeUrdfFileCfg : "spawn=..."
```

图表来源 
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)

章节来源
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)

## 详细组件分析

### USD 与 URDF 格式对比与选择策略
- USD 优势
  - 原生支持复杂层级与材质，适合高性能渲染与大规模场景。
  - 与 Isaac Sim/Lab 的图形管线集成更紧密，加载与实例化效率高。
  - 对多环境并行仿真友好，便于 GPU 加速。
- URDF 优势
  - 生态广泛，ROS 工具链成熟，便于从 CAD/ROS 工作流导入。
  - 文本格式易读易改，适合快速迭代与调试。
  - 可通过转换器进行几何替换（如圆柱→胶囊）提升碰撞稳定性。
- 选择策略
  - 优先 USD：当追求高保真渲染、大规模并行训练、或需要与 Isaac 生态深度集成时。
  - 优先 URDF：当已有 ROS/CAD 资产、需快速验证、或依赖 URDF 工具链时。
  - 混合方案：用 URDF 做开发迭代，稳定后用 USD 导出用于训练部署。

[本节为概念性内容，不直接分析具体文件]

### rigid_props 与 articulation_props 物理属性详解
- rigid_props（RigidBodyPropertiesCfg）
  - disable_gravity：是否禁用重力。
  - retain_accelerations：是否保留上一帧加速度。
  - linear_damping/angular_damping：线性/角阻尼，影响运动衰减。
  - max_linear_velocity/max_angular_velocity：最大线/角速度，防止数值爆炸。
  - max_depenetration_velocity：最大穿透速度，控制穿透恢复速率。
- articulation_props（ArticulationRootPropertiesCfg）
  - enabled_self_collisions：是否启用自碰撞。
  - solver_position_iteration_count/solver_velocity_iteration_count：求解器迭代次数，影响精度与性能平衡。

章节来源
- [unitree.py:36-47](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L36-L47)
- [unitree.py:58-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L58-L71)

### replace_asset 工作原理与流程
replace_asset 的核心步骤：
- 清理并创建 /tmp/IsaacLab/unitree_rl_lab/meshes 目录，将其符号链接到传入的 meshes_dir。
- 将 asset_path 设置为 /tmp/IsaacLab/unitree_rl_lab/robot.urdf，并符号链接到传入的 urdf_path。
- 确保不会修改原始 URDF 与 mesh 文件，便于安全替换与回滚。

```mermaid
flowchart TD
Start(["进入 replace_asset"]) --> CleanTmp["检查并删除旧临时目录 /tmp/.../meshes"]
CleanTmp --> MkdirTmp["创建 /tmp/IsaacLab/unitree_rl_lab"]
MkdirTmp --> SymlinkMeshes["符号链接 meshes_dir -> /tmp/.../meshes"]
SymlinkMeshes --> SetAssetPath["设置 self.asset_path = /tmp/.../robot.urdf"]
SetAssetPath --> CheckAssetExists{"robot.urdf 已存在?"}
CheckAssetExists --> |是| RemoveAsset["删除旧的 robot.urdf"]
CheckAssetExists --> |否| SkipRemove["跳过删除"]
RemoveAsset --> SymlinkUrdf["符号链接 urdf_path -> /tmp/.../robot.urdf"]
SkipRemove --> SymlinkUrdf
SymlinkUrdf --> End(["完成替换"])
```

图表来源 
- [unitree.py:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)

章节来源
- [unitree.py:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)

### 任务环境中的使用方式
- RobotSceneCfg 中通过 ROBOT_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot") 引用机器人配置，动态设置场景路径。
- 该模式适用于在同一环境中切换不同资产（USD/URDF）或调整场景参数。

章节来源
- [velocity_env_cfg.py:65](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L65)

## 依赖关系分析
- UnitreeUsdFileCfg 与 UnitreeUrdfFileCfg 均依赖 isaaclab.sim 提供的基础配置类型（UsdFileCfg、UrdfFileCfg、RigidBodyPropertiesCfg、ArticulationRootPropertiesCfg）。
- UnitreeArticulationCfg 依赖 ArticulationCfg，并在 spawn 字段中指定具体的 USD/URDF 配置。
- 任务环境通过 import 引入 unitree.py 中的配置常量（如 UNITREE_G1_29DOF_CFG），并使用 replace 方法扩展场景参数。

```mermaid
graph LR
A["isaaclab.sim (UsdFileCfg/UrdfFileCfg/RigidBodyPropertiesCfg/ArticulationRootPropertiesCfg)"] --> B["UnitreeUsdFileCfg"]
A --> C["UnitreeUrdfFileCfg"]
D["ArticulationCfg"] --> E["UnitreeArticulationCfg"]
E --> B
E --> C
F["velocity_env_cfg.py"] --> E
```

图表来源 
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)
- [velocity_env_cfg.py:21](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L21)

章节来源
- [unitree.py:24-71](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L71)
- [velocity_env_cfg.py:21](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L21)

## 性能考虑
- 求解器迭代次数（solver_position_iteration_count、solver_velocity_iteration_count）越高，精度越好但计算开销越大。建议在训练初期使用较低迭代次数，收敛后再提高。
- 阻尼（linear_damping、angular_damping）过大可能导致响应迟缓，过小可能引起振荡。应根据实际动力学特性调参。
- 自碰撞（enabled_self_collisions）开启会增加碰撞检测开销，仅在必要时启用。
- URDF 转换为 URDF 时，replace_cylinders_with_capsules 可提升碰撞稳定性，但可能增加几何复杂度。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 路径问题
  - 确认 UNITREE_MODEL_DIR 与 UNITREE_ROS_DIR 指向正确的 USD/URDF 目录。
  - 使用 replace_asset 时，确保 meshes_dir 与 urdf_path 有效且可读。
- 符号链接失败
  - 检查 /tmp/IsaacLab/unitree_rl_lab 目录权限与磁盘空间。
  - 若存在同名文件冲突，replace_asset 会先删除再重建符号链接。
- 物理属性异常
  - 检查 rigid_props 的速度上限与阻尼设置是否合理。
  - 调整 articulation_props 的求解器迭代次数以平衡精度与性能。
- 传感器未生效
  - 确认 activate_contact_sensors 已启用，并在场景中正确配置 ContactSensorCfg。

章节来源
- [unitree.py:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)
- [velocity_env_cfg.py:76](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L76)

## 结论
UnitreeUsdFileCfg 与 UnitreeUrdfFileCfg 提供了统一的物理属性接口与灵活的资产加载方式。USD 更适合高性能渲染与大规模并行仿真，URDF 则便于与现有 ROS/CAD 工作流集成。通过 rigid_props 与 articulation_props 精细调节物理行为，并结合 replace_asset 实现安全的 URDF 替换，可在不同场景下灵活选择最优方案。

[本节为总结性内容，不直接分析具体文件]

## 附录：完整配置示例与使用建议
- USD 配置示例
  - 参考 UNITREE_GO2_CFG、UNITREE_B2_CFG、UNITREE_H1_CFG、UNITREE_G1_23DOF_CFG、UNITREE_G1_29DOF_CFG 等，均在 spawn 字段中使用 UnitreeUsdFileCfg，并设置 usd_path。
  - 示例路径：
    - [UNITREE_GO2_CFG.spawn:99-101](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L99-L101)
    - [UNITREE_B2_CFG.spawn:178-180](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L178-L180)
    - [UNITREE_H1_CFG.spawn:217-219](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L217-L219)
    - [UNITREE_G1_23DOF_CFG.spawn:302-304](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L302-L304)
    - [UNITREE_G1_29DOF_CFG.spawn:401-403](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L401-L403)
- URDF 配置示例
  - 参考各配置中被注释掉的 spawn=UnitreeUrdfFileCfg(...) 行，设置 asset_path 指向对应 URDF 文件。
  - 示例路径：
    - [UNITREE_GO2_CFG.URDF注释:96-98](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L96-L98)
    - [UNITREE_B2_CFG.URDF注释:175-177](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L175-L177)
    - [UNITREE_H1_CFG.URDF注释:214-216](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L214-L216)
    - [UNITREE_G1_23DOF_CFG.URDF注释:299-301](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L299-L301)
    - [UNITREE_G1_29DOF_CFG.URDF注释:398-400](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L398-L400)
- 使用 replace_asset 的示例
  - 在需要替换 URDF 时，调用 UnitreeUrdfFileCfg.replace_asset(meshes_dir, urdf_path)，确保 meshes_dir 与 urdf_path 正确。
  - 示例路径：
    - [replace_asset 方法:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)
- 任务环境引用示例
  - 在 RobotSceneCfg 中通过 ROBOT_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot") 设置场景路径。
  - 示例路径：
    - [RobotSceneCfg.robot 引用](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L65)

章节来源
- [unitree.py:96-101](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L96-L101)
- [unitree.py:175-180](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L175-L180)
- [unitree.py:214-219](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L214-L219)
- [unitree.py:299-304](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L299-L304)
- [unitree.py:398-403](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L398-L403)
- [unitree.py:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)
- [velocity_env_cfg.py:65](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L65)