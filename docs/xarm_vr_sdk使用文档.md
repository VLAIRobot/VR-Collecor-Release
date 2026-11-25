# X1 VR SDK 使用指南

## 1. 功能

SDK 通过 CAN 控制双臂、夹爪、腰 P/Y、头 P/Y；支持 VR 遥操作、LeRobot v3 数据采集、已录轨迹回放，以及本地 ACT checkpoint 的真机推理。训练和策略部署见[LeRobot训练与真机策略部署说明](LeRobot训练与策略部署说明.md)

发布 wheel 已包含预编译的 CAN 控制、MuJoCo IK、XR 通信、LeRobot recorder 与几何模块；目标机器正常使用无需重新编译。

## 2. SDK 包内结构

安装 wheel 后，SDK 位于当前 Python 环境的 `site-packages/`。可用下列命令确认实际安装位置：

```bash
python -c "import pathlib, xarm; print(pathlib.Path(xarm.__file__).parent)"
```

以 `1.2.0` 为例，`site-packages/` 中有同级的 `xarm/`（运行文件）与 `x1_vr_sdk-1.2.0.dist-info/`（安装元数据）。后者保存版本、文件清单和 `xarm` 命令入口信息，不包含控制逻辑。

```text
xarm/
├── __init__.py
├── cli.py
├── install.sh
├── configs/
│   └── default.yaml
├── ros2_nodes/
│   ├── hardware_node.py
│   ├── teleop_node.py
│   ├── recorder_node.py
│   ├── replay_node.py
│   └── policy_node.py
├── _hardware/
│   └── interface.cpython-310-x86_64-linux-gnu.so
├── _teleop/
│   ├── mujoco_ik.cpython-310-x86_64-linux-gnu.so
│   └── xr_client.cpython-310-x86_64-linux-gnu.so
├── _collection/
│   └── recorder.cpython-310-x86_64-linux-gnu.so
├── _utils/
│   └── geometry.cpython-310-x86_64-linux-gnu.so
├── _vendor/
│   ├── xarm_can.cpython-310-x86_64-linux-gnu.so
│   └── libPXREARobotSDK.so
└── assets/xarm/
    ├── scene.xml
    ├── xarm_bimanual.xml / .urdf
    ├── xarm_single.urdf
    └── meshes/visual/*.obj、meshes/collision/*.stl
```

### 各模块说明

| 位置 | 类型 | 职责 |
|---|---|---|
| `cli.py` | Python | `xarm install/init/check/collect/replay/policy` 命令分发与子进程编排。 |
| `install.sh` | Shell | 安装系统/Python 依赖、CAN 工具，并尝试配置 XR 本地后台服务。 |
| `configs/default.yaml` | YAML | `xarm init` 复制的默认模板；默认 20 维双臂、腰头和三相机。 |
| `ros2_nodes/hardware_node.py` | Python | 初始化 CAN/MIT 控制、前往初始位姿、订阅关节/夹爪/腰头目标并发布反馈。 |
| `ros2_nodes/teleop_node.py` | Python | 连接 XR、运行 VR 遥操作和 MuJoCo IK。 |
| `ros2_nodes/recorder_node.py` | Python | 创建 recorder ROS 2 节点并处理采集参数。 |
| `ros2_nodes/replay_node.py` | Python | 读取 LeRobot episode 的 `action`，用于 dry-run 或真机回放。 |
| `ros2_nodes/policy_node.py` | Python | 加载 ACT checkpoint，用实时 state/图像推理并发布关节目标。 |
| `_hardware/interface*.so` | Cython 二进制 | 双臂、夹爪、腰 P/Y、头 P/Y 的 CAN/MIT 控制接口。 |
| `_teleop/mujoco_ik*.so` | Cython 二进制 | MuJoCo 模型、正逆运动学、IK 任务与关节目标计算。 |
| `_teleop/xr_client*.so` | Cython 二进制 | 与 XR 后台服务通信，读取头显、手柄位姿与按键。 |
| `_collection/recorder*.so` | Cython 二进制 | 订阅观测/action/图像并写入 LeRobot v3 parquet 与视频。 |
| `_utils/geometry*.so` | Cython 二进制 | 四元数、坐标变换等几何计算。 |
| `_vendor/xarm_can*.so` | 原生二进制 | CAN 底层通信库，供硬件接口使用。 |
| `_vendor/libPXREARobotSDK.so` | 原生二进制 | XR 设备 SDK 运行时库，供 XR client 使用。 |
| `assets/xarm/` | 资源 | MuJoCo/URDF 机器人模型及显示、碰撞网格。 |

