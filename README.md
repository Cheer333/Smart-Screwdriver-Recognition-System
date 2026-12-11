# 智能螺丝刀识别系统

主要功能：识别螺丝类型和尺寸，给出匹配批头。

## 主要工作

1. YOLO 模型的训练、迭代、量化、部署。

2. 电脑端测试程序和工具链的开发，应用于：

   1. 数据集的采集、清洗、错误样本的采集和补训；
   2. 螺丝尺寸匹配算法的计算校准；
   3. 与实际应用的 Android App 做对照试验，验证 `.pt` 导出为 `.onnx` 模型的等效性。

3. App 功能的开发，主要包括：

   1. 与固件端的通信协议开发、对接和联调，实现固件配网、扭力调节、亮度调节等功能；
   2. Android 端模型推理速度的优化，图传画面的帧率和稳定性优化；
   3. App 其他 bug 和问题的定位修复，个性化功能开发。

## 其他说明

1. 该仓库仅演示使用效果。
2. 电脑端测试程序用于开发过程，Android App 用于最终交付和用户使用。

## 演示视频

视频文件较大，不作为仓库文件托管，请从 Release 附件下载：

- [App 端效果演示](https://github.com/Cheer333/Smart-Screwdriver-Recognition-System/releases/download/v1.0.0/app-demo.mp4)
- [电脑端效果演示](https://github.com/Cheer333/Smart-Screwdriver-Recognition-System/releases/download/v1.0.0/pc-demo.mp4)

或前往 [Releases 页面](https://github.com/Cheer333/Smart-Screwdriver-Recognition-System/releases) 查看全部附件。
