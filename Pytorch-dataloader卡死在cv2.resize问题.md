### 问题描述
pytorch训练一个epoch, 执行predict进行评估；训练数据加载卡死在cv2.resize。

具体问题出现在https://github.com/songdejia/EAST工程中

### 问题原因
这是一个opencv多线程卡死的问题。

训练中dataloader使用了cv2.resize； predict中也使用了cv2.resize； 可能是opencv内部互锁的问题。

### 解决办法
第一种）升级opencv-python到3.4.2以上。

第二种）关闭opencv的多线程。
cv2.setNumThreads(0)
cv2.ocl.setUseOpenCL(False)