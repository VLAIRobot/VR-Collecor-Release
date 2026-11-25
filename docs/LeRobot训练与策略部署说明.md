# LeRobot 训练与真机策略部署说明

本 SDK 负责采集 LeRobot v3 数据、回放录制动作，并提供 ACT 真机策略桥接。LeRobot 是独立的开源训练框架；本 SDK 不提供 `xarm train` 命令。

## 1. 当前命令

| 命令 | 作用 |
|---|---|
| `xarm install` | 安装 SDK 运行依赖，包含 `lerobot` |
| `xarm collect --config my_config.yaml` | VR 遥操作并采集 LeRobot v3 数据 |
| `xarm replay` | 回放某条已录制 episode 的 `action` |
| `xarm policy` | 将本地 ACT checkpoint 接到真机实时观测；默认 dry-run |

检查 LeRobot：

```bash
python -c "import lerobot, importlib.metadata as m; print(lerobot.__file__); print(m.version("lerobot"))"
```

## 2. 数据集、相机与采集质量

`collection.arm_side`、`enable_waist`、`enable_head` 决定 state/action 维度：

| 采集内容 | 维度 |
|---|---:|
| 单臂 + 夹爪 | 8 |
| 单臂 + 腰或头 | 10 |
| 单臂 + 腰和头 | 12 |
| 双臂 + 两个夹爪 | 16 |
| 双臂 + 腰或头 | 18 |
| 双臂 + 腰和头 | 20 |

真机 ACT 策略桥接支持上表全部六种 schema。checkpoint 的 `observation.state` 与 `action` 维度必须和当前 YAML 精确相同；启动时会校验，不一致会拒绝输出。

单臂模型只控制所选一侧和启用的腰/头；另一侧臂保持 YAML 初始位姿、另一侧夹爪保持 0。双臂模型则同时控制左右臂与两个夹爪。

视觉模型要求训练和部署时字段、启用相机和分辨率完全一致。当前三相机配置为：胸部 `640x480`，左右腕 `848x480`。

一条 episode 是一次完整演示，不是任意时间片段。每条都应从同一初始位姿开始，完成完整任务后再保存。不要混入中途停止、空中静止、失败或重复试探片段；否则 ACT 会在相同画面下学到互相矛盾的动作，常见现象就是半空停住。

采集前先启动相机；录制控制如下：

```text
r  开始录制；再次按下停止并保存当前 episode
n  保存当前 episode（尚未接入自动回初始位姿）
d  丢弃当前未保存 episode，已保存 episode 不受影响
h  提示使用 VR 回初始位姿（尚未接入自动回初始位姿）
q  保存当前未保存 episode 后退出并关闭节点
```

已保存后才发现某个 episode 错误时，不能手动删 parquet 或 mp4。使用 SDK 的安全重建命令：

```bash
# 预览，不改数据
xarm dataset remove-episode --dataset ~/lerobot_datasets/xarm/pick_and_place_003 --episode 48

# 强制执行；删除前自动创建固定的完整备份
xarm dataset remove-episode --dataset ~/lerobot_datasets/xarm/pick_and_place_003 --episode 48 --force
```

删除前会自动备份到：

```text
<数据集目录>_old/
```

每个数据集只保留这一份备份；如果 `<数据集目录>_old/` 已存在，SDK 会拒绝覆盖，需先人工确认并移走旧备份。删除后，后续 episode 会自动连续重新编号。

训练前可验证数据集能完整读取：

```bash
python - <<PY
from lerobot.datasets.lerobot_dataset import LeRobotDataset
root = "/path/to/dataset"
ds = LeRobotDataset("xarm/pick_and_place", root=root)
print("frames=", len(ds), "episodes=", ds.meta.total_episodes, "fps=", ds.fps)
PY
```

如果出现 `Parquet magic bytes not found`，说明 metadata 文件损坏；先修复或换用新 `repo_id`，不要继续训练该目录。

## 3. ACT 训练

先以 100 step 验证 CUDA、数据和视频解码：

```bash
PYTORCH_ALLOC_CONF=expandable_segments:True \
python -m lerobot.scripts.lerobot_train \
  --dataset.repo_id=xarm/pick_and_place_003 \
  --dataset.root=/path/to/lerobot_datasets/xarm/pick_and_place_003 \
  --policy.type=act \
  --policy.device=cuda \
  --policy.push_to_hub=false \
  --output_dir=/root/mojoco/lerobot_outputs/act_smoke_test \
  --batch_size=2 \
  --steps=100 \
  --save_freq=50
```

