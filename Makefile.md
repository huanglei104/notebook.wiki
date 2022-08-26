# 通配符
'*' , '?' , '~' , '[...]' ， 含义是shell一样
在target和prerequisites中，通配符会被自动展开，在recipe中，通配符由shell展开，其他地方需要调用通配符函数才会展开。
通配符函数：$(wildchad pattern) 
如果通配符没有匹配的文件，则会保持原样 ，而通配符函数是忽略

# 模式规则
和普通规则一样，但是target中包含%，表示任何非0长度字节串，prerequisites 中也可以包含%表示与target中匹配中的相同的字符串
模式规则的扩展发生在任何变量和函数的扩展之后
prerequisites 展开之后必须是已经存在的文件名或可以生成的文件名
模式规则展开之后会是一个或多个独立的规则，而不是一个多目标规则
如果一个target符合多个模式规则，则使用第一个
模式规则会覆盖隐含规则

# 自动变量
$@ 目标名称
$< 第一个依赖条件名称
$^ 依赖条件的列表(重复的目标只显示一个)，以空格分隔
$* 如果是普通规则，则表示目标扩展名，如果是模式规则，表示%扩展开的字符串（词干    ）
$? 比目标新的所有依赖条件的名称，以空格分隔
$+ 依赖条件的列表(重复的目标全部显示)，以空格分隔

# 变量
makefile的变量引用只是一个字符串替换，类似C里面的宏
makefile里面默认可以访问环境变量，如果makefile里面或命令行定义了同名的变量，则会将环境变量覆盖掉，-e参数使环境变量不被覆盖
makefile嵌套调用时，只有命令行定义的变量会传递到下层，文件里面定义的变量不会传递，需要通过export关键字来传递

 定义变量的几种基础方式：
 A = value    递归扩展，value中可以引用在后面定义的变量，不能引用变量本身 
 A := value   简单扩展，value中不可以引用在后面定义的变量(均为空)，可以引用变量本身
 A ?= value  条件扩展，如果A没有定义，则A的值为value，否则不变 
 A += value 在A的值结尾追加value，如果A已经定义过，则在前面加空格 (行为取决于A的定义是=还是:=)
 A != <shell commmand> 将shell命令的结果赋值给变量A
以上几种方式也可以在make的命令行参数中使用
引用变量的方式：
$var、$(var)、${var}
变量替换：
$(var:str1=str2) 或${var:str1=str2} 将变量var中单词结尾的str1替换成str2，不改变原变量
$(var:%.c=%.o)  包含通配符的示例
变量覆盖：
如果make命令行定义了某个变量，在makefile里默认是不能改的  ，要修改用override 
多行变量：
name就是变量名称，operator就是定义变量几种方式中的一种(=,:=,?=等)
多行变量可以像普通变量一样使用，也可以通过call调用，如果是通过call调用的，则在define
里面可以通过$(N)访问第N个参数， $(0) 就是变量名（call name, p1,p2）
define name operator
value
endef

目标变量：
目标变量，生效范围只在该目标以及依赖该目标的目标上，可以用定义变量的几种方式
target:  var opt value (opt变量赋值的几种方式)
目标变量的target可以用模式规则

取消定义变量：
undefine var
取消命令行的变量定义 override undefine var
使用undefine和变量置为空是有不同的

# 函数
subst:  $(subst old, new, text) 将text里面的old替换成new
patsubst: $(patsubst pattern, replacement, text) 将text中匹配中pattern的单词替换成replacement,pattern和replacement中都可以包含%，类似模式规则
strip: $(string text) 移除将text中前后的空格，并将中间的连续多个空格替换成一个空格
if: $(if condition, part1, part2) 如果condition是非空字符串，则将part1的执行结果返回, 否则将part2的执行结果返回
or: $(or cond1[, cond2,[cond3...]]) 将所有的条件展开，只要有一个条件是非空字符串则返回该字符串，否则返回空字符串
and: $(and cond1[, cond2,[cond3...]]) 将所有的条件展开，只要有一个条件是空字符串则返回该字符串，否则返回最后一个
foreach: $(foreach var, list, text) list被扩展成多个单词，并将每一个赋值给var, 每次都将text的值边起来做为foreach的结果
flovor: 返回变量的类型，包括 'undefined', 'recursive', 'simple'
origin: 返回变量的来源，包括 'undefined',  'default', 'environment', 'envoronment override', 'file', 'command line', 'override', 'automatic'
shell: 执行一个shell命令，返回其结果，结果中的换行会被替换行空格
value: 取某个变量的值
打印信息: $(error ...) $(warning ...) $(info ...) 
文件目录名操作：$(dir names) $(notdir names) $(suffix names) $(basename names) 等
.
.
.

# 条件语句
条件指令
    statement
else 条件指令
    statement
else
    statement
endif
条件指令有 ifeq ifneq ifdef ifndef 
ifeq(arg1, arg2) ：arg1和arg2相等则为真， ifneq 不相等则为真
ifdef arg1：arg1 定义了则为真， ifndef 没有定义则为真