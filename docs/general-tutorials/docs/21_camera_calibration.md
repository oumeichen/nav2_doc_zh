# 相机标定

> 原文：[Camera Calibration](https://docs.nav2.org/tutorials/docs/camera_calibration.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本教程说明如何获取单目相机的标定参数。

## 要求

1. 首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash

```

2. 安装 Camera Calibration Parser、Camera Info Manager 与 Launch Testing Ament Cmake：

```
sudo apt install ros-$ROS_DISTRO-camera-calibration-parsers
sudo apt install ros-$ROS_DISTRO-camera-info-manager
sudo apt install ros-$ROS_DISTRO-launch-testing-ament-cmake

```

3. Image Pipeline 须在工作空间中从源码构建：

```
git clone -b $ROS_DISTRO git@github.com:ros-perception/image_pipeline.git

```

此外，请确保具备：

- 尺寸已知的大型棋盘格。本教程使用 7×9 棋盘格，方格 20 mm。标定使用棋盘格内部顶点，因此「8×10」棋盘在示例中使用内部顶点参数「7×9」。可从 [此处](https://calib.io/pages/camera-calibration-pattern-generator) 下载指定尺寸的棋盘格。
- 光照良好、无遮挡且无其他棋盘图案的区域
- 通过 ROS 发布图像的单目相机

## 教程步骤

1. 在 GUI 中打开终端

2. 启动对应相机的 ROS 驱动。

3. 确认相机通过 ROS 发布图像。可运行：

`ros2 topic list`

4. 这将显示所有已发布话题，确认存在 `image_raw` 话题 `/camera/image_raw`。要确认其为真实话题且正在发布，检查话题频率：

`ros2 topic hz /camera/image_raw`

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/ROS2_topic_hz.png" alt="ROS2_topic_hz.png" width="800">

5. 启动相机标定节点

`ros2 run camera_calibration cameracalibrator --size 7x9 --square 0.02 --ros-args -r image:=/my_camera/image_raw -p camera:=/my_camera`

```
  Camera Name:

  -c, --camera_name
          name of the camera to appear in the calibration file

  Chessboard Options:

  You must specify one or more chessboards as pairs of --size and--square options.

    -p PATTERN, --pattern=PATTERN
                      calibration pattern to detect - 'chessboard','circles', 'acircles','charuco'
    -s SIZE, --size=SIZE
                      chessboard size as NxM, counting interior corners (e.g. a standard chessboard is 7x7)
    -q SQUARE, --square=SQUARE
                      chessboard square size in meters

  ROS Communication Options:

   --approximate=APPROXIMATE
                      allow specified slop (in seconds) when pairing images from unsynchronized stereo cameras
   --no-service-check
                      disable check for set_camera_info services at startup

  Calibration Optimizer Options:

   --fix-principal-point
                      fix the principal point at the image center
   --fix-aspect-ratio
                      enforce focal lengths (fx, fy) are equal
   --zero-tangent-dist
                      set tangential distortion coefficients (p1, p2) to
                      zero
   -k NUM_COEFFS, --k-coefficients=NUM_COEFFS
                      number of radial distortion coefficients to use (up to
                      6, default 2)
   --disable_calib_cb_fast_check
                      uses the CALIB_CB_FAST_CHECK flag for findChessboardCorners

This will open a calibration window which highlight the checkerboard.

```

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/window1.png" alt="window1.png" width="800">

6. 为获得良好标定，须在相机视野中移动棋盘格，使：

- 棋盘格位于相机视野左、右、上、下
  - X 条——视野左右
  - Y 条——视野上下
  - Size 条——靠近/远离相机及相对相机的倾斜
- 棋盘格填满整个视野
- 棋盘格向左、右、上、下倾斜（Skew）

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/calibration.jpg" alt="calibration.jpg" width="800">

7. 移动棋盘格时，标定侧栏上的 4 条进度条会增长。当 4 条均为绿色且已有足够标定数据时，CALIBRATE 按钮会亮起。点击即可查看结果。标定大约需要一分钟。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/greenbars.png" alt="greenbars.png" width="800">

8. 标定完成后 save 与 commit 按钮会亮起，终端中也可看到结果。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/calibration_complete.png" alt="calibration_complete.png" width="800">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/camera_calibration/assets/calibration_parameters.png" alt="calibration_parameters.png" width="800">

9. 按 save 按钮查看结果。数据保存到 `/tmp/calibrationdata.tar.gz`

10. 要使用标定文件，解压 `calibration.tar.gz`

`tar -xvf calibration.tar.gz`

11. 文件夹中包含用于标定的图像以及 `ost.yaml` 与 `ost.txt`。可按相机驱动说明使用包含标定参数的 yaml 文件。
