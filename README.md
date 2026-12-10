# CIFAR-10 分类实训作业

| 项目 | 内容 |
| --- | --- |
| 课程 | 机器学习（第一次课 CIFAR-10 分类实训） |
| 班级 | 机器241（科创） |
| 姓名 | 刘进熙 |
| 学号 | 32407700014 |

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `cifar10_tutorial.ipynb` | PyTorch 官方教程 *Training a Classifier*，已完整运行，代码单元带有执行输出 |
| `cifar_net.pt` | 训练 2 轮后保存的网络权重（`state_dict`） |
| `LICENSE` | 上游 PyTorch Tutorials 的 BSD 许可证 |
| `README.md` | 本文件 |

## 实验流程

1. 用 `torchvision.datasets.CIFAR10` 载入 CIFAR-10：训练集 50,000 张、测试集 10,000 张，均为 32 × 32 彩色图，共 10 类。
2. 一批 4 张送入网络，形状为 `[4, 3, 32, 32]`。
3. 定义两层卷积 + 三层全连接的 `Net`，用交叉熵损失和带动量的 SGD 训练 2 轮。
4. 保存权重，重新载入后在测试集上统计 `correct / total` 得到准确率。

## 主要结果

训练 2 轮（每轮 12,500 个小批次，每批 4 张）后，窗口平均损失从 2.220 降到 1.332：

| 轮次 | 批次 | 平均损失 |
| --- | --- | --- |
| 1 | 2,000 | 2.220 |
| 1 | 12,000 | 1.544 |
| 2 | 2,000 | 1.454 |
| 2 | 12,000 | 1.332 |

全测试集（10,000 张）准确率 **53%**，远高于 10 类均匀猜测的 10%。

各类准确率：

| 类别 | 准确率 | 类别 | 准确率 |
| --- | --- | --- | --- |
| car（汽车） | 76.4 % | frog（蛙） | 66.1 % |
| ship（船） | 71.3 % | horse（马） | 59.1 % |
| truck（卡车） | 58.7 % | dog（狗） | 54.0 % |
| cat（猫） | 45.9 % | plane（飞机） | 45.7 % |
| deer（鹿） | 37.2 % | bird（鸟） | 22.3 % |

第一批 4 张测试图的真实类别是 cat / ship / ship / plane，预测为 cat / car / ship / ship，
即 3 张正确、1 张把船判成了卡车。4 张里错 1 张就是 25 个百分点，说明小样本不能代表整体表现。

## 运行环境

- Python 3.13，PyTorch 2.15.0+cpu，torchvision 0.29.2（CPU）
- 运行方式：在仓库根目录执行 `jupyter notebook`，打开 `cifar10_tutorial.ipynb` 后 Run All。
- 首次运行会自动把 CIFAR-10 下载到 `./data`（约 163 MB），该目录不入库。
- 因在 Windows 上运行，两个 `DataLoader` 的 `num_workers` 已由 2 改为 0（教程中提示了该平台的注意事项）。

## 来源

- 教程笔记本：[pytorch/tutorials @985b961](https://github.com/pytorch/tutorials/blob/985b9614dfbd81bfbe188b9f40a47805387bc1aa/_downloads/4e865243430a47a00d551ca0579a6f6c/cifar10_tutorial.ipynb)
- 数据集：[CIFAR-10, Krizhevsky](https://www.cs.toronto.edu/~kriz/cifar.html)
