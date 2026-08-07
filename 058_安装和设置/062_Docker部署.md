# Docker部署

<cite>
**本文引用的文件**   
- [Dockerfile](file://docker/Dockerfile)
- [docker-compose.yaml](file://docker/docker-compose.yaml)
- [.dockerignore](file://.dockerignore)
- [README.md](file://README.md)
- [unitree_rl_lab.sh](file://unitree_rl_lab.sh)
- [pyproject.toml（项目根）](file://pyproject.toml)
- [pyproject.toml（source/unitree_rl_lab）](file://source/unitree_rl_lab/pyproject.toml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向使用 Docker 与 Docker Compose 在本地或服务器环境快速部署 Unitree RL Lab 的用户。内容涵盖：
- Docker 与 Docker Compose 安装要求
- Dockerfile 构建流程与自定义选项
- docker-compose.yaml 配置说明（端口、卷挂载、环境变量、GPU 支持）
- 容器启动命令与参数说明
- 数据持久化最佳实践（模型与日志）
- 容器调试与问题诊断方法
- 多机器人同时运行的编排示例

本项目基于 IsaacLab，提供针对 Unitree Go2、H1、G1-29dof 等机器人的强化学习环境，并配套训练/推理脚本与部署工具链。

## 项目结构
与容器化相关的核心文件位于 docker 目录，配合 .dockerignore 控制镜像构建上下文；项目根目录的 README 和 shell 脚本用于任务列举、训练与推理入口。

```mermaid
graph TB
A["仓库根目录"] --> B["docker/"]
B --> B1["Dockerfile"]
B --> B2["docker-compose.yaml"]
A --> C[".dockerignore"]
A --> D["README.md"]
A --> E["unitree_rl_lab.sh"]
A --> F["pyproject.toml"]
A --> G["source/unitree_rl_lab/pyproject.toml"]
```

图表来源
- [Dockerfile](file://docker/Dockerfile)
- [docker-compose.yaml](file://docker/docker-compose.yaml)
- [.dockerignore](file://.dockerignore)
- [README.md](file://README.md)
- [unitree_rl_lab.sh](file://unitree_rl_lab.sh)
- [pyproject.toml（项目根）](file://pyproject.toml)
- [pyproject.toml（source/unitree_rl_lab）](file://source/unitree_rl_lab/pyproject.toml)

章节来源
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [.dockerignore:1-24](file://.dockerignore#L1-L24)
- [README.md:23-86](file://README.md#L23-L86)
- [unitree_rl_lab.sh:1-84](file://unitree_rl_lab.sh#L1-L84)
- [pyproject.toml（项目根）:1-86](file://pyproject.toml#L1-L86)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

## 核心组件
- Dockerfile：以 IsaacLab 基础镜像为基，复制项目源码到指定路径，并以可编辑模式安装 Python 包，工作目录设置为 /workspace。
- docker-compose.yaml：定义服务、构建参数、卷挂载、网络模式、环境变量与 GPU 设备预留，默认 entrypoint 为 bash，便于交互式调试。
- .dockerignore：排除 git、文档、日志、输出、缓存等非必要文件，减小构建上下文体积。
- unitree_rl_lab.sh：封装任务列举、训练与推理的快捷入口，内部调用 scripts/rsl_rl/train.py 与 play.py。
- pyproject.toml：声明 Python 版本与依赖，确保容器内运行环境与宿主一致。

章节来源
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [.dockerignore:1-24](file://.dockerignore#L1-L24)
- [unitree_rl_lab.sh:1-84](file://unitree_rl_lab.sh#L1-L84)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

## 架构总览
下图展示了从宿主机到容器的关键交互：Compose 根据 docker-compose.yaml 构建镜像并启动容器，将源码目录挂载进容器，设置环境变量与 GPU 设备，用户通过 bash 进入容器执行训练/推理。

```mermaid
sequenceDiagram
participant Host as "宿主机"
participant Compose as "Docker Compose"
participant Engine as "Docker 引擎"
participant Container as "容器(isaac-lab-template)"
participant FS as "文件系统(挂载)"
participant GPU as "NVIDIA GPU"
Host->>Compose : "docker compose up --build"
Compose->>Engine : "构建镜像(Dockerfile)"
Engine-->>Host : "镜像构建完成"
Compose->>Engine : "创建并启动容器"
Engine->>Container : "挂载源码目录到目标路径"
Engine->>Container : "注入环境变量(OMNI_KIT_ALLOW_ROOT=1)"
Engine->>Container : "预留GPU设备(nvidia)"
Container-->>Host : "bash 交互式终端就绪"
Host->>Container : "执行训练/推理命令"
Container->>FS : "读写模型/日志/输出"
Container->>GPU : "调用CUDA/GPU加速"
```

图表来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)

## 详细组件分析

### Dockerfile 构建过程与自定义选项
- 基础镜像：通过构建参数 ISAACLAB_BASE_IMAGE_ARG 指定 IsaacLab 基础镜像，便于切换不同版本的 IsaacSim/IsaacLab。
- 工作路径：通过 DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH_ARG 设定源码在容器内的目标路径，并将该路径设为环境变量，供后续步骤使用。
- 源码拷贝：将仓库根目录复制到目标路径，忽略规则由 .dockerignore 控制。
- 依赖安装：进入 source/unitree_rl_lab 并使用 pip install -e 进行可编辑安装，确保开发时修改即时生效。
- 工作目录：WORKDIR 设置为 /workspace，作为容器默认启动目录。

建议的自定义项
- 更换基础镜像：在 docker-compose.yaml 中调整 ISAACLAB_BASE_IMAGE 变量，或使用 build args 覆盖。
- 调整安装策略：如需预装系统级依赖，可在 RUN 层追加 apt 安装命令。
- 优化构建缓存：将固定依赖安装与源码拷贝分层，提升重复构建速度。

章节来源
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [.dockerignore:1-24](file://.dockerignore#L1-L24)

### docker-compose.yaml 配置说明
- 服务名与镜像：服务名为 isaac-lab-template，镜像名为 isaac-lab-template，容器名为 isaac-lab-template。
- 构建参数：
  - ISAACLAB_BASE_IMAGE_ARG=${ISAACLAB_BASE_IMAGE}：传入基础镜像名称。
  - DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH_ARG=${DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH}：传入源码在容器内的目标路径。
- 卷挂载：将宿主机 ../（仓库根）绑定挂载到容器内 ${DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH}，实现代码热更新与产物持久化。
- 网络模式：network_mode: host，使容器直接使用宿主网络栈，适合需要直连硬件或局域网通信的场景。
- 环境变量：通过 env_file 加载 .env.base，并设置 OMNI_KIT_ALLOW_ROOT=1 允许 root 运行。
- GPU 支持：deploy.resources.reservations.devices 使用 nvidia driver 预留所有 GPU 设备，启用 CUDA 加速。
- 入口与交互：entrypoint 为 bash，stdin_open 与 tty 开启交互式终端，便于调试。

端口映射
- 当前未显式暴露端口。若需对外提供服务（如 Web 界面），可在 services 下添加 ports 字段进行映射。

环境变量与配置文件
- 建议将 ISAACLAB_BASE_IMAGE、DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH 等变量集中管理于 .env.base，避免硬编码。

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)

### 构建上下文与忽略规则
.dockerignore 排除了以下常见非必需内容，显著减少构建上下文大小：
- Git 相关目录与文件
- 文档与日志输出（logs、runs、output、outputs、videos）
- 临时文件与缓存（__pycache__、*.egg-info、*.tmp）
- Isaac Sim 符号链接（_isaac_sim?）

这有助于加快镜像构建与分发效率。

章节来源
- [.dockerignore:1-24](file://.dockerignore#L1-L24)

### 训练与推理入口
unitree_rl_lab.sh 提供了便捷命令行接口：
- -i/--install：安装依赖并配置 conda 激活脚本。
- -l/--list：列出可用任务。
- -p/--play：执行推理（play）。
- -t/--train：执行训练（train），默认 headless。

这些脚本最终调用 scripts/rsl_rl/train.py 与 play.py，结合任务名自动补全功能，简化使用流程。

章节来源
- [unitree_rl_lab.sh:1-84](file://unitree_rl_lab.sh#L1-L84)
- [README.md:66-86](file://README.md#L66-L86)

### Python 环境与依赖
- 项目根 pyproject.toml 定义了代码风格与类型检查配置，Python 版本要求 3.10。
- source/unitree_rl_lab/pyproject.toml 声明了包名、版本与依赖（如 argcomplete），确保容器内环境一致性。

章节来源
- [pyproject.toml（项目根）:1-86](file://pyproject.toml#L1-L86)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

## 依赖关系分析
- 基础镜像依赖：IsaacLab/IsaacSim 提供的运行时与库。
- Python 依赖：argcomplete 等，由 pip install -e 安装。
- GPU/CUDA：通过 NVIDIA Container Toolkit 与 docker-compose 的 devices 预留实现。
- 文件系统：源码目录通过 bind mount 共享，产物（模型、日志）建议持久化到宿主机目录。

```mermaid
graph LR
Base["IsaacLab 基础镜像"] --> App["应用镜像(unitree_rl_lab)"]
App --> PyEnv["Python 环境(>=3.10)"]
App --> Deps["Python 依赖(argcomplete)"]
App --> GPU["NVIDIA GPU/CUDA"]
App --> FS["宿主机目录(源码/产物)"]
```

图表来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

## 性能考虑
- 构建缓存：将依赖安装与源码拷贝分步，利用 Docker 层缓存提升重复构建速度。
- 构建上下文：通过 .dockerignore 剔除大文件或无关目录，减少传输与解析开销。
- GPU 利用率：确保基础镜像包含正确的 CUDA/cuDNN 版本，并在容器中正确预留 GPU 设备。
- I/O 优化：将频繁读写的模型与日志目录挂载到高性能存储（如 NVMe），避免容器内临时目录瓶颈。

[本节为通用指导，不直接分析具体文件]

## 故障排除指南
常见问题与排查步骤：
- 无法访问 GPU
  - 确认已安装 NVIDIA Container Toolkit，且 docker-compose.yaml 中已预留 nvidia 设备。
  - 在容器内执行 nvidia-smi 验证驱动可见性。
- 权限问题
  - 若以 root 运行，确保 OMNI_KIT_ALLOW_ROOT=1 已设置。
  - 检查挂载目录权限，必要时在宿主机调整 chmod/chown。
- 网络连通性
  - network_mode: host 模式下，容器与宿主共享网络栈；如需端口映射，请在 services 下添加 ports。
- 依赖缺失
  - 重新构建镜像并确保 pip install -e 成功；检查 Python 版本是否满足 >=3.10。
- 进入容器调试
  - 使用 docker compose exec isaac-lab-template bash 进入容器，查看日志与输出目录。
- 训练/推理失败
  - 使用 ./unitree_rl_lab.sh -l 列出任务，确认任务名正确；使用 -t 或 -p 参数执行对应脚本。

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [unitree_rl_lab.sh:1-84](file://unitree_rl_lab.sh#L1-L84)
- [README.md:66-86](file://README.md#L66-L86)

## 结论
通过 Docker 与 Docker Compose，Unitree RL Lab 可以在隔离环境中快速部署，支持 GPU 加速与源码热更新。合理配置基础镜像、构建参数、卷挂载与环境变量，可实现高效的训练与推理流程。遵循本文的最佳实践与故障排除建议，可显著提升部署稳定性与可维护性。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 安装要求
- Docker：建议使用较新版本，确保兼容性与性能。
- Docker Compose：v2 推荐，便于使用扩展语法与资源预留。
- NVIDIA Container Toolkit：用于在容器中访问 GPU 与 CUDA。
- Python 环境：容器内要求 Python >=3.10，依赖由 pip install -e 安装。

章节来源
- [pyproject.toml（项目根）:1-86](file://pyproject.toml#L1-L86)
- [pyproject.toml（source/unitree_rl_lab）:1-26](file://source/unitree_rl_lab/pyproject.toml#L1-L26)

### Dockerfile 构建流程详解
```mermaid
flowchart TD
Start(["开始构建"]) --> SetBase["设置基础镜像<br/>ISAACLAB_BASE_IMAGE_ARG"]
SetBase --> SetPath["设置源码路径变量<br/>DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH_ARG"]
SetPath --> CopySrc["复制源码到目标路径<br/>受 .dockerignore 控制"]
CopySrc --> InstallPip["进入 source/unitree_rl_lab<br/>pip install -e 安装依赖"]
InstallPip --> SetWorkdir["设置工作目录 /workspace"]
SetWorkdir --> End(["构建完成"])
```

图表来源
- [Dockerfile:1-22](file://docker/Dockerfile#L1-L22)
- [.dockerignore:1-24](file://.dockerignore#L1-L24)

### docker-compose.yaml 配置要点
- 环境变量：通过 env_file 加载 .env.base，统一配置基础镜像与路径。
- GPU 预留：devices 使用 nvidia driver 预留全部 GPU。
- 卷挂载：bind mount 源码目录，便于开发与调试。
- 网络模式：host 模式简化网络配置，适合直连硬件场景。
- 入口与交互：bash 作为 entrypoint，便于交互式调试。

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)

### 完整启动命令与参数说明
- 构建并启动：
  - docker compose up --build
- 进入容器：
  - docker compose exec isaac-lab-template bash
- 停止服务：
  - docker compose down
- 查看日志：
  - docker compose logs -f isaac-lab-template

参数说明
- --build：强制重建镜像。
- -f：指定 compose 文件（默认 docker-compose.yaml）。
- --env-file：指定环境变量文件（可通过 env_file 配置）。

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)

### GPU 与 CUDA 支持配置
- 确保宿主机已安装 NVIDIA 驱动与 CUDA 工具链。
- 安装 NVIDIA Container Toolkit，使 Docker 能识别 GPU。
- 在 docker-compose.yaml 中预留 nvidia 设备，容器内即可使用 CUDA。
- 在容器内执行 nvidia-smi 验证 GPU 可用性。

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)

### 数据持久化最佳实践
- 模型文件：将训练输出目录（如 logs/runs/output）挂载到宿主机，避免容器销毁后丢失。
- 日志文件：将日志目录挂载到宿主机，便于集中管理与分析。
- 源码目录：通过 bind mount 共享源码，实现热更新与增量构建。
- 建议目录结构：
  - 宿主机：~/unitree_rl_lab/models、~/unitree_rl_lab/logs
  - 容器内：${DOCKER_ISAACLAB_EXTENSION_TEMPLATE_PATH}/logs、.../output

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [.dockerignore:1-24](file://.dockerignore#L1-L24)

### 多机器人同时运行的编排示例
- 在 docker-compose.yaml 中定义多个服务实例，每个实例对应一个机器人进程。
- 为每个服务分配独立的环境变量（如 domain_id、robot 类型）、端口映射与卷路径，避免冲突。
- 示例思路：
  - 服务 g1_ctrl、go2_ctrl、h1_ctrl 分别运行不同机器人控制器。
  - 通过不同的端口映射与日志目录，实现并行运行与独立监控。

[本节为概念性编排指导，不直接分析具体文件]

### 容器调试与问题诊断
- 进入容器：
  - docker compose exec isaac-lab-template bash
- 查看进程与资源：
  - ps aux、top、nvidia-smi
- 检查环境变量：
  - env | grep -E "ISAAC|DOCKER|OMNI"
- 查看日志：
  - docker compose logs -f isaac-lab-template
  - 容器内查看日志目录（如 logs、runs、output）

章节来源
- [docker-compose.yaml:1-34](file://docker/docker-compose.yaml#L1-L34)
- [unitree_rl_lab.sh:1-84](file://unitree_rl_lab.sh#L1-L84)