约 8 GB 显存的 GPU，三相机 ACT 应从 `batch_size=2` 开始。`batch_size=6` 可能出现 CUDA OOM；可先保持 batch 2，增加 `steps`，而不是强行增大 batch。

50 条干净、完整演示的第一版训练示例：

```bash
PYTORCH_ALLOC_CONF=expandable_segments:True \
python -m lerobot.scripts.lerobot_train \
  --dataset.repo_id=xarm/pick_and_place_003 \
  --dataset.root=/path/to/lerobot_datasets/xarm/pick_and_place_003 \
  --policy.type=act \
  --policy.device=cuda \
  --policy.push_to_hub=false \
  --output_dir=/root/mojoco/lerobot_outputs/act_pick_and_place_50ep \
  --batch_size=2 \
  --steps=8000 \
  --save_freq=500
```

`--output_dir`、`--batch_size`、`--steps`、`--save_freq` 是训练器全局参数，不带 `policy.` 前缀。若 loss 仍在下降，可继续训练到 `16000~24000` step。checkpoint 路径为：

```text
<output_dir>/checkpoints/<step>/pretrained_model/
```

部署时必须传入该 `pretrained_model` 目录本身，其中必须有 `config.json` 和模型权重；路径不存在时会被 LeRobot 误认为远程仓库 ID。

## 4. 真机部署

先单独启动三路相机，并确认它们持续出帧：

```bash
ros2 topic hz /cam_chest/cam_chest/color/image_raw
ros2 topic hz /cam_wrist_left/cam_wrist_left/color/image_raw
ros2 topic hz /cam_wrist_right/cam_wrist_right/color/image_raw
```

三路都应接近录制帧率。相机 ROS 节点仍在、但时间戳不更新，表示相机已停帧；策略会等待缺失输入而不会下发动作。

`xarm policy` 会自行启动专用 `hardware_node`、移动到 YAML 初始位姿、加载 checkpoint；不需要手动启动硬件节点。默认 dry-run，不发电机目标：

```bash
xarm policy \
  --config my_config.yaml \
  --checkpoint /root/mojoco/lerobot_outputs/act_pick_and_place_50ep/checkpoints/008000/pretrained_model \
  --rate 5 \
  --max-joint-step 0.005
```

看到 `ACT policy ready; output=DRY-RUN` 后，策略还会等待 state 与 YAML 中启用的全部相机。`Waiting for policy inputs: [...]` 会明确指出缺失输入；`First policy action: ...` 表示已完成第一帧推理。

确认观测、模型输出和急停均正常，才允许低速真机输出：

```bash
xarm policy \
  --config my_config.yaml \
  --checkpoint /root/mojoco/lerobot_outputs/act_pick_and_place_50ep/checkpoints/008000/pretrained_model \
  --rate 5 \
  --max-joint-step 0.005 \
  --enable
```

`--rate 5 --max-joint-step 0.005` 是保守测试值，策略层最大约为 `0.025 rad/s`。确认行为正确后再逐步提高，例如一次改为 `--rate 10 --max-joint-step 0.01`。策略运行时不得同时启动 `xarm collect`、VR 遥操作或回放；按 `Ctrl+C` 会停止策略并关闭其启动的硬件节点，电机会失能。

## 5. 数据回放与策略的区别

`xarm replay` 直接按录制数据的 `action` 回放，不调用神经网络；`xarm policy` 使用实时 state 和图像推理。回放适合验证演示本身，策略适合验证训练结果。

先 dry-run：

```bash
xarm replay --dataset /path/to/lerobot_datasets/xarm/pick_and_place_003 --episode 0
```

确认范围后再真机回放，建议先 10 帧、0.25 倍速：

```bash
xarm replay --config my_config.yaml \
  --dataset /path/to/lerobot_datasets/xarm/pick_and_place_003 \
  --episode 0 --max-frames 10 --speed 0.25 --hardware
```

`--replay-waist` 与 `--replay-head` 默认关闭；仅在对应电机、方向和限位已确认后才添加。

## 6. 仿真说明

当前 SDK 没有提供 ACT 仿真部署入口。要在 MuJoCo 部署，必须自行提供与真机训练数据相同维度（8、10、12、16、18 或 20）的 state/action、相同字段名和分辨率的虚拟相机、LeRobot pre/postprocessor，以及关节和工作空间安全限制。仿真图像与真实相机差异较大时，仿真成功不代表真机成功。
