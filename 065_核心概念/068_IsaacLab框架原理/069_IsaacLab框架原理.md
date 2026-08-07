# IsaacLab框架原理

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [unitree.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py)
- [unitree_actuators.py](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py)
- [velocity_env_cfg.py（Go2）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py)
- [velocity_env_cfg.py（G1 29DOF）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py)
- [observations.py（MDP观测）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py)
- [rewards.py（奖励函数）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py)
- [velocity_command.py（速度指令）](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/commands/velocity_command.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置示例与使用要点](#附录配置示例与使用要点)

## 简介
本仓库基于IsaacLab构建，提供面向宇树机器人的强化学习环境，支持Go2、H1与G1-29dof等机型。文档聚焦IsaacLab在该项目中的核心原理与架构设计，包括：
- USD与URDF模型格式在仿真中的作用与加载方式
- ArticulationCfg的配置机制与参数含义
- 物理引擎集成（刚体动力学、关节约束、接触检测）
- 传感器配置与使用（IMU、力传感器、视觉传感器）
- 执行器模型（理想PD控制器与隐式执行器模型）
- 场景管理与环境初始化流程
- 不同机器人模型的配置示例

## 项目结构
该仓库采用“任务+资产+工具”的分层组织方式：
- assets/robots：机器人资产与执行器配置（USD/URDF路径、初始位姿、关节映射、执行器参数）
- tasks/locomotion： locomotion任务的场景、命令、观测、奖励、终止条件、事件与课程表
- tasks/mimic：模仿学习任务相关配置
- scripts：训练/推理脚本与工具
- deploy：部署与控制程序（C++）

```mermaid
graph TB
subgraph "资产与执行器"
A["unitree.py<br/>机器人ArticulationCfg"]
B["unitree_actuators.py<br/>UnitreeActuator与默认PD/隐式执行器"]
end
subgraph "任务与环境"
C["Go2 velocity_env_cfg.py"]
D["G1 29DOF velocity_env_cfg.py"]
E["MDP: observations/rewards/commands"]
end
subgraph "仿真与渲染"
F["IsaacLab/IsaacSim<br/>PhysX/USD/URDF"]
end
A --> C
A --> D
B --> A
C --> E
D --> E
C --> F
D --> F
```

图表来源
- [unitree.py:24-72](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L72)
- [unitree_actuators.py:11-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L11-L120)
- [velocity_env_cfg.py（Go2）:68-112](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L112)
- [velocity_env_cfg.py（G1 29DOF）:41-85](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L41-L85)

章节来源
- [README.md:23-86](file://README.md#L23-L86)
- [unitree.py:24-72](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L72)

## 核心组件
- 机器人资产配置（ArticulationCfg）
  - 定义机器人USD/URDF路径、初始状态、关节名称到SDK的映射、执行器组与参数
- 执行器模型
  - 理想PD控制器（IdealPDActuatorCfg）：直接位置/速度/力矩控制
  - 隐式执行器模型（ImplicitActuatorCfg）：考虑惯量、刚度、阻尼与摩擦
  - Unitree定制执行器（UnitreeActuator）：带扭矩-速度曲线与摩擦模型
- 环境与MDP
  - 场景（地形、灯光、传感器）、命令（速度指令）、观测（本体角速度、重力投影、关节相对位姿/速度、指令、上一动作等）、奖励（跟踪误差、能耗、滑移、步态一致性等）、终止条件（超时、姿态异常、非法接触）
- 传感器
  - 接触传感器（ContactSensor）：统计足端接触力、离地时间
  - 高度扫描仪（RayCaster）：网格扫描地面高度
  - IMU：通过观测项获取本体角速度与投影重力

章节来源
- [unitree.py:95-510](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L95-L510)
- [unitree_actuators.py:11-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L11-L120)
- [velocity_env_cfg.py（Go2）:68-112](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L112)
- [velocity_env_cfg.py（G1 29DOF）:68-85](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L68-L85)
- [observations.py（MDP观测）:10-20](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/observations.py#L10-L20)
- [rewards.py（奖励函数）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)
- [velocity_command.py（速度指令）:9-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/commands/velocity_command.py#L9-L12)

## 架构总览
下图展示从环境配置到仿真执行的端到端流程，以及关键模块间的依赖关系。

```mermaid
sequenceDiagram
participant User as "用户/训练脚本"
participant EnvCfg as "环境配置(RobotEnvCfg)"
participant Scene as "场景(InteractiveSceneCfg)"
participant Robot as "机器人(ArticulationCfg)"
participant Actuators as "执行器(IdealPD/Implicit/Unitree)"
participant Sensors as "传感器(Contact/RayCaster)"
participant MDP as "MDP(命令/观测/奖励/终止)"
participant PhysX as "物理引擎(PhysX)"
User->>EnvCfg : 实例化并post_init()
EnvCfg->>Scene : 创建地形/灯光/传感器
EnvCfg->>Robot : 替换prim_path并加载USD/URDF
Robot->>Actuators : 绑定关节名表达式与参数
EnvCfg->>Sensors : 设置更新周期与历史长度
EnvCfg->>MDP : 注册命令/观测/奖励/终止
loop 每步仿真
MDP->>Sensors : 读取接触/高度数据
MDP->>Robot : 读取关节位姿/速度/力
MDP-->>User : 输出观测
User-->>MDP : 生成动作
MDP->>Actuators : 计算期望力矩
Actuators->>PhysX : 施加关节力矩
PhysX-->>Sensors : 更新接触/碰撞
PhysX-->>Robot : 更新状态
end
```

图表来源
- [velocity_env_cfg.py（Go2）:367-406](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L406)
- [velocity_env_cfg.py（G1 29DOF）:358-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L396)
- [unitree.py:95-510](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L95-L510)
- [unitree_actuators.py:56-89](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L56-L89)

## 详细组件分析

### 机器人资产与ArticulationCfg配置机制
- 作用
  - 统一描述机器人几何（USD/URDF）、初始位姿、关节到SDK命名映射、执行器分组与参数
- 关键参数
  - spawn：UsdFileCfg或UrdfFileCfg，指定模型路径与导入选项
  - init_state：初始位置、关节角度/速度
  - actuators：按joint_names_expr分组，为不同关节族配置执行器类型与参数
  - joint_sdk_names：用于与外部SDK/通信层对齐的关节顺序
  - soft_joint_pos_limit_factor：软限位比例
- URDF vs USD
  - USD：推荐，直接加载预构建的USD资产，性能更优
  - URDF：支持自动转换，可替换圆柱为胶囊体，便于碰撞优化；可通过replace_asset将原始URDF复制到临时目录避免修改原文件

```mermaid
classDiagram
class UnitreeArticulationCfg {
+str[] joint_sdk_names
+float soft_joint_pos_limit_factor
+spawn UsdFileCfg|UrdfFileCfg
+init_state InitialStateCfg
+actuators dict
}
class UnitreeUsdFileCfg {
+string usd_path
+RigidBodyPropertiesCfg rigid_props
+ArticulationRootPropertiesCfg articulation_props
+bool activate_contact_sensors
}
class UnitreeUrdfFileCfg {
+string asset_path
+bool fix_base
+bool replace_cylinders_with_capsules
+JointDriveCfg joint_drive
+RigidBodyPropertiesCfg rigid_props
+ArticulationRootPropertiesCfg articulation_props
+replace_asset(meshes_dir, urdf_path)
}
UnitreeArticulationCfg --> UnitreeUsdFileCfg : "可选"
UnitreeArticulationCfg --> UnitreeUrdfFileCfg : "可选"
```

图表来源
- [unitree.py:24-72](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L24-L72)

章节来源
- [unitree.py:95-510](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L95-L510)

### 执行器模型：理想PD与隐式执行器
- 理想PD控制器（IdealPDActuatorCfg）
  - 直接对关节施加PD控制，适合快速原型与简化建模
  - 支持按关节名表达式配置不同的刚度/阻尼/限幅
- 隐式执行器模型（ImplicitActuatorCfg）
  - 引入转动惯量（armature）、刚度、阻尼，更接近真实电机特性
  - 适用于高保真仿真与策略迁移
- Unitree定制执行器（UnitreeActuator）
  - 基于DelayedPDActuator扩展，实现扭矩-速度曲线与摩擦模型
  - 根据速度方向与大小动态限制最大力矩，并叠加静/动摩擦

```mermaid
flowchart TD
Start(["输入: 控制动作, 关节位姿, 关节速度"]) --> PD["理想PD计算期望力矩"]
PD --> Implicit{"是否使用隐式执行器?"}
Implicit --> |是| ApplyImplicit["应用惯量/刚度/阻尼"]
Implicit --> |否| SkipImplicit["跳过隐式修正"]
ApplyImplicit --> Clip["按扭矩-速度曲线裁剪力矩"]
SkipImplicit --> Clip
Clip --> Friction["叠加静/动摩擦模型"]
Friction --> Output["输出关节力矩"]
```

图表来源
- [unitree_actuators.py:56-89](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L56-L89)
- [unitree_actuators.py:91-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L91-L120)

章节来源
- [unitree_actuators.py:11-120](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L11-L120)
- [unitree.py:131-211](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L131-L211)

### 物理引擎集成：刚体动力学、关节约束与接触检测
- 刚体属性
  - 禁用/启用重力、线性/角阻尼、最大线/角速度、穿透速度上限
- 关节根属性
  - 自碰撞开关、求解器迭代次数（位置/速度）
- 接触检测
  - ContactSensor记录净力、接触时间与离地时间，用于奖励与终止
- 传感器更新周期
  - 接触传感器以物理步长更新，高度扫描仪按decimation*dt更新

```mermaid
flowchart TD
Init["初始化刚体/关节属性"] --> Step["物理步进(PhysX)"]
Step --> Contact["接触检测(ContactSensor)"]
Contact --> Rewards["奖励/终止计算"]
Step --> State["更新关节/刚体状态"]
State --> Observations["观测提取(IMU/关节/指令)"]
Rewards --> NextStep["下一步控制"]
Observations --> NextStep
```

图表来源
- [unitree.py:34-72](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L34-L72)
- [velocity_env_cfg.py（Go2）:382-406](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L382-L406)
- [velocity_env_cfg.py（G1 29DOF）:373-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L373-L396)

章节来源
- [unitree.py:34-72](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L34-L72)
- [velocity_env_cfg.py（Go2）:382-406](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L382-L406)
- [velocity_env_cfg.py（G1 29DOF）:373-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L373-L396)

### 传感器配置与使用
- 接触传感器（ContactSensorCfg）
  - 配置主体路径、历史长度、是否追踪离地时间
  - 用于脚端接触奖励、滑移惩罚、非法接触终止
- 高度扫描仪（RayCasterCfg）
  - 网格模式扫描地面高度，可用于地形感知或作为观测
- IMU
  - 通过观测项base_ang_vel与projected_gravity间接获得

```mermaid
classDiagram
class ContactSensorCfg {
+string prim_path
+int history_length
+bool track_air_time
}
class RayCasterCfg {
+string prim_path
+OffsetCfg offset
+string ray_alignment
+GridPatternCfg pattern_cfg
+list mesh_prim_paths
}
class ObservationsCfg {
+PolicyCfg policy
+CriticCfg critic
}
ContactSensorCfg <.. ObservationsCfg : "被观测/奖励使用"
RayCasterCfg <.. ObservationsCfg : "可选观测"
```

图表来源
- [velocity_env_cfg.py（Go2）:96-104](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L96-L104)
- [velocity_env_cfg.py（G1 29DOF）:68-76](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L68-L76)

章节来源
- [velocity_env_cfg.py（Go2）:96-104](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L96-L104)
- [velocity_env_cfg.py（G1 29DOF）:68-76](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L68-L76)

### 场景管理与环境初始化流程
- 场景（RobotSceneCfg）
  - 地形生成器（TerrainGeneratorCfg）：尺寸、边界、子地形分布、难度范围
  - 物理材质与视觉材质：摩擦/恢复系数、纹理映射
  - 机器人实例化：替换prim_path到环境命名空间
  - 传感器与灯光：高度扫描仪、接触传感器、天光
- 环境（RobotEnvCfg）
  - 设置decimation、episode_length_s、sim.dt、render_interval
  - 同步传感器更新周期与物理步长
  - 课程表（Curriculum）：地形等级、速度指令等级

```mermaid
flowchart TD
A["定义RobotSceneCfg"] --> B["创建地形/材质/灯光"]
B --> C["实例化机器人ArticulationCfg"]
C --> D["注册传感器(Contact/RayCaster)"]
D --> E["定义RobotEnvCfg并post_init()"]
E --> F["设置仿真步长/渲染间隔/传感器周期"]
F --> G["启用课程表(地形/指令难度)"]
```

图表来源
- [velocity_env_cfg.py（Go2）:68-112](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L112)
- [velocity_env_cfg.py（Go2）:367-406](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L367-L406)
- [velocity_env_cfg.py（G1 29DOF）:41-85](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L41-L85)
- [velocity_env_cfg.py（G1 29DOF）:358-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L358-L396)

章节来源
- [velocity_env_cfg.py（Go2）:68-112](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L68-L112)
- [velocity_env_cfg.py（G1 29DOF）:41-85](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L41-L85)

### 命令、观测与奖励
- 命令（CommandsCfg）
  - UniformLevelVelocityCommandCfg：水平线速度与角速度指令，支持范围与极限范围
- 观测（ObservationsCfg）
  - 策略观测：本体角速度、投影重力、指令、关节相对位姿/速度、上一动作
  - 评论家观测：额外包含线速度、关节力矩等特权信息
- 奖励（RewardsCfg）
  - 任务跟踪：XY线速度、Z轴角速度
  - 本体与关节：能量、加速度/速度/力矩正则、位置限制
  - 足端：离地时间方差、滑移、步态一致性、抬脚高度
  - 其他：非期望接触惩罚、姿态平正度

```mermaid
sequenceDiagram
participant Env as "环境"
participant Cmd as "命令管理器"
participant Obs as "观测器"
participant Rew as "奖励器"
participant Act as "执行器"
Env->>Cmd : 生成速度指令
Env->>Obs : 采集本体/关节/传感器数据
Obs-->>Env : 返回观测向量
Env->>Rew : 计算奖励(跟踪/能耗/滑移/步态)
Env->>Act : 应用动作(关节位置/力矩)
Act-->>Env : 更新物理状态
```

图表来源
- [velocity_command.py（速度指令）:9-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/commands/velocity_command.py#L9-L12)
- [velocity_env_cfg.py（Go2）:188-212](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L188-L212)
- [velocity_env_cfg.py（Go2）:214-266](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L214-L266)
- [velocity_env_cfg.py（Go2）:268-344](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L268-L344)
- [rewards.py（奖励函数）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)

章节来源
- [velocity_command.py（速度指令）:9-12](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/commands/velocity_command.py#L9-L12)
- [velocity_env_cfg.py（Go2）:188-344](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L188-L344)
- [rewards.py（奖励函数）:22-226](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L22-L226)

## 依赖关系分析
- 资产与执行器
  - unitree.py依赖isaaclab.actuators与isaaclab.assets.articulation
  - unitree_actuators.py依赖isaaclab.actuators.DelayedPDActuator
- 任务与环境
  - velocity_env_cfg.py依赖isaaclab.sensors、terrains、managers与mdp模块
  - mdp.rewards与observations依赖isaaclab.assets、sensors与math工具
- 外部资源
  - USD/URDF模型路径由UNITREE_MODEL_DIR/UNITREE_ROS_DIR配置

```mermaid
graph LR
U["unitree.py"] --> IA["isaaclab.actuators"]
U --> AA["isaaclab.assets.articulation"]
UA["unitree_actuators.py"] --> IDPA["isaaclab.actuators.DelayedPDActuator"]
VGo2["Go2 velocity_env_cfg.py"] --> S["isaaclab.sensors"]
VGo2 --> T["isaaclab.terrains"]
VGo2 --> M["isaaclab.managers"]
VGo2 --> MD["isaaclab.envs.mdp"]
VG1["G1 velocity_env_cfg.py"] --> S
VG1 --> T
VG1 --> M
VG1 --> MD
R["rewards.py"] --> A["isaaclab.assets"]
R --> SS["isaaclab.sensors"]
```

图表来源
- [unitree.py:13-18](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L13-L18)
- [unitree_actuators.py:1-8](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L8)
- [velocity_env_cfg.py（Go2）:1-22](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L22)
- [velocity_env_cfg.py（G1 29DOF）:1-22](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L22)
- [rewards.py（奖励函数）:1-16](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L16)

章节来源
- [unitree.py:13-18](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L13-L18)
- [unitree_actuators.py:1-8](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree_actuators.py#L1-L8)
- [velocity_env_cfg.py（Go2）:1-22](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L1-L22)
- [velocity_env_cfg.py（G1 29DOF）:1-22](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L1-L22)
- [rewards.py（奖励函数）:1-16](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/mdp/rewards.py#L1-L16)

## 性能考量
- 物理求解器迭代次数：位置/速度迭代影响稳定性与精度，需权衡仿真速度
- GPU刚性补丁数量：合理设置physx.gpu_max_rigid_patch_count以提升大规模并行效率
- 传感器更新频率：接触传感器按物理步长更新，高度扫描仪按decimation*dt更新，避免过高频率造成瓶颈
- 地形复杂度：子地形种类与分辨率影响碰撞检测开销
- 执行器模型选择：理想PD更快但保真度低；隐式执行器更贴近真实但计算成本更高

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 模型路径错误
  - 检查UNITREE_MODEL_DIR或UNITREE_ROS_DIR是否正确指向USD/URDF目录
- URDF转换问题
  - 确认replace_asset生成的临时路径存在且可读；确保URDF中mesh引用在同一层级
- 接触传感器无数据
  - 确认track_air_time已启用；检查body_names正则匹配是否正确
- 仿真不稳定
  - 调整solver_position_iteration_count/solver_velocity_iteration_count；降低max_depenetration_velocity
- 奖励异常
  - 检查传感器历史长度与更新时间是否与物理步长一致；核对关节名表达式与SceneEntityCfg

章节来源
- [unitree.py:73-91](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L73-L91)
- [velocity_env_cfg.py（Go2）:382-406](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L382-L406)
- [velocity_env_cfg.py（G1 29DOF）:373-396](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L373-L396)

## 结论
本项目基于IsaacLab构建了高保真的宇树机器人强化学习环境，通过灵活的ArticulationCfg与多种执行器模型，结合丰富的传感器与MDP组件，实现了从USD/URDF加载、物理仿真到训练部署的完整闭环。合理的配置与调参可在仿真速度与保真度之间取得平衡，支撑策略学习与Sim2Real迁移。

[本节为总结性内容，不直接分析具体文件]

## 附录：配置示例与使用要点
- 使用USD模型（推荐）
  - 在unitree.py中设置UNITREE_MODEL_DIR，并在各机器人配置中使用UnitreeUsdFileCfg指定usd_path
- 使用URDF模型（IsaacSim >= 5.0）
  - 在unitree.py中设置UNITREE_ROS_DIR，并使用UnitreeUrdfFileCfg；必要时调用replace_asset将URDF复制到临时目录
- 传感器配置
  - 接触传感器：设置prim_path与track_air_time，用于足端接触奖励与终止
  - 高度扫描仪：配置网格分辨率与扫描区域，作为观测或地形感知
- 执行器选择
  - 快速原型：IdealPDActuatorCfg；高保真：ImplicitActuatorCfg；定制特性：UnitreeActuatorCfg
- 环境初始化
  - 设置decimation、sim.dt、sensor.update_period；启用课程表提升训练效率

章节来源
- [README.md:40-63](file://README.md#L40-L63)
- [unitree.py:20-22](file://source/unitree_rl_lab/unitree_rl_lab/assets/robots/unitree.py#L20-L22)
- [velocity_env_cfg.py（Go2）:96-104](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/go2/velocity_env_cfg.py#L96-L104)
- [velocity_env_cfg.py（G1 29DOF）:68-76](file://source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/velocity_env_cfg.py#L68-L76)