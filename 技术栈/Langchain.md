# 环境配置

## 安装conda

conda是一个**包管理**和**环境管理**工具

1. 安装Miniconda（轻量级conda）
2. 配置`PATH`环境环境变量：`安装目录\miniconda3\`，`安装目录\miniconda3\Scripts`，`安装目录\miniconda3\Library\bin`
3. `conda env list`命令列出环境

## 安装虚拟环境

1. `conda create --name 环境名 python=py版本：创建虚拟环境并指定python版本
2. `conda init`：初始化虚拟环境
3. `conda activate 环境名`：进入虚拟环境

## 安装langchain包

优先使用conda install，若conda没有，使用pip install（conda依赖检查更严格）

进入虚拟环境后：
1. `conda install langchain==1.2.12`：安装langchain并指定版本，失败了就用`pip`
2. `conda list`或`pip list`列出已安装包