`ros2_nodes/*.py`、`cli.py` 和 YAML 是普通文本；`.so` 是编译后的二进制，不能直接编辑。文件名带 `cpython-310-x86_64-linux-gnu` 表示该 wheel 只适用于 Linux x86_64、CPython 3.10；ARM在另外目录中。

## 3. CLI 命令行工具

### 3.1 `xarm install` — 安装运行依赖

```bash
xarm install
```

安装 CAN 工具、Python 运行依赖，并尝试安装 `xarm-xr.service` 用户级 XR 后台服务。CAN 驱动或 XR 服务失败不会阻止其余 Python 依赖继续安装。

### 3.2 `xarm init` — 生成配置文件

```bash
xarm init --output my_config.yaml
```

生成默认 20 维双臂模板：双臂、腰 P/Y、头 P/Y 与胸部/左右腕三相机均启用；默认数据集 ID 为 `xarm/001_pick_and_place`。更改 schema、相机开关或分辨率时必须使用新的 `repo_id`。

### 3.3 `xarm setup-can` — 配置 CAN 接口

```bash
xarm setup-can --config my_config.yaml
```

需要 sudo。它根据 YAML 设置 `can1` 和 `can0` 为 CAN FD：仲裁速率 1 Mbps、数据速率 5 Mbps。`hardware_servo_rate_hz: 500` 是 MIT 控制频率，不是 CAN 数据速率。

### 3.4 `xarm check` — 检查环境

```bash
xarm check --config my_config.yaml
```

检查 YAML 所用 CAN 接口是否为 UP，以及 `xarm_can`、`xrobotoolkit_sdk`、`mink`、`mujoco`、`rclpy` 是否能导入。它不使能电机，也不验证 CAN ID、关节方向、相机话题或 XR 实际追踪。

### 3.5 `xarm collect` — 启动数据采集

```bash
xarm collect --config my_config.yaml
```

依次启动硬件、VR IK 和 recorder；任一节点退出时会停止链路并失能电机。

### 3.6 其他命令

| 命令 | 作用 |
|---|---|
| `xarm xr-check` | 读取一次头显位姿，检查 XR 追踪是否有效 |
| `xarm replay` | dry-run 或真机回放一条 LeRobot episode |
| `xarm policy` | dry-run 或真机运行本地 LeRobot ACT checkpoint |

## 4. 配置文件

### `robot`

| 字段 | 默认值 | 说明 |
|---|---:|---|
| `left_can` | `can1` | 左臂、左夹爪、腰 P/Y 共用接口 |
| `right_can` | `can0` | 右臂、右夹爪、头 P/Y 共用接口 |
| `hardware_servo_rate_hz` | `500` | MIT 控制频率，Hz |
| `observation_rate_hz` | `50` | 实际状态发布频率，Hz |
| `mit_profile` | `normal` | `fast`、`normal`、`smooth` 或 `custom` |
| `custom_arm_mit` | YAML 内置值 | 仅 custom 模式使用的双臂 J1 到 J7 kp/kd |
| `aux_mit` | YAML 内置值 | 腰和头四个轴的 kp/kd |
| `gripper_mode` | `force` | `force` 或 `position` |
| `gripper_max_closing_torque_nm` | `1.0` | force 模式闭合力矩软件上限，范围 0 到 10 Nm |
| `init_joint_pos_left/right` | YAML 内置值 | 双臂 7 关节初始位姿，rad |

首次测试夹爪力控建议从不超过 0.2 Nm 开始；默认 1.0 Nm 更适合已确认机构安全后的运行。

