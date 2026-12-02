---
sidebar_position: 4
title: 实验
---

# 课程实验

课程设置一次开发环境配置、三次单人实验和一次多人 Final Project。

:::info[LAB0 已正式发布]

截止时间为 **2026-09-21 06:00**。截止后仍可提交；每迟交 1 天，扣除该实验成绩的 10%。

:::

## 实验总览

:::info[LAB4 开发资料已发布]

**多智能体协作强化学习**，**3–4 人一组**，截止时间为 **2027 年 1 月 4 日 06:00**。<a href="/assets/files/alml-public/labs/lab4.pdf" download>下载实验文档</a> · <a href="/assets/files/alml-public/labs/lab4-starter.zip" download>下载开发包 ZIP</a> · [学生仓库](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB4)。

**OJ 暂未开放提交**，教师完成分组绑定并通知开放后再提交。开放后，全组每天共享两次受理额度；[OJ 大作业页面](https://oj.temaurinum.moe/lab4.html)保留组内最优的完整有效提交。小组报告 PDF 和训练复现包提交至 [Blackboard](https://bb.ustc.edu.cn/)。

:::

:::info[LAB2 已正式发布]

OJ 再次提交最晚时间为 2026 年 11 月 30 日 06:00。首次提交在此后仍可进行。迟交按正式截止时间计算。

**神经网络如何学习不同频率的信号**，个人完成，CPU 即可。截止时间为 **2026 年 11 月 23 日 06:00**。<a href="/assets/files/alml-public/labs/lab2.pdf" download>下载实验文档</a>，并从[学生仓库](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB2)获取代码、数据和环境文件。

实验报告上传 [Blackboard](https://bb.ustc.edu.cn/)，单个 `submission.py` 上传 [OJ 的 LAB2](https://oj.temaurinum.moe/labs/lab2-frequency-learning/)，不接收其他文件。

**10 月 23 日更新：**最终性能基准调整为 `scale=0.25, lr=0.003, lam=0`，已有提交统一重评。性能分仍为 10 分，按基准与提交的汇总 RMSE 比例折算；代码 40 分、报告 50 分及 800 次更新预算不变。请使用更新后的实验文档，观察阶段的对照配置不变。

**10 月 24 日文档更正：**将原评分表中的“复现与独立核验 2 分”明确标注为任务六，报告六项分值为 **8 + 12 + 14 + 10 + 4 + 2 = 50 分**。该项包括复现记录 1 分、AI 使用说明及可复核自检 1 分；可引用已有核验，无需新增实验。

任务一的梯度核验说明也已补全：分别列出“有限差分与 NumPy”和“PyTorch 与 NumPy”的比较公式及阈值，并说明检查输出与报告要求。

:::

:::info[LAB1 已正式发布]

截止时间为 **2026 年 10 月 19 日 06:00（北京时间）**，报告与代码适用同一截止时间。实验报告上传 [Blackboard](https://bb.ustc.edu.cn/)，`submission.py` 单独上传 [OJ](https://oj.temaurinum.moe/)，不接收其他文件。

:::

| 编号 | 标题 | DDL | 入口 |
|:---|:---|:---|:---|
| **LAB0** | 机器学习开发环境配置 | **2026-09-21 06:00** | <a href="/assets/files/alml-public/labs/lab0.pdf" download>实验文档 ↓</a> · <a href="https://oj.temaurinum.moe/labs/lab0-environment/" target="_self">OJ</a> |
| **LAB1** | 线性回归与正则化（单人） | **2026-10-19 06:00（北京时间）** | <a href="/assets/files/alml-public/labs/lab1.pdf" download>实验文档 ↓</a> · [代码与数据](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB1) · <a href="/assets/files/alml-public/labs/lab1/submission.py" download>参考 submission.py ↓</a> · [Blackboard](https://bb.ustc.edu.cn/) · [OJ](https://oj.temaurinum.moe/) |
| **LAB2** | 神经网络如何学习不同频率的信号（单人） | **2026-11-23 06:00** | <a href="/assets/files/alml-public/labs/lab2.pdf" download>实验文档 ↓</a> · [代码与数据](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB2) · [Blackboard](https://bb.ustc.edu.cn/) · [OJ](https://oj.temaurinum.moe/labs/lab2-frequency-learning/) |
| **LAB3** | 少量标签能否跨设备识别？（单人） | **2026-12-21 06:00** | <a href="/assets/files/alml-public/labs/lab3.pdf" download>实验文档 ↓</a> · [代码与公开数据](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB3) · [Blackboard](https://bb.ustc.edu.cn/) · [OJ](https://oj.temaurinum.moe/labs/lab3-cross-device-recognition/) |
| **LAB4** | 多智能体协作强化学习（3–4 人小组大作业） | **2027-01-04 06:00** | <a href="/assets/files/alml-public/labs/lab4.pdf" download>实验文档 ↓</a> · <a href="/assets/files/alml-public/labs/lab4-starter.zip" download>开发包 ZIP ↓</a> · [学生材料](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB4) · [Blackboard](https://bb.ustc.edu.cn/) · [OJ（提交待开放）](https://oj.temaurinum.moe/lab4.html) |

## 已发布内容

### LAB0 机器学习开发环境配置

配置 Git、Miniforge/Conda 和 VS Code，安装 NumPy、scikit-learn 与 PyTorch，并运行课程提供的验证程序。程序把确定性的机器学习计算结果与当前账户学号组合后生成 SHA256，由 TensorJudge 验证环境是否正确。

LAB0 同时提供 Windows 与 macOS 操作说明，不要求 GPU。

### LAB1 线性回归与正则化

个人完成，预计 8–10 小时。使用材料中的 `environment.yml` 新建 `ai3002-lab1` 环境，补全 `src/submission.py`，完成学习率和正则化参数的联合调整、评估对照及最终测试。最终配置写入 `get_config()`；OJ 依据提交代码按统一的梯度下降训练规则评测。

- **报告 50 分**：将 `学号-姓名-LAB1.pdf` 上传至 [Blackboard](https://bb.ustc.edu.cn/)。
- **代码 40 分、最终性能 10 分**：仅将 `submission.py` 上传至 [OJ](https://oj.temaurinum.moe/)。
- 结果目录、模型文件及压缩包不作为提交文件。完整步骤见[实验 README](https://github.com/Intelligent114/ALML_public/blob/main/LABs/LAB1/README.md)。

### LAB2 神经网络如何学习不同频率的信号

使用 NumPy 手写前向与反向传播并核验梯度，使用 PyTorch 完成频率学习观察、学习率与输入尺度及正则化的联合选参、稀疏含噪反例和二维图像重建。新建 `ai3002-lab2` 环境，所有命令从 LAB2 根目录运行；只修改 `src/submission.py`，按统一的 800 次更新预算完成实验。

- **报告 50 分**：将 `学号-姓名-LAB2.pdf` 上传至 [Blackboard](https://bb.ustc.edu.cn/)。
- **代码 40 分、最终性能 10 分**：仅将 `submission.py` 上传至 [OJ 的 LAB2](https://oj.temaurinum.moe/labs/lab2-frequency-learning/)。最终配置写入 `get_config()`，OJ 使用该配置统一重新训练并评测。
- 报告与代码截止时间均为 **2026 年 11 月 23 日 06:00**。不接收模型、结果目录、压缩包或其他代码；完整步骤见[实验运行说明](https://github.com/Intelligent114/ALML_public/blob/main/LABs/LAB2/README.md)。

### LAB3 少量标签能否跨设备识别？ {/* #lab3 */}

利用两台设备对同一物体的配对观测和少量训练标签，比较不同表示与分类器在新设备上的表现。打乱配对再做一次对照，检验模型是否用到了配对信息。先阅读<a href="/assets/files/alml-public/labs/lab3.pdf" download>实验 PDF</a>，从[学生仓库](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB3)获取代码、环境文件和六份公开数据。

两项提交均于 **2026 年 12 月 21 日 06:00** 截止。

- **报告 50 分**。将 `学号-姓名-LAB3.pdf` 提交至 [Blackboard](https://bb.ustc.edu.cn/)。
- **代码 30 分、跨设备性能 20 分**。只提交一个 `submission.py` 至 [OJ 的 LAB3](https://oj.temaurinum.moe/labs/lab3-cross-device-recognition/)。

### LAB4 多智能体协作强化学习 {/* #lab4 */}

3–4 人一组，训练厨房环境中的协作策略，比较同策略协作、陌生队友协作和新地图迁移的表现。网络结构、强化学习算法、训练地图、队友池及改进路线由小组决定；项目须包含通过环境交互学习的强化学习策略。允许规则和规划模块辅助，但须说明其作用并检验学习带来的实际改进。

先阅读<a href="/assets/files/alml-public/labs/lab4.pdf" download>实验 PDF</a>，下载<a href="/assets/files/alml-public/labs/lab4-starter.zip" download>开发包 ZIP</a>，按说明在 Linux / WSL2 中创建 `ai3002-lab4` 环境。开发包包含环境文件、公开地图、生成规则、评估工具和 `src/submission.py` 接口；也可从[学生仓库](https://github.com/Intelligent114/ALML_public/tree/main/LABs/LAB4)获取。

- **实验任务**：建立可复核的强化学习基准，检验两个改进方向，在独立的队友与地图集合上评估，并完成最终配置冻结、复现与分工记录。
- **OJ 提交**：上传一个 ZIP，根目录包含 `submission.py`、推理所需模型权重和本组 Python 模块。压缩及解压大小均不超过 512 MiB，最多 2000 个文件。正式推理使用 CPU，详细接口与资源限制见实验文档。
- **Blackboard 提交**：每组由一名代表上传小组报告 PDF 和训练复现压缩包；报告注明全体成员、分工及榜单采用的最优提交编号。
- **提交额度与择优规则**：分组绑定后，组内任一已绑定成员均可提交，全组每天共享两次受理额度。系统按综合平均订单保留组内最优的完整有效提交，同值保留较早提交；较差或失败的新提交不会覆盖最优结果。组间按统一评测的相对表现排名。

**OJ 提交、报告与训练复现包均于 2027 年 1 月 4 日 06:00 截止。OJ 当前暂未开放提交，分组名单与开放时间另行通知。**

:::note[提问与提交]

实验通过 [TensorJudge](https://oj.temaurinum.moe/) 评测。接受迟交；每迟交 1 天扣除 10% 分数。OJ 会标注迟交提交时间，但不会自动扣分，最终扣分由教师人工处理。对环境、实验框架或 OJ 有疑问时，请先搜索并通过[课程资料仓库的 GitHub Issues](https://github.com/Intelligent114/ALML_public/issues/new/choose)提问；不要公开学号、验证码、SHA256、完整个人实现或未公开答案。

:::
