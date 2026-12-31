# FHE Efficiency Comparison｜加密图像检索实验

![TenSEAL](https://img.shields.io/badge/TenSEAL-235585?style=flat-square) ![BFV](https://img.shields.io/badge/BFV-087E83?style=flat-square) ![CKKS](https://img.shields.io/badge/CKKS-6554A4?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-98501C?style=flat-square)

**同一张图像，换一种数值表示，检索成本会怎样变化？** 以 CelebA 的 2,500 张图像为图库，使用 5 张查询图观察原图回查与库外近邻检索，再分别记录加密、匹配和解密耗时。

| 图像尺寸 | 基准密文大小 | 库内回查 | 库外查询 |
| :---: | :---: | :---: | :---: |
| 64 × 64 | 约 2 MB／张 | 2 张均命中原图 | 3 张返回近邻 |

> 匹配程序在密文上计算向量差，随后由持有私钥的进程解密差值并计算平方和。下文区分了设计示意与脚本实际执行的步骤。

## 目录

[基准结果速览](#基准结果速览) · [实验设计](#实验设计) · [匹配过程](#匹配过程) · [实验结果](#实验结果) · [本地复现](#本地复现)

---

## 基准结果速览

```mermaid
xychart-beta
    title "单张图像处理时间（毫秒）"
    x-axis ["BFV 加密", "CKKS 加密", "BFV 匹配", "CKKS 匹配", "BFV 解密", "CKKS 解密"]
    y-axis "ms" 0 --> 36
    bar [28, 33, 26, 31, 11, 12]
```

在这组配置下，BFV 和 CKKS 的单张加密时间分别为 **28 ms** 和 **33 ms**。每一对柱子比较同一个环节。整库查询还要遍历候选，测量时应单独计时。

## 实验设计

图像上传到远端后，存储和计算可能由不同角色负责。仅在传输和存储时加密，仍会让负责传统像素运算的进程接触原图。本实验将两幅图像的逐元素相减移到密文上，并观察这一处理方式需要多少时间和存储空间。

| 设计项 | 实验设置 | 观察目的 |
| --- | --- | --- |
| 图库 | 从 CelebA 选取 2,500 张人脸图像 | 比较同一图库上的处理开销 |
| 预处理 | 原图 178 × 218，裁剪并缩放至 64 × 64 | 统一像素位置与输入尺寸 |
| 标签 | 采用前 1,000 项身份及属性标注 | 核对命中样本的附加信息 |
| 查询 | 2 张库内原图，3 张库外图像 | 分开观察原图回查与近邻返回 |
| BFV | 整数向量，基准明文模数 65,537 | 处理离散像素值 |
| CKKS | 近似数值向量，基准缩放因子 2⁴⁰ | 观察近似计算的开销 |

**输入维度取决于通道数。** 灰度图展平后为 4,096 维，RGB 图像为 12,288 维。当前脚本直接展平像素数组，保留输入的通道数。复现时应确保图库与查询图片的模式相同，并记录实际维度。示例建议统一使用 RGB，便于匹配脚本恢复图片。

## 匹配过程

![图库加密、查询与结果返回流程](docs/images/workflow.png)

上图展示客户端与服务端的分工，虚线标出的结果再加密与传输属于可选设计。下图对应仓库中实际执行的计算步骤。

```mermaid
flowchart TD
    A[图库图像] --> B[裁剪、缩放、展平]
    B --> C[BFV 或 CKKS 加密]
    C --> D[(SQLite 密文图库)]
    Q[查询图像] --> E[相同预处理与公钥加密]
    D --> F[逐条执行密文向量减法]
    E --> F
    F --> G[持有私钥的匹配进程解密差值]
    G --> H[计算平方和并比较距离]
    H --> I[解密候选图像并输出标签]
```

设查询图像展平后为 $q$，第 $j$ 张候选图像为 $x_j$。匹配程序比较平方欧氏距离

$$
D_j = \sum_{i=1}^{d}(q_i-x_{j,i})^2
$$

平方根在非负区间上单调递增，直接比较平方和即可保留距离排序。这个指标对人脸在画面中的位置、背景和明暗变化都很敏感。两张照片即使属于同一个人，也可能因构图差异而有较大的像素距离。

### 哪些运算接触明文

[匹配脚本](tenseal_matching.py) 中的 `compute_euclidean_distance` 先做密文减法，再用私钥解密差值向量，在明文上计算平方和。匹配进程因此能够读取逐像素差值。最终选中的图像也在该进程中解密。部署时需要把匹配进程纳入可信环境，不能将这一原型视为全程密态的云端最近邻检索。

## 实验结果

### 五张查询图像返回了什么

测试覆盖库内回查与库外检索两类查询。

- **库内回查**。编号 `000001.jpg` 和 `000706.jpg` 均返回对应原图，记录的相似度为 100%，身份与属性标签一致。
- **库外检索**。三张查询图均返回了候选。对比查询图与返回图，可以观察到脸部位置、发型等相似之处。原实验没有提供这三张图的身份判定真值。

这组样例用于检验检索流程。两次原图命中不足以估计总体准确率，程序显示的相似度也不能解释为身份相同的概率。

### 单张图像的处理成本

下表将基准实验的时间从秒换算为毫秒。各环节单独计时。

| 方案 | 加密 | 密文大小 | 匹配 | 解密 |
| --- | ---: | ---: | ---: | ---: |
| BFV | 28 ms | 2 MB | 26 ms | 11 ms |
| CKKS | 33 ms | 2 MB | 31 ms | 12 ms |

在这组基准下，两种方案的单张加密和匹配时间各相差 5 ms，解密相差 1 ms。**表中匹配时间按单张统计**，完整查询还涉及读取图库、遍历候选和输出结果。

### 查询批次的实际输出

![5 张查询图加密耗时统计](docs/images/query-batch.png)

这一批次共加密 5 张查询图，用时 0.129 秒，平均每张约 25.8 毫秒。截图中的 0.026 秒是查询图的平均加密时间，表中 BFV 的 26 毫秒是匹配时间，两者对应不同的操作。

### 改变参数后，加密时间如何变化

| 方案 | 调整项 | 参数变化 | 加密时间变化 | 原始记录增幅 |
| --- | --- | --- | ---: | ---: |
| BFV | `plain_modulus` | 65,537 → 786,433 | 28 → 31 ms | 11.1% |
| CKKS | `global_scale` | 2⁴⁰ → 2⁶⁰ | 33 → 35 ms | 6.1% |

按表中已舍入的毫秒数重新计算，BFV 增幅约为 10.7%，与原始记录中的 11.1% 有差异。原始精度未知，故分别标明。两个参数的作用不同，以上数字仅用于比较各方案在本次调整前后的耗时。

对于本实验的整数像素输入，BFV 在基准配置下耗时较短。若输入改成含小数的特征向量，CKKS 可以直接表示近似数值。此时需要另行评估误差对近邻排序的影响，当前五张查询样例无法回答这一问题。

## 本地复现

### 目录与运行条件

| 文件 | 作用 |
| --- | --- |
| [preprocess.py](preprocess.py) | 裁剪和缩放图像，当前入口会直接写回查询图目录 |
| [tenseal_encrypt.py](tenseal_encrypt.py) | 创建或载入上下文，展平图像并序列化密文 |
| [DBUploader.py](DBUploader.py) | 读取密文和标注，建立 SQLite 图库 |
| [tenseal_matching.py](tenseal_matching.py) | 遍历图库、计算距离、保存匹配结果 |
| [requirements.txt](requirements.txt) | 固定 NumPy、Pillow 和 TenSEAL 的版本 |

在独立的实验目录中运行。请使用有权处理的图像副本，保留原始数据备份。仓库只提供代码和文档，数据、密钥、密文及数据库由本地实验生成或准备。

```bash
git clone https://github.com/zhangqiaoer/fhe-efficiency-comparison.git
cd fhe-efficiency-comparison
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

使用有 TenSEAL 0.3.14 兼容安装包的 Python 环境。准备好尺寸和通道一致的图片，保留图像原始文件名，使其能与标注对应。

```text
Anno/
├── identity_CelebA.txt
└── list_attr_celeba.txt
data/
├── storage_imgs/     图库图片副本
└── matching_imgs/    查询图片副本
```

### 以 BFV 基准组为例

在干净的实验目录里依次运行以下命令。第一次加密生成上下文，查询时复用该组公钥。匹配时由可信进程载入相应的私钥上下文。

```bash
python tenseal_encrypt.py -a BFV -m 65537 -i data/storage_imgs -o data/enc_storage_imgs
python DBUploader.py -i data/enc_storage_imgs -db encrypted_images.db
python tenseal_encrypt.py -a BFV -i data/matching_imgs -o data/enc_matching_imgs -c keys/public_context
python tenseal_matching.py -a BFV -i data/enc_matching_imgs -db encrypted_images.db -c keys/private_context -o data/result
```

复现 CKKS 基准组时，另用独立目录，将三个算法选项改为 `-a CKKS`，首次加密把 `-m 65537` 换成 `-g 1099511627776`。脚本中两个参数的实际默认值分别为 786,433 和 2⁶⁰，显式传参可以避免将调整组当作基准组。不同实验组应分别保存上下文、密文和数据库。

建议分别记录每张图片的处理时间、完整查询耗时、密文文件大小及命中的文件名。先用库内原图做回查，再观察库外图的近邻结果。

[GPLv3 许可](LICENSE) · [原版简体中文实验笔记](readme/README.zh-CN.md) · [原版繁体中文实验笔记](readme/README.zh-TW.md)