### `teleop`

| 字段 | 默认值 | 说明 |
|---|---:|---|
| `scale_factor` | `1.0` | VR 手柄位移映射倍率 |
| `one_euro_min_cutoff` | `2.0` | 基础滤波截止频率；更小更平滑也更慢 |
| `one_euro_beta` | `0.04` | 快速动作时的自适应滤波强度 |
| `one_euro_d_cutoff` | `1.5` | 速度估计滤波截止频率 |
| `waist_headset_filter_alpha` | `0.15` | 头显控制腰 P/Y 的平滑系数 |
| `reset_duration_sec` | `3.0` | A/X 复位及腰回中时长，秒 |
| `grip_jump_guard` | YAML 内置值 | 按住 Grip 时丢弃异常 VR 跳帧 |
| `max_ik_solve_iterations` | `10` | 每个控制周期最大 IK 解算次数 |
| `teleop_control_rate_hz` | `500` | VR 与 IK 控制频率，Hz |
| `enable_p_axis_compensation` | YAML 值 | 是否启用腰 Pitch 补偿 |

腰部 Pitch 默认重力前馈（隐藏高级参数）：`gain=-8 Nm`、`limit=8 Nm`、`zero=-0.35 rad`。

### `collection`

| 字段 | 说明 |
|---|---|
| `dataset_path` | LeRobot 数据集父目录 |
| `repo_id` | 数据集标识；更改相机或 schema 时必须使用新 ID |
| `task_name` | episode 任务标签 |
| `num_episodes` | 计划采集条数，不会自动生成 episode |
| `record_rate_hz` | 录制帧率，Hz |
| `arm_side` | `right_arm`、`left_arm` 或 `dual_arm` |
| `enable_waist` / `enable_head` | 是否把腰 P/Y、头 P/Y 写入 state/action |
| `state_action_dim` | 必须等于实际选择的 schema 维度，启动时会校验 |
| `cameras` | `enabled: true` 的相机才写入数据集 |

维度计算为：单臂 8 或双臂 16，加上启用腰的 2 维和启用头的 2 维。改变 `arm_side`、腰头开关、相机开关或相机分辨率后，不可继续写入旧数据集，应更换 `repo_id`。

## 5. 数据采集流程

`xarm collect --config my_config.yaml` 按顺序启动：

1. `hardware_node`：使能电机并前往 YAML 初始位姿；
2. `teleop_node`：连接 XR，运行 MuJoCo IK，发布动作；
3. `recorder_node`：将 state、action 与 YAML 中启用的相机写成 LeRobot v3 数据。

任一节点异常退出会关闭整个链路并失能电机。录制界面中的按键：

```text
r  开始录制；再次按下停止并保存当前 episode
n  保存当前 episode 并回到初始位姿
d  丢弃当前未保存 episode，已保存 episode 不受影响
h  回到机器人初始位姿
q  保存当前未保存 episode 后退出并关闭节点
```

运行时 VR 按键：

```text
右手 A  机器人平滑复位
右手 B  开关头显控制腰部 Yaw；关闭时 Yaw 平滑回零
右手 Y  开关头显控制腰部 Pitch；关闭时 Pitch 平滑回零
左手 X  头部 Pitch/Yaw 回零
左右手 Grip  按住后对应手臂跟随手柄；松开后保持当前位置
```

一条 episode 应完整执行一次任务。每条从同一初始位姿开始，成功完成后保存；不要录入中断、静止等待或失败片段。

## 6. 快速上手流程

以下以新机器、默认双臂 20 维和三相机采集为例。步骤 1 到 6 均不使能手臂；只有最后的 `xarm collect` 会初始化和使能电机。

### 步骤 # 1. 创建并激活 conda 环境

```bash
conda create -n xarm python=3.10 -y
conda activate xarm
python -m pip install --force-reinstall --no-deps publish/x86_64（其他架构选另外一个）/x1_vr_sdk-1.2.0-cp310-cp310-linux_x86_64.whl
source /opt/ros/humble/setup.bash
```

