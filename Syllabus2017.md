## 参考书目: [C Primer Plus](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/books/C-Primer-Plus.pdf)

## 以往课程资料（用于预习）：[2016-2017秋季学期](https://github.com/fanju1984/introduction-to-programming/wiki/Syllabus2016)

# 课程大纲（2017 - 2018秋季学期）
## 第一讲    9月18日    程序设计概述

本讲主要给出程序设计的概述，让学生了解计算机科学是怎样的学科，计算机能够帮助人们做什么事情，以及人们怎么操作计算机解决问题。本讲会以一个扑克牌排序的具体案例串联起以下四部分内容：
* 计算机如何表示信息
* 计算机硬件体系结构
* 程序设计简介
* 教学计划与考核要求

**课件下载:** [01-Introduction.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/01-Introduction.ppt)

**工具使用:** 
* [CodeBlocks](http://jingyan.baidu.com/article/f79b7cb37cce239145023e77.html)
* [Dev C++](http://jingyan.baidu.com/article/fd8044fae80db55031137a07.html)

**每天一小时编程** [YOJ](http://202.112.113.8/problemlist.php).

## 第二讲    9月23日    认识C语言与编程准备

本讲通过简单的C语言程序实例，带领学生认识C语言，掌握C语言最基本的术语与结构，包括以下内容：
* 认识C语言
* 如何开始写C程序
* C程序的基本结构
* 认识C语言的基本数据类型


**课件下载:** [02-Introducing-C.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/02-Introducing-C.ppt)

**C语言要点总结Cheat Sheet：** [C Reference Card (ANSI) 2.2.pdf](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Card%20(ANSI)%202.2.pdf),
 [C Reference Cheat Sheet by Ashlyn Black - Cheatography](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Cheat%20Sheet%20by%20Ashlyn%20Black%20-%20Cheatography.pdf)

**源代码：** [first.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/first.c), [second.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/second.c), [third.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/third.c)

**遇到的问题：**
* 建立项目时候的语言问题：
  - 项目工程路径一定英文，不要出现中文（`有个别找不到路径在哪里`）
  - 主体以C语言为主，最后写代码的文件应该是`main.c`；个别同学用的C++，那么应该是`main.cpp`（千万不要弄混淆）
  - 不同语言的代码在开头引入的文件库不一样，
  ```
    C 
  #include <stdio.h>
  #include <stdlib.h>
  int main()
  {
    printf("Hello world!\n");
    return 0;
  }

    C++
  #include <iostream>
  using namespace std;
  int main() {
    cout << "hello world!" << endl;
    return 0;
  } 
  ```
* 编程时候的问题：
  - 语法需要正确，一切都是英文（`千万不要引入中文符号`）
  - 语句需要正确：（1）有个别地方多加了;（`return 0`后面忘记加;） （2）大小写不要写错（`if`写成了`If`）
* 运行程序时候的问题：
  - 一般软件（`CB` `Dev`）都有三个命令： Compile、Run、Compile & Run，执行的时候可以直接点击`Compile & Run`
  - 报错时候，点击报错语句，在代码程序上会显示问题在哪一行，甚至error语句有时候还会告诉是什么错误
* 其他问题：
  - 软件不会用、下载不了（有同学成功的可以询问一下）
  - 书上内容看不懂（多看看）
  - ...

**分组情况：**
* 第一人为组长，请小组内成员多多讨论问题，组长汇总好问题给我：
```
陶俊屹，黄伟杰、陈明骏、史梦婕、王菲荣
王子恺，陈雪昂、顾珺涵、崔忆凡、唐明明、黄觉、黄靖云
周念欣，刘雅妮、夏静睿、贾轶涵、俞可盈
张大方，胡榕珊、杜雪婷、陈杨欢、何文宇
刘怡灿，潘淑君、阚慧瑜、李韦祎
张腾甘，王智琛、王芃、陈玮婧、李小可、陆绿、李逸文
卢浩宇、窦雨杉、刘洋凡、李昕旸
王博文、薛钦亮、陕杰才
```

**上机作业：**
* 第一次上机作业（9月21日检查）：
  - 熟悉开发环境IDE
  - 运行本节课中的first.c、second.c和third.c
  - 完成断点设置与程序的分步执行
  - 将third.c中的float类型改成int，测试输出结果并尝试解释（可选）
  - 检查打分标准：10分制，按完成内容的比例打分（可选题不算成绩）
* 第二次上机作业（9月28日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1003 – 1011
  - 检查打分标准：10分制，按YOJ习题通过的比例打分

## 第三讲    9月25日/9月27日    数据与C语言

本讲主要给出作为C语言的程序员应该如何处理**数据**，具体细分为以下四个部分：
* C语言的数据类型：介绍C语言针对整数、实数、字符等数据的表示与存储方法，并介绍了变量与常量的概念
* C语言的格式化输入输出：介绍C的程序员如何将输入从IO设备输入以及输出
* C语言的运算符和表达式：介绍数据是如何进行操作的
* 数据表示存与类型转换：介绍C语言数据存储和表示的标准，以及不同数据类型是如何转换的

**课件下载：** 9月25日课件 [03-Data-And-C-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/03-Data-And-C-1.ppt)
9月27日课件 [03-Data-And-C-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/03-Data-And-C-2.ppt)

## 习题课    9月30日    编码规范与上机问题分析

**课件下载:** [Dis01.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/Dis01.ppt)

## 第四讲    9月30日/10月9日/10月11日    C语言的控制语句

本讲主要介绍作为C语言的程序员应该如何针对上讲介绍的**数据**进行控制操作，具体细分为以下三个部分：
* 逻辑思维与计算机解题：侧重引导学生将真实问题转换为逻辑操作，掌握枚举法，并利用循环语句实现。
* C语言的分支控制语句：介绍分支与条件程序结构的概念、逻辑表达式、N-S图表示法，并介绍C语言实现分支的三种语句格式
* C语言的循环控制语句：介绍循环与条件程序结构的概念，并介绍C语言实现循环的语句格式


**课件下载：** 10月9日课件 [04-Control-Statement-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/04-Control-Statement-1.ppt), 10月11日课件 [04-Control-Statement-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/04-Control-Statement-2.ppt)

**上机作业：**
* 第三次上机作业（10月12日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1012 – 1014； 1016 - 1018
  - 检查打分标准：10分制，按YOJ习题通过的比例打分
  - 其他安排：助教继续说一下调试方法，顺便说一下递归算法


**源代码：** 计算分段（符号）函数代码 [piecewise_func.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/piecewise_func.c), 输入数字并加总 [summing.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/summing.c), 数列求和 [zeno.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/zeno.c), 一个月的天数（Switch实现） [days_in_month.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/days_in_month.c), 冒泡排序代码 [bubble_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/bubble_sort.c)

**友学代码示例：** [1014](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro14.c), [1016](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro16.c), [1017](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro17.c), [1018](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro18.c)

## 第五讲    10月16日/10月18日    C的数据组织-数组

本讲主要介绍作为C语言的重要数据组织方式**数组**，具体细分为以下几个部分：
* 数组的概念、定义和初始化
* 二维数组
* 数组的排序问题
* 筛法求素数
* 结构与结构数组

**课件下载：** 10月16日课件 [05-Array-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/05-Array-1.ppt), 10月18日课件 [05-Array-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/05-Array-2.ppt), 10月25日课件 [05-Array-3.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/05-Array-3.ppt)

**上机作业：**
* 第四次上机作业（10月19日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1019 – 1025
  - 检查打分标准：10分制，按YOJ习题通过的比例打分



**源代码：** 输出字母金字塔 [loop_print.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/loop_print.c), 
教室分配代码 [classroom_assignment.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/classroom_assignment.c),
冒泡排序代码 [bubble_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/bubble_sort.c),
选择排序代码 [select_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/select_sort.c),
插入排序代码 [insert_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/insert_sort.c)，
扑克排序代码 [poker_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/poker_sort.c)


**友学代码示例：** [1019](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro19.c), [1020](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro20.c), [1021](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro21.c), [1022](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro22.c), [1023](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro23.c), [1024](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro24.c), [1025](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro25.c)

**友学编程常见问题汇总：**[10.19](https://github.com/fanju1984/introduction-to-programming/tree/master/introduction-to-programming/yoj/10月19日上机问题总结.docx)

## 第六讲    10月30日/11月1日    C语言的函数

本讲主要介绍作为C语言的重要功能**函数**，具体细分为以下几个部分：
* 函数的简单使用
* 枚举、递推和递归
* 函数的深入分析

**课件下载：** 10月30日课件 [06-Function-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/06-Function-1.ppt),
11月1日课件 [06-Function-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/06-Function-2.ppt),
11月8日课件 [06-Function-3.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/06-Function-3.ppt)




**源代码：** 打印井号 [pound.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pound.c), 
计算指数 [power.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/power.c),
交换函数-1 [swap1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap1.c),
交换函数-2 [swap2.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap2.c)

**查询日志分析源代码：**
统计flu总频次[flu_trends.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/flu_trends.cpp), 
按序输出月份[month_flu.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/month_flu.cpp),
分词[tokenize.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/tokenize.cpp),

* 第五次上机作业（11月2日检查）：[YOJ](http://202.112.113.8/problemlist.php)习题编号
  - 1026：迭代法、数据类型、计算精度
  - 1028：一维数组访问操作
  - 1030：一维数组访问操作
  - 1048：一维数组访问操作
  - 1031：枚举法、逻辑表达式
  - 1032：数组排序、二分查找
  - 1045：二维数组计算操作
  - 1047：结构数组、排序、次序统计
  - 1049：统计、数组排序
  - 1050：统计、数组排序

**友学代码示例：** [1028](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1028.cpp), [1030](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1030.cpp), [1045](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1045.cpp), [1048](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1048.cpp), [1049](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1049.cpp), [1050](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/yoj1050.cpp)

**友学编程常见问题汇总：**[11.2](https://github.com/fanju1984/introduction-to-programming/tree/master/introduction-to-programming/yoj/11月2日上机问题总结.docx)
## 习题课    10月30日    输入与输出专题

**课件下载:** [Dis02.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/Dis02.ppt)

**往届期中试题下载：**

  * [Midterm2016](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2016.pdf)
  * [Midterm2013](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2013.pdf)
  * [Midterm2015](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2015.pdf)
  * [Midterm2014](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2014.pdf)

**C语言要点总结Cheat Sheet：** [C Reference Card (ANSI) 2.2.pdf](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Card%20(ANSI)%202.2.pdf),
 [C Reference Cheat Sheet by Ashlyn Black - Cheatography](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Cheat%20Sheet%20by%20Ashlyn%20Black%20-%20Cheatography.pdf)

## 习题课    11月13日    专题分析

**课件下载:** [Dis03.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/Dis03.ppt)


**友学编程常见问题汇总：**[11.9](https://github.com/fanju1984/introduction-to-programming/tree/master/introduction-to-programming/yoj/11月9日上机问题总结.docx)

**期中试题（11月16日）下载：**

  * [Midterm2017](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/midterm2017.pdf)
  * 期中试题示例程序：
    * [分段函数](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/piecewise.cpp)
    * [矩阵边界元素](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/edge.cpp)
    * [共享单车停放](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/bicycle_parking.cpp)
    * [深度神经网络](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/mlp.cpp)
    * [班会时间](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/classmeeting.cpp)

  * 友学示例程序：
    * [谍中谍4](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro64.c)

## 第七讲    11月20日/11月22日/11月27日/12月6日    递归

本讲主要介绍一种重要的编程方法——递归，具体细分为以下几个部分：
* 递归初步
* 递归分析工具——与或图
* 递归的典型问题：查找与排序
* 递归的其它问题

**课件下载：** 
  * 11月20日课件（递归初步） [07-Recursion-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/07-Recursion-1.ppt)
  * 11月22日课件（递归分析工具——与或图） [07-Recursion-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/07-Recursion-2.ppt)
  * 11月27日课件（递归程序编写与执行）[07-Recursion-3.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/07-Recursion-3.ppt)
  * 11月29日课件（递归典型问题——查找与排序）[07-Recursion-4.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/07-Recursion-4.ppt)
  * 12月4日课件（递归典型问题——全排列、分数、八皇后）[07-Recursion-5.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/07-Recursion-5.ppt)

**递归程序调试介绍：**
  * [汉诺塔程序调试](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/Hanoi_Debug.doc)

**示例代码：**

  * [汉诺塔](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/hanoi.cpp)
  * [阶乘](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/fact.cpp)
  * [斐波那契数列](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/fib.cpp)
  * [斐波那契数列_带memo](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/fib_memo.cpp)
  * [全排列](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/perm.cpp)
  * [分书问题](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/recursion/book_assign.cpp)

**递归第二次作业示例代码**：

  * [1069全排列问题](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro69.c)
  * [1074排列序号](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro74.c)
  * [1092二十四点](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro92.c)
  * [1086滑雪](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro86.c)
  * [1098摘桃子](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro98.c)

## 第八讲    12月6日    文件
**课件下载：** 
* 12月4日课件（文件操作函数）[08-File.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/08-File.ppt)
* 12月11日课件（文件操作函数）[08-File-new.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/08-File-new.ppt)



## 第九讲    12月11日/12月13日/12月18日    指针

本讲主要介绍C语言中的一项重要概念——指针，具体细分为以下几个部分：

* 指针的基本使用
* 指针与数组
* 指针与字符串
* 指针与函数
* 指针与结构体

**课件下载：** 
  * 12月11日课件 [指针基本操作](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/09-Pointer-1.ppt),
  * 12月13日课件 [指针与数组](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/09-Pointer-2.ppt),
  * 12月18日课件 [指针与字符串](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/09-Pointer-3.ppt),
  * 12月20日课件 [动态数组、指针与结构](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/09-Pointer-4.ppt),
  * 自学课件 [指针与函数](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/09-Pointer-5.ppt)

**pointer_string工程代码：** [pointer_string](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/pointer_string.zip)

**源代码：** [simple.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/simple.c), [swap.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap.c),
[sorted_create.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/sorted_create.c)

## 期末复习
* 往届期末试题下载：
  * [Finalterm2016](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2016.pdf)
    * [进制转换](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro01.c)
    * [字符串移位包含](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro02.c)
    * [平均成绩排序](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro03.c)
    * [整数乘法](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro04.c)
    * [黄页建立](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro05.c)
    * [DNA模糊匹配](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/fuzzy_match.c)

* [Finalterm2015](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2015.pdf)
    * [pro01.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro01.c)
    * [pro02_1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro02_1.c)
    * [pro03.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro03.c)
    * [pro04_1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro04_1.c)
    * [pro05.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro05.c)
    * [pro06.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro06.c)

* [Finalterm2014](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2014.pdf)

* 期末复习：
  * [Dis04.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/Dis04.ppt)
* 2017年期末考试示例程序
  * [分类统计](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/statistics.cpp)
  * [循环链表](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/linked.cpp)
  * [日期识别](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/date.cpp)
  * [空间位置搜索](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/space_loc.cpp)
  * [括号匹配检查](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/bracket.cpp)
  * [排列问题](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/pro06.cpp)

# 课程大作业
* [大作业说明文档](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/CouseProjectV2.0.docx)
* [样例数据](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/sample_sh_sz_A.csv.zip)
* [大作业日程安排](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/CourseProject-Intro.pptx)
* 分组情况：第一人为组长
```
group1 陶俊屹 黄伟杰 陈明骏 史梦婕 王菲荣
group2 王博文，薛钦亮，陕杰才，王芃，陈玮婧
group3 王子恺  黄靖云  陈雪昂   崔忆凡  顾珺涵
group4 张腾甘，王智琛、陆绿、李小可、李逸文
group5 卢浩宇，刘洋凡，李昕旸，窦雨杉，潘淑君。
group6 俞可盈 周念欣 刘雅妮 贾轶涵 夏婧睿
group7 张大方 何文宇 陈杨欢 胡榕珊 杜雪婷
group8 刘怡灿 李韦祎 黄觉 阙惠瑜 唐明明
```

# 评测流程参考
* [主文件eval.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/eval.cpp)
* [函数头文件stock_analy.h](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/stock_analy.h)
* 助教评测`stock_analy.h`的函数，老师验收系统展示，有亮点的地方请展示出来，可以作为附加分
* 期末上机注意参考2014-2016期末习题、最后的PPT练习、老师最后的上课内容

    通过`eval.cpp`中main函数的方法直接调用各小组提交的`stock_analy_group[第几组].cpp`等其他文件，
按要求实现大作业要求的函数，同时可以在提交的文件中自定义方法和其他变量等，有问题及时沟通。

# 评测所用文件
  * [评测数据](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/data2016.zip)
  * 答辩次序：王子恺组、卢浩宇组、王博文组、俞可盈组、刘怡灿组、陶俊屹组、张腾甘组、张大方组。每组15+5分钟。
  * 大作业报告（1月10日晚上23:55在[Unicourse+](http://obe.ruc.edu.cn/index/index/index.html)提交）：文档+代码压缩包
    * [示例文档1](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/SampleDoc1.pdf)
    * [示例文档2](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/SampleDoc2.pdf)
  * [评测检查单](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/EvalForm.doc)
  * [评测点](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/eval_student.cpp)
# 大作业文档
  按照文档要求在验收大作业之后提交报告