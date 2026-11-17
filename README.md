# Robotics Foundation Models

从 nanoGPT 学到的训练流程出发，沿三套官方实现阅读机器人模型。每个方向选一个项目，先追踪一条训练样本从输入到 loss，再看推理怎样使用训练好的模型。

| 方向 | 官方源码 | 阅读重点 |
| --- | --- | --- |
| VLA | [SmolVLA / LeRobot](https://github.com/huggingface/lerobot) | 图像、指令和状态怎样生成连续动作片段 |
| WM | [iVideoGPT](https://github.com/thuml/iVideoGPT) | 视频如何压缩成 token，动作如何影响未来帧预测 |
| WAM | [RynnVLA-002](https://github.com/alibaba-damo-academy/RynnVLA-002) | 动作预测与未来观测预测怎样在同一模型中训练 |

## 阅读顺序

1. **WM**。从 `wm/iVideoGPT/train_gpt.py` 跟踪视频输入、token 和 labels，接着读 `train_tokenizer.py` 理解视觉 token 的来源。动手时可以从官方 64×64 动作条件预测示例开始。
2. **VLA**。从 `vla/lerobot/src/lerobot/policies/smolvla/modeling_smolvla.py` 的 `forward()` 和 `sample_actions()` 对照学习 flow matching 训练和连续动作生成。
3. **WAM**。从 `wam/RynnVLA-002/README.md` 的 LIBERO 数据准备部分了解两类样本，再跟进 `rynnvla-002/pretrain_solver_awm_w_ck_action_head.py`。首轮以读源码为主，官方训练脚本配置为 7B 模型、默认每节点 8 个进程。

## 源码版本

三个目录保存 GitHub 官方归档的源码快照。上游提交如下，普通 Git checkout 即可浏览这些文件。

| 目录 | 上游提交 |
| --- | --- |
| `vla/lerobot` | [`7910c20`](https://github.com/huggingface/lerobot/tree/7910c20a75834ad3fa6a9792df4d44a614d1bba6) |
| `wm/iVideoGPT` | [`d601d5c`](https://github.com/thuml/iVideoGPT/tree/d601d5cac9e96c6aa0c17cb37ed6a7c7ca1fb210) |
| `wam/RynnVLA-002` | [`e548ccc`](https://github.com/alibaba-damo-academy/RynnVLA-002/tree/e548ccc2977ba4fc06013de18192fa6245e454a4) |

需要运行时，可以从官方页面获取对应权重和数据。

- VLA · [SmolVLA 预训练权重](https://huggingface.co/lerobot/smolvla_base) · [LeRobot 微调说明](https://huggingface.co/docs/lerobot/main/smolvla)
- WM · [iVideoGPT 权重和训练说明](https://github.com/thuml/iVideoGPT)
- WAM · [RynnVLA-002 权重](https://huggingface.co/Alibaba-DAMO-Academy/RynnVLA-002) · [LIBERO 训练和评测说明](https://github.com/alibaba-damo-academy/RynnVLA-002)