`conda activate vr` 选择已安装 SDK、LeRobot、MuJoCo 等 Python 依赖的环境；`source` 加载 ROS 2 的 `ros2`、`rclpy` 和消息类型。每个新终端都要执行一次。

### 步骤 2：安装运行依赖

```bash
python -m pip install pyyaml jinja2 typeguard
xarm install
```

安装 CAN 工具和 Python/XR 运行依赖，并尝试创建 XR 后台服务。该步骤可能安装系统软件，需要网络和 sudo；若 CAN 驱动或 XR 服务单独失败，先继续完成后续检查，再按错误信息处理。

### 步骤 3：生成配置文件

```bash
xarm init --output my_config.yaml
```

将包内 `default.yaml` 复制为可编辑的 `my_config.yaml`。默认是 `dual_arm`、腰和头开启、20 维 state/action、胸部和两腕相机开启，数据集 ID 为 `xarm/001_pick_and_place`。在下一步前确认 CAN 名称、初始位姿、相机话题及采集 ID 符合实际硬件。

### 步骤 4：配置 CAN FD 接口

```bash
xarm setup-can --config my_config.yaml
```

读取 YAML 的 `left_can`/`right_can`，使用 sudo 将接口设为 UP，并配置 CAN FD 仲裁速率 1 Mbps、数据速率 5 Mbps。这一步会修改系统网络接口，但不使能电机。

### 步骤 5：检查环境

```bash
xarm check --config my_config.yaml
```

确认 CAN 接口为 UP，并检查关键 Python 库可导入。成功后再检查急停释放、CAN ID、关节方向和工作空间；此命令不会移动或使能电机。

### 步骤 6：启动相机

默认配置会录制三路相机。请先单独启动相机 ROS 2 launch，并确认下列话题持续出帧：

```bash
ros2 topic hz /cam_chest/cam_chest/color/image_raw
ros2 topic hz /cam_wrist_left/cam_wrist_left/color/image_raw
ros2 topic hz /cam_wrist_right/cam_wrist_right/color/image_raw
```

胸部应为 `640x480`，两腕应为 `848x480`。若不使用某相机，先将它的 `enabled` 设为 `false`，并使用一个新的 `repo_id`。

### 步骤 7：开始遥操作采集

```bash
xarm collect --config my_config.yaml
```

依次启动硬件控制、XR/MuJoCo IK 和 recorder。它会将双臂移动到 YAML 初始位姿并使能电机；保持急停可用。终端出现 `All nodes running` 后，在 recorder 窗口按 `r` 开始/保存一条 episode，按 `d` 丢弃当前未保存的一条（此前保存的 episode 不受影响），按 `q` 保存退出。按 `d` 后请用 VR 回初始位姿，再按 `r` 重录该条。

## 7. 数据录制功能

录制前，YAML 中开启的每一路相机都必须持续发布与训练一致的分辨率。默认三路为胸部 `640x480`、左右腕 `848x480`，话题均为 `color/image_raw`。

```text
r  开始录制；再次按下停止并保存当前 episode
n  保存当前 episode（尚未接入自动回初始位姿）
d  丢弃当前未保存 episode，已保存 episode 不受影响
h  提示使用 VR 回初始位姿（尚未接入自动回初始位姿）
q  保存当前未保存 episode 后退出并关闭节点
```

一个 episode 是一次完整演示。录制内容包括 `observation.state`（实际反馈）、`action`（VR/策略目标）及启用相机的视频；默认双臂 + 腰 + 头为 20 维。录制中途更换 schema、相机开关或分辨率时，必须新建 `repo_id`，不能混写到旧数据集。

### 删除已保存的坏 episode

录制中尚未保存时按 `d` 即可丢弃。若已按 `r`、`n` 或 `q` 保存后才发现某条错误，使用下列命令精确删除指定 `episode_index`；不要手动删除单个 parquet 或 mp4 文件。

先预览（不会修改数据）：

```bash
xarm dataset remove-episode \
  --dataset ~/lerobot_datasets/xarm/pick_and_place_003 \
  --episode 48
```

确认后加入 `--force` 执行：

