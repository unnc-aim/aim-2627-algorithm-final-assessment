# Tasks

## 已知条件

1. 在开发机的 `/home/materials` 目录下有一个视频片段 `input.mp4`，这是一段工业相机录下的赛场录像。你的代码或者配置文件中需要使用这个视频作为输入，可以这个路径硬编码在你的项目中： `/home/materials/input.mp4`。这个录像（以及完整原版/压缩版）你也可以从这个地方下载到你的本机，进行一些预览或者调试：[https://ug.link/hnrobert-nas/filemgr/share-download/?id=9f16553101054394bea5c1bd90c0d8b3](https://ug.link/hnrobert-nas/filemgr/share-download/?id=9f16553101054394bea5c1bd90c0d8b3)
2. 本机自带 Python 3.12 环境（Ubuntu 24.04），可以使用 pip 安装所需的第三方库但是必须安装在 venv 虚拟环境中，禁止使用系统全局的 Python 环境 pip 安装任何包。系统 Python 默认没有安装 pip，请先创建虚拟环境，再在其中使用 pip。

   创建虚拟环境时请加上 `--system-site-packages` 选项：

   ```bash
   python3 -m venv --system-site-packages .venv
   ```

   这样虚拟环境可以访问系统预装的 Python 包，包括 ROS2 的 `rclpy`、`cv_bridge` 和 TensorRT 的 Python 绑定。你通过 pip 安装的包仍然只装在虚拟环境中，不会影响系统环境。如果不加这个选项，`import tensorrt` 会失败，需要自己 pip 安装一份体积较大的 TensorRT wheel。
3. 本机自带 C++ 编译环境，包含 g++ 13.3 和 CMake 3.28，可以使用 apt 安装所需的第三方库，但是你没有 sudo 权限。如果需要安装额外的系统依赖包，请联系审核申请辅助安装。
4. 本机自带 ROS2 Jazzy 版本环境，可以使用 rosdep 安装所需的第三方 ROS2 包，但是你没有 sudo 权限。如果需要安装额外的系统依赖包，请联系审核申请辅助安装。
5. 所有 ROS2 节点均需基于 ROS2 Jazzy 版本开发，ros2 已经安装完毕，位于 `/opt/ros/jazzy` 目录下，可以直接使用。你可以直接使用这个项目目录作为你的 ROS2 workspace 进行开发，将与 `ROS2` 相关项目放在 `src/` 目录下即可。开发机配有一块 NVIDIA RTX 4060 (8 GB) 显卡，如果你使用深度学习模型，可以考虑利用 GPU 来提升帧率，并在性能报告中说明是否使用了 GPU。
   机器上已经预装了 CUDA Toolkit 13.5（`nvcc`）、TensorRT 11.5（`trtexec` 命令行工具及 Python 绑定）、OpenCV 4.6 开发库和 ffmpeg，可以直接使用。其中 `nvcc` 需要登录 shell 才会在 `PATH` 中，如果你在 IDE 或非登录终端里找不到它，请手动执行 `source /etc/profile.d/cuda.sh`。
6. 我们提供了一个在线数据标注平台 [RoboMark](https://robomark.unnc.space)，你可以使用用户名和密码自行注册账号。它支持创建数据集、上传图片、绘制标注框，并按训练/验证/测试集分割导出 YOLOv5、YOLOv8、YOLO Darknet、COCO 等格式。如果你需要自己标注或训练模型（见下方新增任务与附加题），可以考虑优先使用它；如果你在使用过程中碰到任何问题，可以通过 [issue](https://github.com/unnc-aim/RoboMark/issues) 向我们反馈。
7. 下方所有涉及目录和文件路径的部分，如果不是以 `/` 开头，则是均相对于你的仓库根目录的相对路径表示。请注意文件路径和命名的正确性。
8. 开发机由多人共用，同一个 ROS 网络中会同时运行多位同学的节点。为了互不干扰，你的所有 ROS2 节点和话题都必须放在以 `/2627assessment/自己的学校邮箱前缀/` 开头的命名空间下，其中“学校邮箱前缀”指你的学校邮箱 `@` 之前的部分。例如邮箱为 `hvysh2@nottingham.edu.cn`，则命名空间为 `/2627assessment/hvysh2/`。

   由于开发机上同时运行着其他同学的节点，不遵守命名空间规定会导致你的节点订阅到别人的话题。具体要求：
   - 每个节点的完整名称为 `命名空间 + 题目中给出的节点名称`，例如 `/2627assessment/hvysh2/video_publisher`。
   - 下方题目中出现的所有话题名和服务名（如 `/input_video`）均为简写，实际使用的名称为 `命名空间去掉末尾斜杠 + 题目中的名称`，例如 `/2627assessment/hvysh2/input_video`
   - 第 7 题的启动文件需要保证启动后所有节点都满足上述要求

## 特别提醒

- 在一切开始前，请配置好你的 git 仓库的基础设施，比如 .gitignore 等。你的远程仓库中禁止出现编译生成的二进制文件或者中间文件，模型文件，以及视频文件等大型文件。

## 场景说明

- 视频中出现的装甲板仅属于红方或蓝方两个阵营，编号范围为 1 ~ 7，不存在其他编号。
- 检测目标分为两类：**机器人**指整台机器人的边界框；**装甲板**指机器人身上的装甲板。
- 最终答辩时，我们会将 `/home/materials/input.mp4` 替换为一段未公开的同类录像。请不要针对公开视频的特定画面写死任何参数（例如固定坐标、只对某些帧生效的逻辑）。

## Dishes

1. 我想知道我们提供视频的分辨率、帧率等基本信息，请你写一个 Python 脚本 `scripts/video_info.py` 来在被运行是打印这些信息到终端。
2. 我想把这个视频转换成灰度视频，请你写一个 C++ 脚本 `scripts/video_to_grayscale.cpp` 来完成这个任务，并将结果保存在 `out/output_grayscale.mp4`。为这个脚本编写一个简单的 CMake 构建文件 `scripts/CMakeLists.txt`，输出可执行文件名为 `video_to_grayscale` 位于 `scripts/build/` 目录下，以便你我可以编译运行它。
3. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_publisher`，实现：
   - 读取 `/home/materials/input.mp4` 视频文件
   - 将视频帧以 `sensor_msgs/msg/Image` 消息类型发布到名为 `/input_video` 的话题
   - 发布频率应与视频的原始帧率相同
   - 提供一个名为 `/replay` 的服务，类型可以使用 `std_srvs/srv/Trigger`。每被调用一次，就从视频的第一帧重新开始发布，无论此时视频是否播放完毕；服务需要在节点启动后随时可调用，并且可以被反复调用
   - 请在 `docs/README.md` 中写明如何验证该服务
   - 请将该节点的代码放在 `src/video_publisher` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
4. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_processor`，功能如下：
   - 订阅 `/input_video` 话题，接收视频帧
   - 对接收到的视频帧进行边缘检测处理（可以使用 Canny 算法或者其他边缘检测算法）
   - 将处理后的视频帧发布到名为 `/output_edge_video` 的话题，消息类型同上
   - 请将该节点的代码放在 `src/video_processor` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
5. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `robot_detector`，功能如下：
   - 订阅 `/input_video` 话题，接收视频帧
   - 使用预训练的深度学习模型（例如 YOLOv5 或其他开源模型）、你自己标注并训练的模型，或者任何你能想得到的方法对视频帧中的**机器人**进行检测，来源不限，可以上网查找公开数据集训练的模型。如果在调试过程中发现环境不完善，可以询问审核学长学姐申请辅助安装（因为你没有sudo）。
   - 在检测到的机器人周围绘制边界框，并将处理后的视频帧发布到名为 `/output_detect_video` 的话题，消息类型同上
   - 请将该节点的代码放在 `src/robot_detector` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
6. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `video_saver`，功能如下：
   - 订阅 `/output_edge_video` 和 `/output_detect_video` 话题，接收处理后的视频帧
   - 将接收到的边缘检测视频帧保存为 `out/output_edge_video.mp4`
   - 将接收到的机器人检测视频帧保存为 `out/output_detect_video.mp4`
   - 请将该节点的代码放在 `src/video_saver` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
7. 编写一个 ROS2 启动文件 `src/project_bringup/launch/project_bringup.launch.py`，它能够合理启动上述所有 ROS2 节点，让一切正常运行。
8. 编写一个 README 文件 `docs/README.md`，详细说明如何设置环境、安装依赖、运行各个脚本和 ROS2 节点，以及如何验证结果。此外请包含一份**性能报告**，内容为在开发机上处理公开视频的实测数据：
   - 平均处理帧率（FPS）
   - 单帧端到端耗时（平均值，如有需要也可以给出最大值或分位数）
   - 运行环境说明（模型及其来源、是否使用 GPU 等）
   - 计时口径统一采用端到端时间：从视频帧读入，经检测与追踪处理，到结果输出为止的全部耗时，并在报告中说明你的测量方法
9. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `armor_detector`，实现装甲板检测与阵营识别：
   - 订阅 `/input_video` 话题，接收视频帧
   - 检测画面中的**所有装甲板**，并判断每个装甲板的阵营（红方 / 蓝方）。方法不限，可以使用公开的预训练模型、你自己标注并训练的模型（见附加题第 3 题），或者传统计算机视觉方法
   - 在检测到的装甲板周围绘制边界框和 2D 定位点（边界框中心），边界框颜色应能区分红蓝阵营，并将处理后的视频帧发布到名为 `/output_armor_video` 的话题，消息类型同上
   - 将每帧的检测结果以结构化消息发布到名为 `/armor_detections` 的话题，每帧一条，每条消息包含该帧中所有装甲板的阵营、边界框以及 2D 像素坐标 `(u, v)`。消息类型可以先使用 `vision_msgs/Detection2DArray`，完成附加题第 4 题后请改用你自定义的消息类型
   - 请将该节点的代码放在 `src/armor_detector` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
10. 扩展第 6 题的 `video_saver` 节点，增加订阅 `/output_armor_video` 话题，并将接收到的装甲板检测视频帧保存为 `out/output_armor_video.mp4`。

### 附加题（选做）

以下题目不计入基础要求，完成会作为加分项，也可以自由发挥扩充其他功能。

1. 编写一个 ROS2 节点，Python 或者 C++ 均可，节点名称为 `armor_tracker`，实现装甲板的运动轨迹追踪：
   - 订阅 `/armor_detections` 话题（以及绘制所需的 `/input_video` 话题），对连续帧中的装甲板进行关联，使同一个装甲板在不同帧中保持相同的追踪 ID（关联方法不限，例如最近邻、IoU 匹配、卡尔曼滤波、匈牙利算法等）
   - 将追踪结果（追踪 ID、当前位置、历史轨迹点）以结构化消息发布到话题，消息类型自定
   - 在视频帧上绘制每个追踪 ID 从出现到当前帧的完整移动轨迹，并将处理后的视频帧发布到名为 `/output_track_video` 的话题，消息类型同上
   - 将轨迹视频保存为 `out/output_track_video.mp4`，保存方式自定
   - 请将该节点的代码放在 `src/armor_tracker` 目录下，并提供相应的 `package.xml` 和 `CMakeLists.txt` 或 `setup.py` 文件以便编译和运行
2. 在第 9 题的基础上，增加对装甲板**编号（1 ~ 7）**的识别，将编号加入 `/armor_detections` 消息并标注在装甲板检测视频中。
3. 使用 [RoboMark](https://robomark.unnc.space) 标注属于你自己的数据集，并用于训练或微调你的检测模型：
   - 从公开视频中抽取帧作为图片，上传到 RoboMark 并创建数据集，为每个机器人或装甲板标注类别（装甲板需标注阵营，如已完成附加题第 2 题可包含编号）
   - 在 RoboMark 中设置训练集、验证集、测试集的分割比例并导出为 YOLO 格式
   - 使用导出的数据集训练或微调模型，并用它替换第 5 题或第 9 题中的模型
   - 标注数据和导出的数据集属于大型文件，同样禁止提交到远程仓库；请在 `docs/README.md` 中说明数据集的类别定义、标注数量和训练方法
4. 请新建一个单独的功能包来存放自定义的 msg 和 srv 文件（包名自定），并完成：
   - 定义装甲板检测消息：每条消息描述一帧中的所有装甲板，每个装甲板包含阵营、边界框、2D 像素坐标 `(u, v)`，如已完成附加题第 2 题还需包含编号；用它们替换第 9 题中 `/armor_detections` 话题的消息类型，并同步修改订阅方
   - 为第 3 题的 `/replay` 服务定义一个自定义 srv 类型，响应中至少包含是否成功以及当前重新播放的次数，并替换原有服务类型
   - 如已完成附加题第 1 题，再为追踪结果（追踪 ID、当前位置、历史轨迹点）定义自定义消息，替换原先的消息类型
   - 请保证 `colcon build` 后其他功能包可以正常引用这些接口，并在 `docs/README.md` 中说明各字段的含义和单位
