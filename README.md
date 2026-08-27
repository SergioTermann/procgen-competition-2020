# NeurIPS 2020 Procgen Competition — 技术复盘与提交代码

NeurIPS 2020 : Procgen Competition（OpenAI 主办，AIcrowd 承办）参赛方案存档：Ray / RLlib 训练框架改造、数据增广、多环境超参搜索，以及各轮次实际提交包与团队总结报告。

**成绩**：热身赛全球第 10；第一轮第 7（得分 0.8338）；第二轮 16 强。

**English**: Archive of our entry to the NeurIPS 2020 Procgen Competition — Ray/RLlib framework modifications, data augmentation, per-env hyperparameter search, actual submission bundles per round, and the full team retrospective (in Chinese).

## 比赛设定

- 16 个公开 + 4 个隐藏 Procgen 环境，输入 64×64×3 RGB，离散动作 15 维；
- 限制条件：8M 环境交互步、1×V100 + 8 vCPU + 16GB 显存 + 60GB RAM、训练时间 2 小时，提交源码逐环境独立训练测试；
- 考察深度强化学习的**样本利用率与泛化性**——Procgen 程序化生成关卡（位置/敌人/背景/难度均随机），无法靠过拟合拿分。

## 我负责的部分（郝帅）

1. **Ray / RLlib 训练框架使用与比赛代码改造**：基于官方 starter-kit 定制 custom PPO trainer（target 网络更新、`learn_on_batch` 内 replay buffer、RAD 数据增强接入 policy）、`ParallelRollouts` 采样→筛选→训练→同步迭代链路分析；
2. **数据增广**：torch 版数据增广实现，crop + 差帧 wrapper 在多环境上的效果测试；
3. **多环境超参搜索**：4×V100 上对 12 个 Procgen 环境的 clip_param / grad_clip / lr / vf_clip_param 网格搜索（下表为部分记录）：

| 环境 | clip_param | grad_clip | lr | vf_clip_param | reward |
| --- | --- | --- | --- | --- | --- |
| bossfight | 0.1 | 0.8 | 2e-4 | 10 | 6.92 |
| caveflyer | 0.5 | 0.5 | 3e-4 | 0.5 | 3.00 |
| chaser | 0.5 | 1.5 | 5e-4 | 0.5 | 2.84 |
| climber | 0.1 | 0.8 | 3e-4 | 1 | 2.07 |
| dodgeball | 0.1 | 0.8 | 3e-4 | 1 | 1.54 |
| heist | 0.1 | 0.5 | 5e-4 | 0.1 | 1.90 |
| jumper | 0.1 | 0.8 | 2e-4 | 1 | 2.50 |
| leaper | 0.1 | 0.5 | 2e-4 | 1 | 2.18 |
| maze | 0.1 | 0.8 | 3e-4 | 0.5 | 4.10 |
| ninja | 0.5 | 0.5 | 3e-4 | 10 | 3.84 |
| plunder | 0.1 | 0.5 | 3e-4 | 0.1 | 5.44 |

> RLlib 框架与比赛代码的源码级剖析见 [docs/Ray简介及比赛代码分析.pdf](docs/Ray简介及比赛代码分析.pdf)。

## 仓库结构

```
submission_code/          # 提交代码（starter-kit 定制版：custom PPO trainer、
                          #   procgen wrapper、IMPALA CNN/RNN、自动调参）
submissions/              # 各轮次实际提交包 + 分数截图 + 演示视频
│   ├── R1_150NR0.8338/   # 第一轮，得分 0.8338
│   └── R2_*/             # 第二轮多方案：CURL / RND / 超参变体 / RNN 变体
docs/
│   ├── 比赛总结报告.md    # 团队完整复盘（46 图）
│   ├── Ray简介及比赛代码分析.pdf
│   └── 游戏reward和动作.xlsx   # 逐环境手动通关记录的奖励/动作有效性
tensorboard-example-ppo-leaper/  # 一次训练的 TensorBoard 事件文件示例
```

## 团队与致谢

团队总结报告由李论通、刘名颂、郝帅合作完成：本人（郝帅）撰写第二章「Ray 并行框架」，刘名颂撰写 3.5 节「RND_PPO」，李论通撰写其余章节并汇总修订。完整报告见 [docs/比赛总结报告.md](docs/比赛总结报告.md)。

- 官方比赛主页：[aicrowd.com/challenges/neurips-2020-procgen-competition](https://www.aicrowd.com/challenges/neurips-2020-procgen-competition)
- 基线代码基于官方 starter-kit 与 [Procgen Benchmark](https://github.com/openai/procgen)

## License

MIT
