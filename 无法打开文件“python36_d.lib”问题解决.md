### 处理方法
通过Everything等工具找到pyconfig.h

pragma comment(lib,"python36_d.lib")语句中去掉"_d";

同时，注释语句#	define Py_DEBUG