# ids-baseline

在 CIC-IDS2017 公开数据集上走通一个入侵检测 baseline，作为进入课题组的第一份交付。

## 项目内容

读数据 → 探索分布 → 清洗 → 特征选择 → 训练随机森林 → 混淆矩阵与指标 → 结论。

核心问题：在攻击样本极端稀少（<0.5%）的流量数据上，为什么准确率没有意义，应该看什么指标。

## 数据

- 来源：UNB CIC-IDS2017（MachineLearningCSV 版本）
- 说明：数据文件不进仓库（见 .gitignore），下载后放在本地 `data/` 目录

## 运行

```bash
uv sync
uv run jupyter lab
```

## 环境

- Python 3.12（uv 管理）
- pandas / numpy / matplotlib / scikit-learn / jupyterlab
