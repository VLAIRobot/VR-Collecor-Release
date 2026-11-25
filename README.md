# X1 VR SDK 1.2.0

Linux / CPython 3.10 客户交付包，包含 x86_64、aarch64 wheel、使用文档和多相机 ROS 2 源码。

## 安装

激活 Python 3.10 环境，按本机架构选择一个 wheel：

```bash
# x86_64
python -m pip install ./publish/x86_64/x1_vr_sdk-1.2.0-cp310-cp310-linux_x86_64.whl

# ARM64 / Jetson（二选一，不要与 x86 包同时安装）
python -m pip install ./publish/aarch64/x1_vr_sdk-1.2.0-cp310-cp310-linux_aarch64.whl
```

后续安装、配置、采集和排障见 [SDK 使用文档](docs/xarm_vr_sdk使用文档.md)。

## 内容

- [使用文档](docs/xarm_vr_sdk使用文档.md)
- [LeRobot 训练与策略部署](docs/LeRobot训练与策略部署说明.md)
- [高级调参](docs/高级调参说明.md)
- [VR 设备手册](docs/VR%20设备使用文档.pdf)
- [多相机源码及说明](publish/multi_realsense/README.md)

仓库中保留的 1.0/1.1 文件属于历史版本；当前交付请使用上面的 1.2.0 路径。新版本安装流程和设备检查以对应使用文档为准。
