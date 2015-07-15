linux解析命令行选项getopt_long用法
在程序中难免需要使用命令行选项，可以选择自己解析命令行选项，但是有现成的，何必再造轮子。
下面介绍使用getopt_long解析命令行选项。
程序中主要使用：   
短选项 长选项 是否需要参数 备注
-v  --version 否 查询版本号
-n  --name 是（用户名） 指定使用者
-d  --debug 否 是否已测试
 1、函数出处    

复制代码
代码如下:

[cpp]
#include <getopt.h> //getopt_long()头文件位置
int getopt_long (int ___argc, char *const *___argv,
const char *__shortopts,
const struct option *__longopts, int *__longind);
int getopt_long_only (int ___argc, char *const *___argv,
const char *__shortopts,
const struct option *__longopts, int *__longind);

2、参数介绍
argc argv ：直接从main函数传递而来
shortopts：短选项字符串。如”n:v"，这里需要指出的是，短选项字符串不需要‘-’，而且但选项需要传递参数时，在短选项后面加上“：”。
longopts：struct option 数组，用于存放长选项参数。
longind：用于返回长选项在longopts结构体数组中的索引值，用于调试。一般置为NULL
下面介绍struct option

复制代码
代码如下:

[cpp]
struct option
{
const char *name;//长选项名
int has_arg;//是否需要参数
int *flag;
int val;
};

name：长选项名字
has_arg:是否需要参数。值有三种情况

复制代码
代码如下:

[cpp]
# define no_argument 0 //不需要参数
# define required_argument 1 //必须指定参数
# define optional_argument 2 //参数可选

flag 和val
flag和val相互依赖，主要分两种情况：
（1）、flag为NULL，val值用于确定该长选项，所以需要为长选项指定唯一的val值。这里也为长选项和短选项建立了桥梁。
（2）、flag不为NULL，则将val值存放到flag所指向的存储空间，用于标识该长选项出现过。
3、返回值
程序中使用短选项，则返回短选项字符（如‘n'），当需要参数是，则在返回之前将参数存入到optarg中。
程序中使用长选项，返回值根据flag和val确定。当flag为NULL，则返回val值。所以根据val值做不同的处理，这也说明了val必须唯一。当val值等于短选项值，则可以使用短选项解析函数解析长选项；当flag不为NULL，则将val值存入flag所指向的存储空间，getopt_long返回0
出现未定义的长选项或者短选项，getopt_long返回？
解析完毕，getopt_long返回-1
