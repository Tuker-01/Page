---
title: C#基础
summary: C#基础
category: OpenGL
date: 2026-12-02
tags:
---

## 复杂数据类型
1.数据集合
	一般是多个数据集合在一起构成的数据
2.自定义
	一般可以自己取名字，可以自定义的数据

### 枚举

### 基本概念
枚举是被命名的整型常量的集合，一般用来表示状态 类型等

申明枚举和申明枚举变量 是两个概念
1.申明枚举：相当于是创建一个自定义的枚举变量
2.申明枚举变量：使用申明的自定义枚举类型 创建一个枚举变量

3.申明枚举的语法
枚举名一般以E或者E_开头
```
enum E_自定义枚举名
{
	自定义枚举项名字;//枚举中包裹的整型常量 第一个默认值是0 下面会依次累加
	自定义枚举项名字1;
	...
}
```
### 何处申明枚举
1.在namespace命名空间中
2.class语句块中 /struct语句块中
但是不能在函数语句块中申明

```
enum E_PlayerType
{
	Main,
	Other，
}
```
### 枚举的使用
申明枚举变量,
自定义枚举类型 变量名 = 默认值（自定义的枚举类型.枚举项）；
以上方的玩家枚举为例
```
E_PlayerType playerType = E_PlayerType.Main//Mian或Other

if(palyerType == E_PlayerType.Main)
{
	主玩家逻辑
}
else if (palyerType == E_PlayerType.Other)
{
	其他玩家逻辑
}
```
枚举和switch比较适配

### 枚举的类型转换

1.枚举和int互转,括号强制转换
引用上方例子
```
int i = (int)playerType;
Console.WriteLine(i);
```

2.和string互转
```
string ste = playerType.ToString();//打印枚举项的名字
```
string转成枚举
parse后 第一个参数：转为哪个枚举类型。第二个参数：用于转换对应枚举项的字符串
转换完毕后是通用类型 需要使用括号强转成我们想要的目标枚举类型
```
playerType = (E_PlayerType)Enum.Parse(typeof(E_PlayerType),"Other")
```
### 枚举的作用
游戏开发中，对象很多时候会有很多的状态
玩家有一个动作状态 需要用变量或者标识 来表示当前玩家处于的是哪种状态
可能会使用int来表示他的状态
1行走 2.待机 3跑步 4跳跃
枚举帮助清晰分析状态的含义

```
using System.Diagnostics; //引用命名空间（工具包）  
namespace Learningcsharp //命名空间 （工具包） 
{  
    /// <summary>  
    /// QQ状态枚举  
    /// </summary>  
    enum E_QQType  
    {  
        Online,  
        Leave,  
        Busy,  
        Invisibel,  
    }  
  
    enum E_CoffeeType  
    {  
        medium,  
        big,  
        superbig,  
    }  
    class Program//类（工具）  
    {   
static void Main(string[] args)  //函数（工具能做的事情）  
        {  
            #region 练习题1  
            //定义qq状态的枚举,并提示用户选择一个在线状态，接受输入的数字，并将其转换成枚举类型  
            try  
            {  
                Console.WriteLine("请输入QQ的状态(0在线，1离开，2忙，3隐身)");  
                int type = int.Parse(Console.ReadLine());  
                E_QQType qqType = (E_QQType)type;  
                Console.WriteLine(qqType);  
            }           
            catch  
            {  
                Console.WriteLine("请输入数字");  
            }  
            #endregion  
  
            #region 练习题2  
            try  
            {  
                Console.WriteLine("请输入你要购买的类型，0中杯，1大杯，2.超大杯");  
                int type = int.Parse(Console.ReadLine());  
                E_CoffeeType coffeetype = (E_CoffeeType)type;  
                switch (coffeetype)  
                {                    case E_CoffeeType.medium:  
                        Console.WriteLine("你购买了中杯咖啡，花费了35元");  
                        break;  
                    case E_CoffeeType.big:  
                        Console.WriteLine("你购买了大杯咖啡，花费了40元");  
                        break;  
                    case E_CoffeeType.superbig:  
                        Console.WriteLine("你购买了大杯咖啡，花费了43元");  
                        break;  
                    default:  
                        Console.WriteLine("请输入正确的类型");  
                        break;  
                }            
            }           
            catch   
			{  
                Console.WriteLine("请输入数字");  
                throw;  
            }  
            #endregion  
        }      
}   }
```

### 数组
任意变量类型顺序存储的数据，存储一组相同类型数据的集合
一维数组，多维

1.数组申明
只申明单一数组，变量类型[]数组名 ；
int [] arr1;

变量类型[]数组名 = new 变量类型[数组长度];
int[] arr2 = new int[5]; 这样相当于开了5个int类型的房间,但是默认填充为0

变量类型[]数组名 = new 变量类型[数组长度]{内容1，内容2，内容3...}
int[]arr3 = new int[5]{1,2,3,4,5}；内容一定要填够

变量类型[]数组名 = new 变量类[]{内容1，内容2，内容3...}
int[]arr3 = new int[]{1,2,3,4,5}; 内容决定数组长度

变量类型[]数组名 = {内容1，2，3....}；
int[]arr3 = {1,2,3,4,5};

2.数组使用

int[] array ={1,2,3,4,5};

数组的长度
array.Length获取数组的长度

获取数组中的元素

遍历数组

增加数组中的元素

删除数组中的元素

查找数组中的元素

### 二维数组
 
### 交错数组

 

## 值和引用类型



## 特殊的引用类型



## 函数


## ref和out



## 变长参数和参数默认值



## 函数重载


## 递归函数


## 结构体
任意变量的数据集合，可以自定义

## 冒泡排序


## 选择排序