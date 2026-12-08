# 在 Nova Carter 上为 Isaac Perceptor 重建 TensorRT Engine

> 原文：[Rebuilding TensorRT Engine for Isaac Perceptor on Nova Carter](https://docs.nav2.org/tutorials/docs/isaac_perceptor/rebuilding_tensorrt_engine.html)  
> 所属：[General Tutorials](../../index.md)

本指南逐步说明如何在 NVIDIA Isaac 环境中修复 Isaac Perceptor 模型（“Engine”）的兼容性问题。该流程在 NVIDIA Nova Carter 机器人上开发并测试，但同样适用于 Isaac Sim 等环境。

Perceptor 用于 3D 场景重建的节点与软件包集合中，包含一组 “engine” 与 “plan” 文件，即 Perceptor 组件（如 `nvblox`）用于目标识别、语义分割、图像视差计算等任务的实际神经网络模型。

**问题**：Engine 文件不兼容。

运行 Isaac ROS Perceptor 节点时，会出现以下错误：

```
Error Code 6: API Usage Error (The engine plan file is not compatible with this version of TensorRT, expecting library version 10.7.0.23)
```

**根本原因**：`.engine` 文件是预编译的，针对运行 Perceptor 的系统上安装的特定 TensorRT 版本所构建的通用 CUDA runtime。由于 Perceptor 通常在 Docker 容器中运行，而非原生 Jetpack 安装，容器镜像与主机 Jetpack 之间常存在版本漂移。

**解决方案**：幸运的是，NVIDIA 提供了用于 CUDA 的细粒度工具，可在不同格式与 NVIDIA 硬件平台之间构建和转换模型。因此，我们可以使用 `trtexec` 工具重建不兼容的 `.engine` 文件。

在容器内使用针对容器 TensorRT 版本编译的 `trtexec` 重建 engine，并启用 “full” runtime 优化。

> **注意**  
> 稍后我们会看到为何 “full” 很重要。先剧透一下：它与解决以下错误信息有关：
>
> ```
> Error Code 4: API Usage Error (Cannot deserialize engine with lean runtime...
> ```

## 逐步解决

以上步骤均需在最终运行 Isaac Perceptor 的容器内完成。请按顺序执行，建议在 `screen(1)` 会话中运行。

### 1. 进入运行中的容器

```
docker exec -it <container_name> /bin/bash
```

### 2. 重建 `trtexec` 以确保兼容

```
# Navigate to TensorRT source
cd /usr/src/tensorrt

# Clean and rebuild trtexec
sudo make clean
sudo make -j$(nproc) trtexec

# Verify new trtexec version
./bin/trtexec --version
```

### 3. 重新安装 ISAAC_ROS Assets

```
# Reinstall essential model packages
sudo apt-get install --reinstall isaac_ros_ess_models_install
# Add other model packages as needed
```

### 4. 删除旧 Engine 文件

```
# Navigate to assets directory
cd $ISAAC_ROS_ASSETS

# Remove all existing engine files
find . -name "*.engine" -delete
find . -name "*.plan" -delete
```

### 5. 修改模型安装脚本

对每个模型安装脚本（`/opt/isaac_ros_assets/install_scripts/*.sh`）：

```
# Edit the trtexec command to add --useRuntime=full
sed -i 's/trtexec --onnx=/trtexec --useRuntime=full --onnx=/' install_script.sh
```

### 6. 使用 Full Runtime 重新生成 Engine

```
# Run each modified installation script
sudo /opt/isaac_ros_assets/install_scripts/isaac_ros_ess_models_install.sh
# Repeat for other model scripts as needed
```

### 7. 提交容器更改

```
# From host system
docker ps  # Get container ID/name
docker commit <container_name> nova_carter_with_new_engines
```

### 8. 启动 Perceptor

```
# Inside container
ros2 launch nova_carter_bringup perceptor.launch.py
```

若 Perceptor 成功读取新的 `.engine` 文件，你应能在控制台看到类似以下输出（针对每个使用的相机）：

```
[component_container_mt-9] [INFO] [1765602288.918936247] [right_stereo_camera.left.rectify_node]: Negotiating
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/right_stereo_camera/ess_node' in container 'nova_container'
[component_container_mt-9] [INFO] [1765602288.919007703] [right_stereo_camera.right.rectify_node]: Negotiating
[component_container_mt-9] [INFO] [1765602288.920391927] [nova_container]: Load Library: /opt/ros/humble/lib/libvisual_slam_node.so
```

由于 `.engine` 模型被多个节点（如 `dnn_stereo_disparity` 与 `nvblox`）使用，一次成功的 Perceptor 运行会产生大量控制台输出，但最终会安静下来并保持运行。
