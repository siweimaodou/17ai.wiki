# 需求
考试统分场景，精确识别老师的标记。正常情况下，老师在打分区用红色“勾”或者“斜线”标记某题的得分。实际场景，还包括“随意涂改”、“无填涂”、“双斜线涂改”、“黑色打勾”。识别器需要精确识别“红勾”、“黑勾”、“斜线”。技术指标希望能够满足：
## 
1. 召回率和准确率均希望达到99.5%以上。
2. 适应各种纸张、打印、彩色扫描的场景。

# 模型探索
本任务和mnist分类极其相似，在kaggle mnist竞赛，许多选手都实现了99.5%以上的精度。因此，决定从优秀的mnist算法中，选择适合本任务的算法。
1. 模型一：https://towardsdatascience.com/going-beyond-99-mnist-handwritten-digits-recognition-cfff96337392
2. 模型二(resnet18)：https://www.kaggle.com/tonysun94/pytorch-1-0-1-on-mnist-acc-99-8/comments
3. 开发过程参考三：https://bbs.dian.org.cn/topic/618/%E4%BD%BF%E7%94%A8pytorch%E9%80%90%E6%AD%A5%E6%90%AD%E5%BB%BA%E4%B8%80%E4%B8%AA%E5%9B%BE%E5%83%8F%E5%88%86%E7%B1%BBproject

# 数据准备
先准备一个小的数据集，把resnet18走通。与此同时，请数据小伙伴准备训练和测试用数据集，数据集的规模参考mnist。
## 数据预处理classifierDataPreprocess.py
生成图片路径对应标签的数据文件train_set.txt、test_set.txt、label2index.json; 每行表示一个样本，每个样本由路径和标签组成，两者通过空格隔开。后续数据会有调整，这一步后面会经常用到。train_set.txt片段如下：
    `/data/share/libing.chen/data/scoreData/data/blackTick/1516625680_73790000_870.jpg 2`
    `/data/share/libing.chen/data/scoreData/data/redTick/1516603178_56190000_870.jpg 0`
    `/data/share/libing.chen/data/scoreData/data/redTick/1516603167_46530000_417.jpg 0`
## TickDataloader类
重载Dataset类的_len_和_getitem_内置函数，其中_len_用于输出数据的个数，_getitem_用于通过索引值输出对应索引位置的数据。
该类完成后，简单测试一下加载的数据是否正常。正常情况下，dataLoader.next()应该返回图像tensor和标签tensor。

# 算法跑通&baseline

# 模型部属
