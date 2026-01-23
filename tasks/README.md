# Tasks

## 已知条件

1. 在 `/home/materials` 目录下有一个视频片段 `input.mp4`，这是一段工业相机录下的赛场录像。你的代码或者配置文件中需要使用这个视频作为输入，可以这个路径硬编码在你的项目中： `/home/materials/input.mp4`。这个录像你也可以在这个地方方便得下载到你的本机预览或者调试：[https://ug.link/hnrobert-nas/filemgr/share-download/?id=96b1469774104b3f85136a4ade8fc255](https://ug.link/hnrobert-nas/filemgr/share-download/?id=96b1469774104b3f85136a4ade8fc255)
2. 本机自带 Python 3.10 环境，可以使用 pip 安装所需的第三方库但是必须安装在 venv 虚拟环境中，禁止使用系统全局的 Python 环境 pip 安装任何包。
3. 本机自带 C++ 编译环境，包含 g++ 11 版本，CMake 3.16 版本，可以使用 apt 安装所需的第三方库，但是你没有 sudo 权限。如果需要安装额外的系统依赖包，请联系审核申请辅助安装。
4. 本机自带 ROS2 Humble 版本环境，可以使用 rosdep 安装所需的第三方 ROS2 包，但是你没有 sudo 权限。如果需要安装额外的系统依赖包，请联系审核申请辅助安装。
5. 所有 ROS2 节点均需基于 ROS2 Humble 版本开发，ros2 已经安装完毕，位于 `/opt/ros/humble` 目录下，可以直接使用。你可以直接使用这个项目目录作为你的 ROS2 workspace 进行开发，将与 `ROS2` 相关源码放在 `src/` 目录下即可
6. 下方所有的脚本和文件路径，如果不是以 `/` 开头，则是均相对于你的仓库根目录的相对路径表示。请注意文件路径和命名的正确性。

## 特别提醒

- 在一切开始前，请配置好你的 git 仓库的基础设施，比如 .gitignore 等。你的远程仓库中禁止出现编译生成的二进制文件或者中间文件，模型文件，以及视频文件等大型文件。

## Dishes

1. 我想知道我们提供视频的分辨率、帧率等基本信息，请你写一个 Python 脚本 `scripts/video_info.py` 来在被运行是打印这些信息到终端。
2. 我想把这个视频转换成灰度视频，请你写一个 C++ 脚本 `scripts/video_to_grayscale.cpp` 来完成这个任务，并将结果保存在 `out/output_grayscale.mp4`。为这个脚本编写一个简单的 CMake 构建文件 `scripts/CMakeLists.txt`，输出可执行文件名为 `video_to_grayscale` 位于 `scripts/build/` 目录下，以便你我可以编译运行它。
3. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_publisher`，实现：
   - 读取 `/home/materials/input.mp4` 视频文件
   - 将视频帧以 `sensor_msgs/msg/Image` 消息类型发布到名为 `/input_video` 的话题
   - 发布频率应与视频的原始帧率相同
   - 请将该节点的代码放在 `src/video_publisher` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
4. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_processor`，功能如下：
   - 订阅 `/input_video` 话题，接收视频帧
   - 对接收到的视频帧进行边缘检测处理（可以使用 Canny 算法或者其他边缘检测算法）
   - 将处理后的视频帧发布到名为 `/output_edge_video` 的话题，消息类型同上
   - 请将该节点的代码放在 `src/video_processor` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
5. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `robot_detector`，功能如下：
   - 订阅 `/input_video` 话题，接收视频帧
   - 使用预训练的深度学习模型（例如 YOLOv5 或其他开源模型）或者任何你能想得到的方法对视频帧中的机器人进行检测，来源不限，可以上网查找公开数据集训练的模型。如果在调试过程中发现环境不完善，可以询问审核学长学姐申请辅助安装（因为你没有sudo）。
   - 在检测到的机器人周围绘制边界框，并将处理后的视频帧发布到名为 `/output_detect_video` 的话题，消息类型同上
   - 请将该节点的代码放在 `src/robot_detector` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
6. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_saver`，功能如下：
   - 订阅 `/output_edge_video` 和 `/output_detect_video` 话题，接收处理后的视频帧
   - 将接收到的边缘检测视频帧保存为 `out/output_edge_video.mp4`
   - 将接收到的机器人检测视频帧保存为 `out/output_detect_video.mp4`
   - 请将该节点的代码放在 `src/video_saver` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
7. 编写一个 ROS2 启动文件 `src/project_bringup/launch/project_bringup.launch.py`，它能够合理启动上述所有 ROS2 节点，让一切正常运行。
8. 编写一个 README 文件 `docs/README.md`，详细说明如何设置环境、安装依赖、运行各个脚本和 ROS2 节点，以及如何验证结果。
