# Roll-JEPA on Jetson

在 Jetson AGX Orin 64GB 上做的一次**非官方 LIBERO 仿真复现实验**。本实验问的是：把作者的任务 ID 换成文本条件，用少量示范训练后，策略能否执行整项未见的任务？没有连接或评估真机。

## 方法

- 基于上游 Roll-JEPA 源码开展实验，使用 ResNet-18 与三层 Transformer 适配器编码腕部图像。使用预训练 ResNet-18，第 29 轮解冻。
- 用冻结的 all-MiniLM-L6-v2 编码指令，替换学习型任务 ID。图像、指令、末端位姿拼接后交给动作 MLP，每次预测 16 步、执行前 9 步，再读新观测。
- 训练保留 Roll-JEPA 的未来特征滚动预测辅助损失；推理不用未来预测分支，也不更新权重。
- 34 个训练任务，每项 5 条录制的仿真示范，共 170 条；另留 2 项验证和 4 项 LIBERO-Long 盲测。共训练 43 轮、146,415 步；FP32、batch 8。

## 实测

| 测试 | 成功 / 有效回合 |
| --- | ---: |
| 已见任务（4 项） | 20/20 |
| 整项未见任务（4 项） | 0/20 |
| 组合指令 | 0/10；严格配对 0/5 |
| 同一批未见任务的输入图像扰动 | 0/20 |

视觉扰动不是移动场景里的物体，干净画面的未见组也为 0/20，所以结果不能量化扰动额外造成的影响。没有复现作者全量 A40，也没有运行本地去预测项消融。作者的 96.7% 来自所有任务均在训练中出现、每项 50 次的不同协议，不能与此表直接比较。

## 工件说明

[查看 Releases](../../releases)。录像是本次保存的仿真回放，不覆盖所有评估回合。若下载实验模块权重，请注意它排除了 ResNet-18 骨干和独立的 MiniLM 编码器，不能单独重现完整策略成绩；不含优化器状态或训练语料。

## 引用与来源

- [teee000/Roll-JEPA](https://github.com/teee000/Roll-JEPA)（本次使用的上游快照标识：`a5cb4fa`）：策略、训练与潜空间预测设计。
- [LIBERO / Liu 等，Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://github.com/Lifelong-Robot-Learning/LIBERO)：仿真场景、原始示范与任务评估；[项目许可](https://github.com/Lifelong-Robot-Learning/LIBERO/blob/master/LICENSE)。
- [Torchvision ResNet-18](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html)：视觉骨干初始化；[all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)：冻结文本编码器。

这是独立的实验记录，不是 Roll-JEPA 官方发布。不在此重新分发上游源码、原始数据集、第三方模型文件或完整训练存档。