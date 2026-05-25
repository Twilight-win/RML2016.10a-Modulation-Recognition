# RML2016.10a-Modulation-Recognition
Radio Modulation Recognition with RML2016 Dataset | 基于 RML2016 数据集的无线电调制识别与信号处理

## 📖 项目简介
本项目基于经典无线电调制识别数据集 **RML2016.10a**，实现了从数据加载、预处理、可视化到深度学习模型训练、评估的完整流程，适用于通信信号处理、调制分类相关的学习与研究。
代码主要由AI生成，或许有错误或者有地方值得改进，欢迎发表自己看法。

## 📊 数据集说明
- **数据集名称**：RML2016.10a
- **信号格式**：(2, 128) 维度的I/Q两路时序信号
- **调制类型**：11种（BPSK、QPSK、8PSK、QAM16、QAM64、GFSK、CPFSK、PAM4、WBFM、AM-DSB、AM-SSB）
- **信噪比范围**：-20dB ~ 18dB，步长2dB
- ⚠️ **重要注意事项**：
  - 数据集因版权与体积限制，**不上传至GitHub**，请自行下载并放置在本地项目根目录
  - 数据集文件名为 `RML2016.10a_dict.pkl`，请确保文件名与代码中路径一致
  - 已通过 `.gitignore` 严格屏蔽数据集文件，避免误上传
  - 数据集在kaggle上下载，注意数据集的信息


## 🛠️ 环境依赖
项目依赖如下Python库，可通过 `requirements.txt` 一键安装：
```bash
pip install -r requirements.txt

- ⚠️ **重要注意事项**：
  - 代码用的


## 🚀 快速开始（从0到1运行项目）
### 1. 克隆仓库（把GitHub代码拉到本地）
```bash
git clone https://github.com/Twilight-win/RML2016.10a-Modulation-Recognition.git
cd RML2016.10a-Modulation-Recognition

pip install -r requirements.txt

### 2. 准备数据集（关键步骤）
下载 RML2016.10a 数据集，将 RML2016.10a_dict.pkl 放在项目根目录（和 RML_1.ipynb 同级）

### 3.运行 .ipynb 文件
RML_1为卷积处理，模型较为简单。
而RML_2为CNN+LSTM模型处理，还对单独的信噪比的准确率进行了分析。


## 📄 开源协议
本项目采用 [MIT License](sslocal://flow/file_open?url=LICENSE&flow_extra=eyJsaW5rX3R5cGUiOiJjb2RlX2ludGVycHJldGVyIn0=) 开源协议，你可以自由使用、修改、分发本项目的代码，仅需保留原作者版权声明即可。

## 📧 联系方式
如有问题或建议，可通过GitHub Issues联系我。