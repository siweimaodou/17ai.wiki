# 基本环境：
Anaconda创建环境：
conda create -n py36 python=3.6 

删除环境：
conda remove -n py36 --all

激活环境：
conda activate py36

退出环境：
conda deactivate

查看环境：
conda info --envs

使用conda安装包：
conda install torch==1.6.0

使用pip安装包：
pip install torch==1.6.0

pip使用清华镜像：
pip install torch==1.6.0 -i https://pypi.tuna.tsinghua.edu.cn/simple


# 复制现有环境
conda导出已有环境：
conda env export > environment.yaml

conda导入：
conda env create -f environment.yaml

pip导出：
pip freeze > requirements.txt

pip导入：
pip install -r requirements.txt
