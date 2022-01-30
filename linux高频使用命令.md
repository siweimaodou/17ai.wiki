# 文件大小数量
## 查看文件夹大小：du -h --max-depth=1
## 查看文件数量: ls -l|grep "^-"| wc -l
## 中文unzip: unzip -O CP936 xxx.zip

# GPU相关
## 检查进程
## ps -aux|grep python
## 杀掉一类进程
## ps -axu|grep train.py|cut -c 9-15|xargs kill -9
## 清理gpu
## rm -rf ~/.nv/

# 分卷压缩
## zip -s 100m -r file.zipf卷文件合并成一个单独的文件
## zip -s 0 split.zip --out single.zip
## 解压文件 unzip single.zip

# vim全局替换
## :%s/源字符串/目的字符串/g

# 模型转换：
## https://convertmodel.com/

# submodule:
## https://www.jianshu.com/p/9000cd49822c
