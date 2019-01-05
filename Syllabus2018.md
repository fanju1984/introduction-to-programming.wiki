## 参考书目: [C Primer Plus](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/books/C-Primer-Plus.pdf)

## 以往课程资料（用于预习）：[2016-2017秋季学期](https://github.com/fanju1984/introduction-to-programming/wiki/Syllabus2016), [2017-2018秋季学期](https://github.com/fanju1984/introduction-to-programming/wiki/Syllabus2017)

# 课程大纲（2018 - 2019秋季学期）
## 第一讲    9月17日    程序设计概述

本讲主要给出程序设计的概述，让学生了解计算机科学是怎样的学科，计算机能够帮助人们做什么事情，以及人们怎么操作计算机解决问题。本讲会以一个扑克牌排序的具体案例串联起以下四部分内容：
* 计算机如何表示信息
* 计算机硬件体系结构
* 程序设计简介
* 教学计划与考核要求

**课件下载:** [01-Introduction.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/01-Introduction.ppt)

**IDE下载:**
* [CodeBlocks](http://www.codeblocks.org/downloads/26): windows下请选择带mingw和setup的版本下载
* [Dev C++](https://sourceforge.net/projects/orwelldevcpp/?source=directory),[地址二](https://sourceforge.net/projects/orwelldevcpp/files/latest/download)
* [XCode for Mac](https://developer.apple.com/xcode/)

**工具使用:** 
* [CodeBlocks](http://jingyan.baidu.com/article/f79b7cb37cce239145023e77.html)
* [Dev C++](http://jingyan.baidu.com/article/fd8044fae80db55031137a07.html)

**每天一小时编程** [YOJ](http://202.112.113.8/problemlist.php).

## 第二讲    9月23日    认识C语言与编程准备

本讲通过简单的C语言程序实例，带领学生认识C语言，掌握C语言最基本的术语与结构，包括以下内容：
* 认识C语言
* 如何开始写C程序
* C程序的基本结构

**课件下载:** [02-Introducing-C.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/02-Introducing-C.ppt)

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

**上机作业：**
* 第一次上机作业（9月19日检查）：
  - 熟悉开发环境IDE
  - 运行本节课中的first.c、second.c和third.c
  - 完成断点设置与程序的分步执行
  - 将third.c中的float类型改成int，测试输出结果并尝试解释（可选）
  - 检查打分标准：10分制，按完成内容的比例打分（可选题不算成绩）
* 第二次上机作业（9月26日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1003 – 1011
  - 检查打分标准：10分制，按YOJ习题通过的比例打分

## 第三讲    9月25日/9月27日    数据与C语言

本讲主要给出作为C语言的程序员应该如何处理**数据**，具体细分为以下四个部分：
* C语言的数据类型：介绍C语言针对整数、实数、字符等数据的表示与存储方法，并介绍了变量与常量的概念
* C语言的格式化输入输出：介绍C的程序员如何将输入从IO设备输入以及输出
* C语言的运算符和表达式：介绍数据是如何进行操作的
* 数据表示存与类型转换：介绍C语言数据存储和表示的标准，以及不同数据类型是如何转换的

**课件下载：** 
* 9月19日课件 [03-Data-And-C-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/03-Data-And-C-1.ppt) [已更新！]
* 9月26日课件 [03-Data-And-C-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/03-Data-And-C-2.ppt)[已更新！]

**示例代码：**
[sample_code_3.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/sample_code_3.cpp)
[cast_precision.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/cast_precision.c)

## 第四讲    9月30日/10月9日/10月11日    C语言的控制语句

本讲主要介绍作为C语言的程序员应该如何针对上讲介绍的**数据**进行控制操作，具体细分为以下三个部分：
* 逻辑思维与计算机解题：侧重引导学生将真实问题转换为逻辑操作，掌握枚举法，并利用循环语句实现。
* C语言的分支控制语句：介绍分支与条件程序结构的概念、逻辑表达式、N-S图表示法，并介绍C语言实现分支的三种语句格式
* C语言的循环控制语句：介绍循环与条件程序结构的概念，并介绍C语言实现循环的语句格式


**课件下载：** 

* 10月8日课件 [04-Control-Statement-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/04-Control-Statement-1.ppt)
* 10月10日课件 [04-Control-Statement-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/04-Control-Statement-2.ppt)[**已更新！**]

**示例代码：**
* [sample_code_4.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/sample_code_4.cpp)
* 计算分段（符号）函数代码 [func.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/func.c)
* 输入数字并加总 [summing.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/summing.c)
* 最小公倍数[lcm.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/lcm.cpp)
* 数列求和 [zeno.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/zeno.c)
* 一个月的天数（Switch实现） [days_in_month.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/days_in_month.c)
* 10086客服（Switch实现） [switch10086.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/switch10086.cpp)
* 打印字母金字塔 [pyramid.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pyramid.cpp)
* 斐波那契数列 [fib.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/fib.cpp)
* 统计元音字母 [vowel.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/vowel.cpp)
* 迭代法做二进制转十进制 [num_sys.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/num_sys.cpp)
* 分配教室 [classroom.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/classroom.cpp)


* 冒泡排序代码 [bubble_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/bubble_sort.c)

**上机作业：**
* 第三次上机作业（10月17日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1012 – 1014； 1016 - 1018
  - 检查打分标准：10分制，按YOJ习题通过的比例打分

## 第五讲    C的数据组织-数组

本讲主要介绍作为C语言的重要数据组织方式**数组**，具体细分为以下几个部分：
* 数组的概念、定义和初始化
* 二维数组
* 数组的排序问题
* 筛法求素数

**课件下载：** 

* 10月17日课件 [05-Array-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/05-Array-1.ppt)
* 10月17日课件 [05-Array-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/05-Array-2.ppt)

**上机作业：**
* 第四次上机作业（10月24日检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1019 – 1025
  - 检查打分标准：10分制，按YOJ习题通过的比例打分



**源代码：** 输出字母金字塔 [loop_print.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/loop_print.c), 
教室分配代码 [classroom_assignment.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/classroom_assignment.c),
冒泡排序代码 [bubble_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/bubble_sort.c),
选择排序代码 [select_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/select_sort.c),
插入排序代码 [insert_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/insert_sort.c)，
扑克排序代码 [poker_sort.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/poker_sort.c)

## 第六讲    10月24日/10月29日    函数与模块化编程

本讲主要介绍作为C语言的重要功能**函数**，具体细分为以下几个部分：
* 函数的简单使用
* 模块化编程示例


**课件下载：** 

* 10月24日课件 [06-Function-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/06-Simple-Func.ppt)[已更新！]


**源代码：** 

* 打印井号 [pound.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pound.c), 
* 计算指数 [power.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/power.c),
* 交换函数-1 [swap1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap1.c),
* 交换函数-2 [swap2.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap2.c)
* 扑克排序代码 [poker_sort.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/poker_sort.cpp)
* 基因排序代码 [gene.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/gene.c)



**上机作业：**
* 第五次上机作业（11月2日17:00之前做完，助教会在友学检查）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1026 – 1032
  - 检查打分标准：10分制，按YOJ习题通过的比例打分

**C语言要点总结Cheat Sheet：** 
* [C Reference Card (ANSI) 2.2.pdf](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Card%20(ANSI)%202.2.pdf)
* [C Reference Cheat Sheet by Ashlyn Black - Cheatography](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/refs/C%20Reference%20Cheat%20Sheet%20by%20Ashlyn%20Black%20-%20Cheatography.pdf)

## 专题研讨    10月31日/11月5日/11月12日    期中专题研讨

**课件下载:** 
* [Dis01.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Dis01.ppt)
* [Dis02.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Dis02.ppt)[已更新！]
* [Dis03.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Dis03.ppt)[已更新！]

**往年试题：**
* [2018年度期中考试](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2018.pdf)
* [**2018年期中考试参考程序**](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2018/)
* [2017年度期中考试](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/midterm2017.pdf)
* [**2017年期中考试参考程序**](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2017/)
* [2016年度期中考试](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2016.pdf)
* [**2016年期中考试参考程序**](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2016/)
* [2015年度期中考试](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Midterm2015.pdf)
* [**2015年期中考试参考程序**](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/midterm2015/)

## 第七讲    11月7日    结构与结构数组

**课件下载:** 
* [07-Struct.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/07-Struct.ppt)

## 第八讲    11月14日/11月19日/11月26日    函数的深入理解与递归问题

本讲主要介绍作为C语言的重要功能**函数**的深入理解部分，具体细分为以下几个部分：
* 字符串与字符函数
* 递归初步
* 递归分析工具——与或图
* 递归的典型问题：查找与排序
* 递归的其它问题

**课件下载:** 
* [08-Function-Revisited.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/08-Function-Revisited-1.ppt)
* [08-Function-Recursion-1.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/08-Function-Recursion-1.ppt)
* [08-Function-Recursion-2.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/08-Function-Recursion-2.ppt)
* [08-Function-Recursion-3.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/08-Function-Recursion-3.ppt)【已更新】
* [Dis04递归专题研讨课](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Dis04.ppt)【已更新】


**友学提交作业：**
* 第六次作业（11月28日23:55之前做完，友学的“作业”板块提交）：
  - 以小组为单位完成（如小组有调整，尽快报给助教）
  - 下载答题模板：[Template20181121.doc](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Template20181121.doc)

**友学提交作业：**
* 第七次作业（12月5日21:00之前做完，友学的提交）：
  - [YOJ](http://202.112.113.8/problemlist.php)习题编号1030, 1065, 1069, 1074, 1155 （使用两种递归方法求解）
  - 检查打分标准：10分制，按YOJ习题通过的比例打分


**源代码：** 
  * 汉诺塔 [hanoi.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/hanoi.cpp) 
  * [1069全排列问题](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro69.c)
  * [1074排列序号](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro74.c)
  * [1092二十四点](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro92.c)
  * [1086滑雪](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro86.c)
  * [1098摘桃子](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/pro98.c)

## 第九讲    指针

本讲主要介绍C语言中的一项重要概念——指针，具体细分为以下几个部分：

* 指针的基本使用
* 指针与数组
* 指针与字符串
* 指针与函数
* 指针与结构体

**课件下载：** 
  * 12月5日课件 [指针基本操作](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/09-Pointer-1.ppt)
  * 12月10日课件 [指针的深入理解](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/09-Pointer-2.ppt)
  * 12月10日课件 [文件处理](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/10-File.ppt)
   * 12月12日课件 [指针与字符串](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/09-Pointer-3.ppt)【已更新！】
   * 12月19日课件 [指针数组、指针与动态数组](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/09-Pointer-4.ppt)
   * 12月24日课件 [指针习题课、指针与函数](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/09-Pointer-5.ppt)

**pointer_string工程代码：** [pointer_string](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2017/project/pointer_string.zip)

**源代码：** 
 * [dynamic_malloc.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/dynamic_malloc.cpp)【动态内存分配】
 * [ptr_simple_str.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/ptr_simple_str.cpp)【字符串函数：strstr, strtok等】
 * [basic_ptr.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/basic_ptr.c)
 * [str_ptr.cpp](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/str_ptr.cpp)
 * [simple.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/simple.c), 
 * [swap.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/swap.c),
 * [sorted_create.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/sorted_create.c)

## 第十讲    12月29日    期末复习课件

 * [Dis05.ppt](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/slides/2018/Dis05.ppt)【更新日期：2019年1月5日】


# 课程大作业
* [大作业Kick-Off课件](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/CourseProject-Intro.ppt)
* [大作业详细需求文档](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/CourseProject2018-20181227.pdf)【2018-12-27已更新】
* [大作业工程文件夹](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/stock2018/)【[压缩包整体下载](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/stock2018_for_Dev.zip)】
* [大作业数据](https://pan.baidu.com/s/1W4ixG-lfaRn7MQ3ildVPRg)  提取码：c2yf 
* [大作业测试用例地址以及说明文档](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/test_case.md)
* [大作业测试题：试题及参考代码](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/course-project/2018/problem/readme.md)
* 分组情况：第一人为组长
```
group1 
韩子砚 唐英涵 潘宣蓉 徐澜玲 方安
group2 
郁文静 李世超  张宝月  陈沁薇  廖楠燕
group3
华思远 孙浩铭 范瑞雪 张晓玲 李欣晔 高晨瀚 
group4 
锁兴体 邓浩 林润 张瑞斌 张畅
group5 
徐张 陈炜圣 郑义凡 王子源 李昊翔
group6 
李欣泽 余梓楠 张育铭 章平阔 胡靖
group7 
石晗潞 武婧颖 李逸博 胡馨仪 王娟
group8 
韦权峰 李泽轩 邓琛龙 周禄玖 吴晓楠
group9
李天行 李婧玚 张明怡 郭小艺 辜子惠
```
## 期末复习
* 往届期末试题下载：
  * [Finalterm2017](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2017.pdf)
  * [Finalterm2016](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2016.pdf)
  * [Finalterm2015](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2015.pdf)
  * [Finalterm2014](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/exam/Finalterm2014.pdf)
* 2017年期末考试示例程序
  * [分类统计](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/statistics.cpp)
  * [循环链表](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/linked.cpp)
  * [日期识别](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/date.cpp)
  * [空间位置搜索](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/space_loc.cpp)
  * [括号匹配检查](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/bracket.cpp)
  * [排列问题](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2017/pro06.cpp)
  * [【测试数据】](https://github.com/fanju1984/introduction-to-programming/tree/master/introduction-to-programming/exam/2017Final.zip)

* 2016年期末考试示例程序
    * [进制转换](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro01.c)
    * [字符串移位包含](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro02.c)
    * [平均成绩排序](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro03.c)
    * [整数乘法](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro04.c)
    * [黄页建立](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/pro05.c)
    * [DNA模糊匹配](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/finalterm2016/fuzzy_match.c)

* 2015年期末考试示例程序

    * [pro01.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro01.c)
    * [pro02_1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro02_1.c)
    * [pro03.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro03.c)
    * [pro04_1.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro04_1.c)
    * [pro05.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro05.c)
    * [pro06.c](https://github.com/fanju1984/introduction-to-programming/blob/master/introduction-to-programming/code/final2015/pro06.c)