```bash
xarm dataset remove-episode \
  --dataset ~/lerobot_datasets/xarm/pick_and_place_003 \
  --episode 48 \
  --force
```

该命令会先创建删除前固定备份：

```text
<数据集目录>_old/
```

随后重建数据、元数据和视频索引，后面的 episode 会自动连续重新编号。若固定备份已存在，SDK 不会覆盖它；请先确认旧备份后手动移走。

## 8. 常见问题排查

### 8.1 `xarm check` 显示 CAN 未 UP

执行：

```bash
xarm setup-can --config my_config.yaml
xarm check --config my_config.yaml
```

确认 YAML 中 `left_can: can1`、`right_can: can0` 与实际接口一致。

### 8.2 `xarm check` 显示 Python 依赖缺失

先在目标 conda 环境执行 `xarm install`。若仅 `xrobotoolkit_sdk` 缺失，检查其原生 `libPXREARobotSDK.so` 是否已随 wheel 安装；若 XR 服务连接失败，再检查 `systemctl --user status xarm-xr.service`、PC 与头显网络及头显追踪状态。

### 8.3 recorder 提示 Missing/Stale camera data 或图像尺寸不匹配

检查每条启用话题：

```bash
ros2 topic hz /cam_chest/cam_chest/color/image_raw
ros2 topic hz /cam_wrist_left/cam_wrist_left/color/image_raw
ros2 topic hz /cam_wrist_right/cam_wrist_right/color/image_raw
```

相机必须持续出帧；相机分辨率改变后应新建数据集 ID，不能继续使用旧数据集 metadata。

### 8.4 recorder 提示 Existing dataset features differ

该 `repo_id` 已用不同 schema 或相机集合创建过。修改 `collection.repo_id` 为一个新名字后重新采集。

### 8.5 ACT policy 提示 checkpoint 维度冲突或等待输入

YAML 的 `arm_side`、腰头开关和 `state_action_dim` 必须与训练该 checkpoint 时完全相同。`Waiting for policy inputs` 表示实时 state 或 checkpoint 所需相机尚未到达；先修复话题，再加 `--enable`。

### 8.6 电机未使能或无动作

确认急停释放、CAN 接口 UP、CAN ID 和关节方向正确；先使用 `xarm check`，再在低速、可急停条件下运行。不要把 dry-run 当作电机输出模式：回放或 policy 只有带 `--hardware` 或 `--enable` 才会下发目标。

## 9. 交付清单

发布目录应包含：

- `x1_vr_sdk-<version>-cp310-cp310-linux_x86_64.whl`：可安装 SDK wheel；
- `my_config.yaml`：双臂 20 维、三相机默认示例；
- `x1_vr_sdk使用文档.md`：安装、配置、采集、回放和排障说明；
- `LeRobot训练与策略部署说明.md`：数据检查、ACT 训练和真机 policy 部署说明；

## 10. 数据回放

回放读取 `action`，不是 `observation.state`。state 是当时实际反馈，action 是当时 VR 目标。支持 8、10、12、16、18、20 维数据；单臂回放时，未录制的一侧保持 YAML 初始位姿。

先做不连接 CAN 的 dry-run：

```bash
xarm replay --dataset /path/to/dataset --episode 0
```

真机回放会自动启动独立 `hardware_node`，结束或 Ctrl+C 后失能电机：

```bash
xarm replay --config my_config.yaml \
  --dataset /path/to/dataset \
  --episode 0 --max-frames 10 --speed 0.25 --hardware
```

确认安全后再扩大帧数或使用 `--speed 1.0`。腰和头回放默认关闭，分别以 `--replay-waist`、`--replay-head` 显式启用。

## 11. ACT 真机策略


```bash
xarm policy \
  --config my_config.yaml \
  --checkpoint /absolute/path/to/pretrained_model \
  --rate 5 --max-joint-step 0.005
```

默认 dry-run。确认 `ACT policy ready`、没有缺失相机提示且出现 `First policy action` 后，才添加 `--enable`。完整训练与部署步骤见[LeRobot训练与真机策略部署说明](LeRobot训练与策略部署说明.md)。
