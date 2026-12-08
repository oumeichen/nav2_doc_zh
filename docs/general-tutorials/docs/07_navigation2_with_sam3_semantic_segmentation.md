# 使用语义分割进行导航（SAM3，AMD Strix Halo）

> 原文：[Navigating with Semantic Segmentation (SAM3, AMD Strix Halo)](https://docs.nav2.org/tutorials/docs/navigation2_with_sam3_semantic_segmentation.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本教程介绍如何在边缘设备上，为 [Nav2](https://docs.nav2.org/) 运行 live、text-promptable 的 semantic segmentation costmap：在 [AMD Strix Halo](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-personal-ai-supercomputing-guide.html) 上使用 Meta 的 [SAM3](https://ai.meta.com/sam3) foundation model。完成后你将拥有：

- SAM3 inference 节点在 Strix Halo GPU 上运行，以 5–10 Hz 发布高分辨率 per-pixel class mask。
- 配置好的 Nav2 栈，通过 [semantic_segmentation_layer](https://github.com/kiwicampus/semantic_segmentation_layer) costmap plugin 消费这些 mask，并根据 terrain 和/或 obstacle 类型设置 cost。
- 基于 semantics（如 terrain、难以看见的小障碍物、动态 agent 等）进行 planning 与 control 的能力。

SAM3 支持 text prompt：你告诉它要找什么（“person”、“pallet”、“wet floor sign”、“curb”、“mud”、“ceiling”……），它会返回每个 class 的 mask。无需 per-class 训练步骤。同一 model 可处理室内地面、户外 terrain、bike lane 与任意障碍物，因此只需编辑字符串列表，即可将 costmap 重新瞄准新环境。

[▶ 观看视频](https://www.youtube.com/watch?v=a4E9vwTxbZE)

## 为何选择 SAM3 + Strix Halo

传统 navigation perception 会告诉你障碍物在哪里（来自 depth camera 或 lidar），但不会告诉你它们是什么，或机器人应如何对待它们。它对薄或低 profile 物体（电缆、curb、 debris、 spills）以及超出 depth sensor 有效范围的物体也表现不佳。Semantic segmentation 通过标注 color 图像中的每个像素来填补这一空白，即使 depth noisy 或缺失时也是如此。

SAM3 的新之处在于 text prompt。较旧的分割网络在训练时将固定 class list 固化在 model 中。若要新增 object，需要收集数据并 retrain。SAM3 则接受描述要分割内容的任意字符串，也可以是完整句子或短语。“class list” 就是你在 launch 参数中输入的内容，还可通过 `~/change_prompt` service 在运行时更改。这使得单一 model 无需 retrain 即可跨 warehouse、sidewalk、farm 与 construction site 使用。

这把 camera stream 变成 robot 环境的 live、本地运行、基于 text/image 的分割，Nav2 可据此进行 terrain-aware navigation、检测小或难以看见的障碍物、改变 situational context、处理 dynamic obstacles 等。

- 在 planning 与 control 中权衡某些 surface 的导航优先级。例如优先 sidewalk 而非 grass（同时严格避开 street），优先开阔区域而非狭窄 aisle，尽可能避开 spills 或 puddles 等。
- 以 generalized 方式检测地面上的小物体（如 cables、debris）或 depth camera/lidar 难以捕捉的远处物体，而无需预先知道可能遇到的每种 object。
- 根据 robot 当前所处 situational context 调整行为或算法。例如在 confined vs. open space、接近其他 robot/human/vehicle 的区域，或对特定 object 采取不同处理方式。可能对 behavior tree 有用 ;-)
- 无需针对每种具体类型训练，即可找到常见 dynamic object，将其从 static scene 中移除，用于 dynamic tracking 和/或 localization 改进。
- 可能性还有很多！你能想到的，几乎都可集成到 behavior tree、navigation algorithm 或 costmap layer 中，应用特定任务更是如此。

在 robot 上以 5–10 Hz 运行 server-class foundation model 是故事的另一半。AMD Strix Halo（Ryzen AI Max+ 395）在单一封装中提供 NPU、Radeon GPU、32 个 x86 core 与 unified memory，因此 SAM3 可在边缘运行，无需外接 accelerator。同一算力也可供现代 robot 本地运行的其他组件使用（如 detector、VLM、VLA、LLM、planner），无需额外 GPU-forward 设备。Strix Halo 的 CPU 算力相当于高端 AMD 笔记本，GPU 算力相当于 Jetson，两者结合使这成为可能。

## 环境要求

本教程假设你已有：

- 运行 Ubuntu 的 AMD Strix Halo。我们使用 [GMKtec EVO-X2 AI Mini PC](https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc)
- 已安装 ROS 2 Jazzy 或更新版本
- 带 depth 或 stereo camera 的 robot 平台。我们使用 Orbbec Gemini 355 与 Intel RealSense 系列，但更大 FOV 与 disparity 更有利
- 用于 SAM3 运行环境的 `conda` / `miniforge`。安装说明：[miniforge](https://github.com/conda-forge/miniforge)

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_sam3_semantic_segmentation/assets/opennav_amd_robot.png" alt="opennav_amd_robot.png" width="800">

</p>

## 架构概览

pipeline 接收来自 camera 的同步且对齐的 RGB 图像与 pointcloud，运行 SAM3 inference 生成 class label mask。随后，将 `label_mask` 与 pointcloud 一起 resize 到较低分辨率，再传给 costmap layer 处理。并非必须 resize label mask，但这是降低 costmap layer 计算负载的常见做法。对于 local 3–10m horizon、约 2–5 cm resolution cell 的 costmap layer，使用 504x504 或 1008x1008 mask 收益不大，约 400x200 或更低分辨率已足够。最后，planning 与 control 使用 semantically annotated costmap cell 及其 cost，影响 navigation 行为，以避免穿越某些空间、优先某些 surface，或对特定 object 采取独特处理。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_sam3_semantic_segmentation/assets/diagram.png" alt="diagram.png" width="800">

</p>

若 sensor 不能产生 registered RGB + depth，`sensor_processing_pipeline.launch.py` 可为你 decimate 并对齐。SAM3 节点本身只需 color image topic 作为输入；registered pointcloud 在 costmap layer 中使用。

SAM3 节点订阅 color image topic，运行 detection，并在完整 detection 之间可选运行 tracker，然后发布：

- `~/label_mask`（`sensor_msgs/Image`，`mono8`）：像素值 = class ID，0 表示 “no detection”
- `~/label_info`（`vision_msgs/LabelInfo`）：class ID 到 class name 的映射，供下游消费者使用
- `~/segmentation_mask`（`sensor_msgs/Image`，`rgb8`）：源 frame 的 per-class 着色 overlay，用于调试与演示

semantic costmap layer 接收这三部分：mask、labels 与 registered pointcloud。它使用 pointcloud 将每个 labeled mask pixel 投影到 3D，并在每个 costmap tile 上累积 observation 以设置 class type。内部，`semantic_segmentation_layer` 维护 tile map，在 sliding window 中存储这些 observation，用于填充 costmap。

## 教程步骤

### 0 - 克隆仓库

```
cd <your_ros2_ws>/src
git clone --recursive https://github.com/open-navigation/opennav_amd_semantic_navigation.git
```

若已克隆但未使用 `--recursive`（以获取 costmap layer submodule）：

```
cd opennav_amd_semantic_navigation
git submodule update --init --recursive
```

### 1 - 安装 ROCm 与 Python 依赖

`opennav_sam3_inference` 软件包提供一键 setup 脚本，安装 pinned ROCm 7.2 栈、patched MIGraphX 2.15、`opennav-sam3-inference` conda 环境（含 ROCm-nightly PyTorch + `onnxruntime-migraphx`），以及（可选）model 权重。听起来很多，但本质上它设置了正确版本的 AMD 软件、AI 优化库与 PyTorch，使它们协同工作，避免 dependency hell。你可自行查看 setup 脚本以了解具体步骤。

```
cd <your_ros2_ws>/src/opennav_amd_semantic_navigation/opennav_sam3_inference
./setup.sh
```

### 2 - 获取 SAM3 权重

SAM3 权重（约 3.3 GB）未随仓库分发，需从 Hugging Face 获取。若尚未注册，请先创建账户，然后前往 [https://huggingface.co/facebook/sam3](https://huggingface.co/facebook/sam3) 接受 license。账户权限可能需要几分钟传播后才能下载。在 [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) 创建 `HF_TOKEN`，并用 `hf auth login` 登录。通常建议将该 token 导出为环境变量以便后续使用。最后：

```
hf download facebook/sam3 model.safetensors --local-dir model/sam3
```

### 3 - 构建 SAM3 inference artifacts

SAM3 model 必须编译为 GPU 使用的 ONNX/MIGraphX artifacts。每个 resolution 只需运行一次，默认 504-pixel 输入约需 18 分钟。也可使用完整 1008 resolution，但 inference 时间更长，mask 质量提升很小。

```
conda activate opennav-sam3-inference
cd <your_ros2_ws>/src/opennav_amd_semantic_navigation/opennav_sam3_inference

# Single resolution (~18 min @ 504 px)
python scripts/export/build.py --pipeline text --imgsz 504 # 1008 also optional
```

工作目录中会出现 `onnx_files_504/` 目录，包含 build artifacts。

将 `model/sam3/` 与 `onnx_files_504/` 目录移动到机器上的稳定位置（例如 `/opt/opennav/sam3/` 或 `~/opennav-sam3-models/`）。

### 4 - 配置

编辑 `opennav_sam3_inference/config/sam3_inference.yaml`，使节点知道权重与 artifacts 的位置：

```
sam3_inference:
  ros__parameters:
    checkpoint: /absolute/path/to/model/sam3              # contains the model
    onnx_dir:   /absolute/path/to/onnx_files_504          # contains the optimized ONNX files
    prompts:    ["floor", "wall"]
    class_ids:  [1, 2]
    device:     cuda                                      # correct on ROCm - PyTorch reuses CUDA names for HIP
    score_threshold:        0.5
    max_objects_per_prompt: 5
    redetect_interval_ms:   0.0
    queue_depth:            5
    start_enabled:          true
```

关于最常调优的参数，有几点说明：

- **`prompts` / `class_ids`**：每个 prompt 成为 class，其匹配 ID 写入 `~/label_mask` 中每个 detected pixel。ID 必须在 `[1, 255]` 且唯一（0 保留给 “no detection”）。
- **`score_threshold` / `mask_threshold`**：whole detection 与 per-pixel binarization 的 confidence 阈值。
- **`redetect_interval_ms`**：每 N 毫秒运行完整 SAM3 detection；其余帧仅 track。`0` 表示每帧 redetect；更大值降低计算，但捕获新 object 更慢。
- **`max_objects_per_prompt`**：每个 prompt 同时 track 的 instance 上限。超出部分（最低 score）会被 evict，tracker 不再传播它们。

还暴露了 service，用于在运行时 enable/disable 或更改 prompts 与 class IDs。

关于 prompt 设计，有几点经验：

prompt 可以是长短语，将多个 physical object 归为一个 ID——例如 `"car, bus, plane, or motorcycle"` 是一个 prompt。prompt 越少运行越快，因为 SAM3 会对每个给定 prompt 做处理。尽量合并，或灵活使用 prompt change service。

### 5 - 构建 ROS 2 工作空间

在 conda 环境内构建 SAM3 inference 软件包，使 SAM3 节点使用正确的 Python。构建完成后，无需再次激活 conda 环境——启动节点会自动处理环境！

```
conda activate opennav-sam3-inference
source /opt/ros/jazzy/setup.bash
cd <your_ros2_ws>
colcon build --packages-select \
    opennav_sam3_inference
conda deactivate
```

随后可在 conda 环境内外构建其余软件包。通常人们更倾向不在 conda 环境中构建。

```
cd <your_ros2_ws>
colcon build --packages-skip \
    opennav_sam3_inference
```

构建完成后 source 工作空间：

```
source <your_ros2_ws>/install/setup.bash
```

### 6 - 启动 SAM3 inference 节点

```
ros2 launch opennav_sam3_inference sam3_inference.launch.py \
    image_topic:=<your image topic>
```

几秒内你应看到三个 topic 发布。可视化 segmentation mask topic 很有用，可查看 detection overlay 是否正常工作！

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_sam3_semantic_segmentation/assets/bike_lane_camera.gif" alt="bike_lane_camera.gif" width="800">

</p>

现在这部分已工作，我们可以专注于 costmap 集成以使用这些信息。

### 7 - 配置 Nav2 使用该 layer

`opennav_sam3_nav_demo` 软件包提供预接 SAM3 inference 节点的 Nav2 参数文件，用于演示。关键部分是 costmap 的 `plugins` 列表与 `semantic_segmentation_layer` 块。

```
local_costmap:
  local_costmap:
    ros__parameters:
      plugins: ["semantic_segmentation_layer", "inflation_layer"]
      semantic_segmentation_layer:
        plugin: "semantic_segmentation_layer::SemanticSegmentationLayer"
        enabled: True
        observation_sources: camera
        camera:
          segmentation_topic: "/sam3_inference/resized/label_mask"
          labels_topic:       "/sam3_inference/label_info"
          pointcloud_topic:   "/sensors/camera_0/points_registered"
          observation_persistence: 0.0
          expected_update_rate:    0.0
          visualize_tile_map:      True
          use_cost_selection:      True
          max_obstacle_distance:   3.5
          min_obstacle_distance:   0.3
          tile_map_decay_time:     1.5
          class_types: ["traversable", "avoid"]
          traversable:
            classes: ["floor"]
            base_cost: 15
            max_cost:  30
            mark_confidence:     0
            samples_to_max_cost: 20
            dominant_priority:   False
          avoid:
            classes: ["wall", "large static objects like furniture, columns, carts, boxes, or trash cans", "person, dog, or cat"]
            base_cost: 150
            max_cost:  254
            mark_confidence:     0
            samples_to_max_cost: 20
            dominant_priority:   False
```

global costmap 使用相同 layer，但 `tile_map_decay_time` 略长（3.0 s），以便在更大的 40x40 m 窗口中保持 map。demo 还保持 `visualize_tile_map: True`，以便在 RViz 中看到底层 tile observation。

为演示目的，floor 设为非零低 cost，以便你能看到检测正确且功能正常。obstacle class 则设高 cost，作为潜在碰撞，迫使 planner 与 controller 绕行。

本演示有意禁用任何基于 lidar 或 depth 的 costmap layer（如 obstacle 或 voxel layer），以展示纯 vision、semantic ONLY navigation。在生产应用中，semantics 通常是有用的增强，但仍应通过可检测 obstacle 正确避障，因此这可能并非最优配置。

### 8 - 启动 Nav2

在步骤 6 的 SAM3 inference 节点仍于一个终端运行时，在另一个终端启动 Nav2：

```
ros2 launch opennav_sam3_nav_demo nav2.launch.py
```

打开 RViz，设置 fixed frame，并发送 Nav2Goal。使用默认 prompt 时，你应看到：

- robot 的 floor tile 为低 cost（traversable）着色。
- wall 为高 cost（avoid）着色，planner 会绕行。

[▶ 观看视频](https://www.youtube.com/watch?v=UQdmIIM90WI)

## 真实世界演示

相同 setup 配合三种不同 prompt 配置，应用于三类环境。更多 prompt 与配置细节见 github 仓库。这些 demo 还揭示了一点：此类技术可用于在 mapping 期间有效标注空间，从而获得 global semantic data！

### 室内 Terrain

这些 demo 展示检测室内环境可导航 surface，以知道何处安全行驶。

演示在 office 环境中仅用 “floor” 分割 floor，效果完美，几乎无需 fine-tuning 或复杂 prompt engineering 就能 map 出房间 freespace。即使户外用途，仅用 “sidewalk cement or pavement” 也能覆盖所有可行走 surface，包括不规则 surface。

你也可以使用超过两个 class 以获得更丰富的环境 semantic 信息。例如第二个 demo 分割 [“floor”, “wall”, “desk”, “chair”, “shelf or cabinet”]，为 navigation 与 behavior 决策提供更丰富理解。

[▶ 观看视频](https://www.youtube.com/watch?v=UQdmIIM90WI)

[▶ 观看视频](https://www.youtube.com/watch?v=jL1m8J5KgRs)

### 户外 Terrain

这些 demo 展示检测户外可行驶 ground surface（cement、pavement、sidewalk），同时避开 street、grass 与其他不可导航 surface。我们在 park 与 street-side sidewalk 环境中用 `"sidewalk, cement, or pavement"` 分割人工 surface，并将 `"grass or plants"` 标为 illegal cost 以避开。它在 sidewalk、blacktop、concrete pavement 甚至 gravel path 上表现良好。

[▶ 观看视频](https://www.youtube.com/watch?v=6vNGW-jOVkI)

[▶ 观看视频](https://www.youtube.com/watch?v=9JsDWNHVmWg)

SAM3 无需 fine-tuning 即可在大量 terrain 类型与环境中表现惊人，这对 unstructured environment 中的 navigation 是 game-changer。mask 的 accuracy、sharpness 与 consistency 相比传统 semantic segmentation model 是巨大提升，而 text promptability 意味着你可以在 Day 1 就分割出与应用相关的任意 class！

### 难以检测的小障碍物

前述 demo 展示 terrain。foundation-model perception 的另一面是，你可以向 SAM3 询问特定事物，例如 floor 上的 cables、puddle、debris、low-profile pallet，而无需为每种 object 训练 detector。希望这些示例能激励你将 SAM3 用于检测与避开障碍物（或调整 robot behavior），应对传统上 robot 难以处理的场景 :-)

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_sam3_semantic_segmentation/assets/examples.gif" alt="examples.gif" width="800">

</p>

祝 segmentation 愉快！
