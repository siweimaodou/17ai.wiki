# 多进程处理list

`
from multiprocessing import Pool 

def my_print(x):

    print(x)
 
if __name__ == "__main__":

    x = [1, 2, 3, 4, 5]

    pool = Pool(8)

    pool.map(my_print, x)

    pool.close()

    pool.join()

`