Anaconda创建环境：

//下面是创建python=3.6版本的环境，取名叫py36

conda create -n py36 python=3.6 

 

删除环境（不要乱删啊啊啊）

conda remove -n py36 --all

 

激活环境

//下面这个py36是个环境名

conda activate py36      (conda4之前的版本是：source activate py36 )

 

退出环境

conda deactivate    (conda4之前的版本是：source deactivate )
————————————————
版权声明：本文为CSDN博主「SleepingBug」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/H_O_W_E/article/details/77370456