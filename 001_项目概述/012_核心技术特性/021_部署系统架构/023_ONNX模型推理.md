# ONNX模型推理

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [State_RLBase.cpp](file://deploy/robots/g1_29dof/src/State_RLBase.cpp)
- [algorithms.h](file://deploy/include/isaaclab/algorithms/algorithms.h)
- [main.cpp](file://deploy/robots/g1_29dof/main.cpp)
- [State_RLBase.h](file://deploy/include/FSM/State_RLBase.h)
- [param.h](file://deploy/include/param.h)
- [manager_based_rl_env.h](file://deploy/include/isaaclab/envs/manager_based_rl_env.h)
- [export_deploy_cfg.py](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py)
- [deploy.yaml](file://deploy/robots/g1_29dof/config/policy/velocity/v0/params/deploy.yaml)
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
本文件为 Unitree RL Lab 的 ONNX 模型推理系统提供综合文档，覆盖以下方面：
- ONNX Runtime 集成与初始化流程（会话创建、模型加载、内存管理）
- 算法接口抽象与具体实现（输入输出张量处理、数据格式转换）
- 策略网络推理优化（批处理、异步推理、内存池管理）
- 与 C++ 部署控制器的集成（数据同步、实时性保证）
- 模型导出、验证与部署全流程指南
- 性能调优建议与常见问题排查方法

## 项目结构
本项目在 Python 侧负责环境配置与策略导出，C++ 侧负责运行时推理与控制闭环。关键路径如下：
- Python 导出脚本将训练好的策略导出为 ONNX 模型与部署配置文件 deploy.yaml
- C++ 控制器通过 FSM 状态机驱动策略运行，使用 ManagerBasedRLEnv 组织观测与动作管线，并通过 OrtRunner 调用 ONNX Runtime 执行推理

```mermaid
graph TB
subgraph "Python 导出"
PY_EXPORT["export_deploy_cfg.py<br/>生成 deploy.yaml"]
PY_ENV["ManagerBasedRLEnvCfg<br/>任务与环境配置"]
end
subgraph "C++ 部署"
MAIN["main.cpp<br/>程序入口与DDS初始化"]
PARAM["param.h<br/>参数解析与日志"]
FSM["State_RLBase.h/.cpp<br/>FSM状态与策略线程"]
ENV["manager_based_rl_env.h<br/>观测/动作管理器"]
ALG["algorithms.h<br/>OrtRunner(ONNX Runtime)"]
CFG["deploy.yaml<br/>关节映射/步长/观测/动作配置"]
end
PY_EXPORT --> CFG
MAIN --> PARAM
MAIN --> FSM
FSM --> ENV
ENV --> ALG
ENV --> CFG
```

**图表来源** 
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [deploy.yaml:1-66](file://deploy/robots/g1_29dof/config/policy/velocity/v0/params/deploy.yaml#L1-L66)

**章节来源**
- [README.md:88-141](file://README.md#L88-L141)

## 核心组件
- OrtRunner（ONNX Runtime 封装）
  - 负责会话创建、图优化、输入/输出名称与形状推断、张量构造与推理执行
  - 线程安全地返回动作向量
- ManagerBasedRLEnv（环境编排）
  - 解析 deploy.yaml，构建观测与动作管理器，按 step_dt 推进仿真并调用算法
- State_RLBase（FSM 策略状态）
  - 启动独立策略线程，周期性执行 reset/step，确保实时节拍
- main.cpp（控制器入口）
  - 初始化 DDS、机器人连接、FSM 状态机，进入控制循环
- param.h（参数与日志）
  - 命令行参数解析、配置文件加载、日志初始化
- export_deploy_cfg.py（部署配置导出）
  - 从训练环境导出关节映射、步长、刚度/阻尼、默认位置、命令范围、动作与观测配置到 deploy.yaml

**章节来源**
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)

## 架构总览
下图展示了从策略导出到 C++ 推理控制的端到端流程。

```mermaid
sequenceDiagram
participant Train as "训练环境(Python)"
participant Export as "导出脚本<br/>export_deploy_cfg.py"
participant File as "deploy.yaml / policy.onnx"
participant Main as "main.cpp"
participant FSM as "State_RLBase"
participant Env as "ManagerBasedRLEnv"
participant Alg as "OrtRunner"
participant RT as "ONNX Runtime"
Train->>Export : 运行导出
Export-->>File : 生成 deploy.yaml
Note over File : 包含关节映射、步长、观测/动作配置
Main->>FSM : 初始化FSM状态
FSM->>Env : 构造环境(读取deploy.yaml)
FSM->>Alg : 构造OrtRunner(加载policy.onnx)
loop 每步
FSM->>Env : step()
Env->>Env : 观测计算
Env->>Alg : act(obs)
Alg->>RT : Run(input_tensors, output_names)
RT-->>Alg : 输出张量
Alg-->>Env : 动作向量
Env->>Env : 动作处理
end
```

**图表来源** 
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

## 详细组件分析

### OrtRunner（ONNX Runtime 封装）
- 初始化
  - 创建 Ort::Env 与 SessionOptions，启用扩展图优化
  - 加载 ONNX 模型，获取输入/输出名称与形状，预分配 action 缓冲区
- 推理
  - 校验观测键名完整性
  - 基于 CPU MemoryInfo 构造输入张量，调用 session.Run 执行推理
  - 拷贝输出数据至内部 action 缓冲，加锁后返回
- 内存与并发
  - 使用 std::mutex 保护动作访问
  - 输入张量由 Ort::Value 管理，避免手动内存泄漏

```mermaid
classDiagram
class Algorithms {
+act(obs) vector<float>
+get_action() vector<float>
-action_mtx_ : mutex
-action : vector<float>
}
class OrtRunner {
-env : Ort : : Env
-session_options : SessionOptions
-session : unique_ptr<Session>
-allocator : AllocatorWithDefaultOptions
-input_names : vector<const char*>
-output_names : vector<const char*>
-input_shapes : vector<vector<int64_t>>
-input_sizes : vector<int64_t>
-output_shape : vector<int64_t>
+act(obs) vector<float>
}
Algorithms <|-- OrtRunner : "继承"
```

**图表来源** 
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)

**章节来源**
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)

### ManagerBasedRLEnv（环境与算法编排）
- 构造函数
  - 解析 deploy.yaml：step_dt、joint_ids_map、刚度/阻尼、默认关节角
  - 初始化 ActionManager 与 ObservationManager
- 步进
  - 更新机器人状态，计算观测，调用 alg->act(obs)，处理动作
- 重置
  - 重置全局相位、回合长度，重设机器人与管理器

```mermaid
flowchart TD
Start(["step()"]) --> UpdateRobot["更新机器人状态"]
UpdateRobot --> ComputeObs["计算观测"]
ComputeObs --> CallAct["alg.act(obs)"]
CallAct --> ProcessAction["动作管理器处理动作"]
ProcessAction --> End(["返回"])
```

**图表来源** 
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)

**章节来源**
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)

### State_RLBase（FSM 策略状态与线程调度）
- 进入状态
  - 设置关节刚度/阻尼等参数
  - 启动策略线程，按 step_dt 周期执行 reset/step
- 退出状态
  - 停止线程并等待结束
- run()
  - 将动作写入底层电机命令

```mermaid
sequenceDiagram
participant FSM as "State_RLBase"
participant Thread as "策略线程"
participant Env as "ManagerBasedRLEnv"
participant Alg as "OrtRunner"
FSM->>Thread : 启动线程
loop 每步
Thread->>Env : reset()/step()
Env->>Alg : act(obs)
Alg-->>Env : action
Env-->>Thread : 完成一步
Thread->>Thread : sleep_until(dt)
end
FSM->>Thread : 停止线程
```

**图表来源** 
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)

**章节来源**
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [State_RLBase.cpp:1-61](file://deploy/robots/g1_29dof/src/State_RLBase.cpp#L1-L61)

### main.cpp（控制器入口与DDS）
- 初始化 DDS 通道与机器人连接
- 检查机器人类型匹配
- 初始化 FSM 并开始状态机

**章节来源**
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

### param.h（参数与日志）
- 解析命令行参数（网络接口、日志开关等）
- 加载 config.yaml，定位策略目录（自动选择最新带 exported 的目录）
- 初始化 spdlog 日志

**章节来源**
- [param.h:1-164](file://deploy/include/param.h#L1-L164)

### export_deploy_cfg.py（部署配置导出）
- 导出关节映射、步长、刚度/阻尼、默认位置
- 导出命令范围、动作项（缩放/裁剪/偏移/关节ID）、观测项（缩放/裁剪/历史长度）
- 保存为 params/deploy.yaml

**章节来源**
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)

### deploy.yaml（部署配置示例）
- 关键字段
  - joint_ids_map：SDK 关节顺序映射
  - step_dt：控制步长
  - stiffness/damping/default_joint_pos：关节参数
  - commands.base_velocity.ranges：速度指令范围
  - actions.*：动作项配置（scale/clip/offset/joint_ids）
  - observations.*：观测项配置（scale/clip/history_length）

**章节来源**
- [deploy.yaml:1-66](file://deploy/robots/g1_29dof/config/policy/velocity/v0/params/deploy.yaml#L1-L66)

## 依赖关系分析
- OrtRunner 依赖 ONNX Runtime C++ API
- ManagerBasedRLEnv 依赖 YAML 配置、Articulation、ObservationManager、ActionManager、Algorithms
- State_RLBase 依赖 FSMState、ManagerBasedRLEnv、底层关节动作/终止条件
- main.cpp 依赖 DDS、FSM、param 工具

```mermaid
graph LR
ORT["ONNX Runtime C++ API"] --> ALG["OrtRunner"]
YAML["YAML 配置"] --> ENV["ManagerBasedRLEnv"]
ART["Articulation"] --> ENV
OBS["ObservationManager"] --> ENV
ACT["ActionManager"] --> ENV
ALG --> ENV
FSM["FSMState"] --> STATE["State_RLBase"]
STATE --> ENV
MAIN["main.cpp"] --> FSM
```

**图表来源** 
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

**章节来源**
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [manager_based_rl_env.h:1-80](file://deploy/include/isaaclab/envs/manager_based_rl_env.h#L1-L80)
- [State_RLBase.h:1-67](file://deploy/include/FSM/State_RLBase.h#L1-L67)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

## 性能考虑
- 图优化
  - 已启用扩展图优化级别，有助于算子融合与常量折叠
- 内存管理
  - 使用 Ort::MemoryInfo::CreateCpu 与 Ort::Value 管理张量生命周期，减少手动内存开销
  - 动作缓冲预分配，避免频繁分配
- 异步推理
  - 策略线程以固定步长推进，降低主循环抖动
- 批处理
  - 当前实现为单样本推理；如需提升吞吐，可在 OrtRunner 中扩展 batch 维度并在输入构造时批量填充
- I/O 与序列化
  - 观测/动作向量的连续内存布局可避免额外拷贝
- 硬件亲和
  - 若需 GPU/DirectML 加速，可替换 Ort::MemoryInfo 与 Provider Options

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 输入名称缺失
  - 现象：抛出“输入名称未在观测中找到”异常
  - 排查：核对 deploy.yaml 中的 observations 键名与策略期望一致
- 模型路径错误
  - 现象：无法加载 policy.onnx
  - 排查：确认策略目录解析逻辑与 exported 文件夹存在
- DDS 通信冲突
  - 现象：低层通道被占用或超时
  - 排查：关闭其他进程占用的通道，检查网络接口参数
- 实时性不足
  - 现象：控制抖动或延迟
  - 排查：检查策略线程 sleep 精度、系统负载、CPU 亲和与中断频率
- 配置不一致
  - 现象：关节映射或步长不匹配导致异常
  - 排查：重新导出 deploy.yaml，确保与训练环境一致

**章节来源**
- [algorithms.h:1-108](file://deploy/include/isaaclab/algorithms/algorithms.h#L1-L108)
- [param.h:1-164](file://deploy/include/param.h#L1-L164)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)

## 结论
该 ONNX 推理系统在 C++ 侧通过 OrtRunner 封装 ONNX Runtime，结合 ManagerBasedRLEnv 的组织化观测/动作管线与 State_RLBase 的定时策略线程，实现了稳定、可扩展的策略部署。配合 Python 侧的导出脚本，形成从训练到部署的完整闭环。通过图优化、内存管理与异步推理等手段，可在资源受限的嵌入式平台上获得良好的实时性与稳定性。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 模型导出、验证与部署流程
- 导出
  - 使用 export_deploy_cfg.py 从训练环境导出 deploy.yaml 与 policy.onnx
- 验证
  - 在 Mujoco 中进行 sim2sim 验证，确保策略行为符合预期
- 部署
  - 编译 C++ 控制器，配置 DDS 网络接口，启动 FSM 状态机
  - 通过手柄或命令切换至策略模式，观察机器人响应

**章节来源**
- [README.md:88-141](file://README.md#L88-L141)
- [export_deploy_cfg.py:1-118](file://source/unitree_rl_lab/unitree_rl_lab/utils/export_deploy_cfg.py#L1-L118)
- [main.cpp:1-62](file://deploy/robots/g1_29dof/main.cpp#L1-L62)