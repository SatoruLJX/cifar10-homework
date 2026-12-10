# CIFAR-10 分类实训作业

| 项目 | 内容 |
| --- | --- |
| 课程 | 机器学习（第一次课 CIFAR-10 分类实训） |
| 班级 | 机器241（科创） |
| 姓名 | LJX |
| 学号 | 32407700014 |

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `cifar10_tutorial.ipynb` | PyTorch 官方教程 *Training a Classifier*，已在 Jupyter 中完整运行，代码单元带有执行输出 |
| `cifar_net.pt` | 训练 2 轮后保存的网络权重（`state_dict`） |
| `LICENSE` | 上游 PyTorch Tutorials 的 BSD 许可证 |
| `README.md` | 本文件 |

## 实验流程

1. 用 `torchvision.datasets.CIFAR10` 载入 CIFAR-10：训练集 50,000 张、测试集 10,000 张，均为 32 × 32 彩色图，共 10 类。
2. 一批 4 张送入网络，形状为 `[4, 3, 32, 32]`。
3. 定义两层卷积 + 三层全连接的 `Net`，用交叉熵损失和带动量的 SGD 训练 2 轮。
4. 保存权重，重新载入后在测试集上统计 `correct / total` 得到准确率。

## 主要结果

<!-- 运行完成后填写 -->

## 运行环境

- Python 3.13，PyTorch 2.14.1，torchvision 0.29.1（CPU）
- 运行方式：在仓库根目录执行 `jupyter notebook`，打开 `cifar10_tutorial.ipynb` 后 Run All。
- 首次运行会自动把 CIFAR-10 下载到 `./data`（约 163 MB），该目录不入库。

## 来源

- 教程笔记本：[pytorch/tutorials @985b961](https://github.com/pytorch/tutorials/blob/985b9614dfbd81bfbe188b9f40a47805387bc1aa/_downloads/4e865243430a47a00d551ca0579a6f6c/cifar10_tutorial.ipynb)
- 数据集：[CIFAR-10, Krizhevsky](https://www.cs.toronto.edu/~kriz/cifar.html)
