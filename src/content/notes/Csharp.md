---
title: C#入门1
summary: 第一篇C#文章
category: C#
date: 2026-11-27
tags:
---

## 程序文件的基础结构
```
using System;  //引用命名空间（工具包）
namespace Learningcsharp //命名空间 （工具包） 
{  
    class Program//类（工具）
    {  
        static void Main(string[] args)  //函数（工具能做的事情）
        {            
	        Console.WriteLine("Hello World!");  
        }    
    }   
}
```
这是我的第一个入门代码，从结构上理解。
	1.首先引用命名空间using System，这样就可以使用这个命名空间下的类与函数
	2.我自己的命名空间 Learningcsharp
	3.命名空间下包含类
	4.类下包含函数

## 控制台输入输出语句

Console.WriteLine() 单独打印一行内容

Console.Write() 直接接着打印内容，不会单独一行

Console.ReadLine() 检查用户输入的代码，回车键输入才算完毕继续后面的代码，但是不接受输入

Console.ReadKey()检测用户是否按下任意键，按下就结束

## 变量

### 1.折叠代码，让逻辑更清晰，更整洁
```
#region 如何申明内容

#endregion
```

### 2.声明变量，用来存储不同类型的容器

声明变量写法：变量类型 变量名 = 初始值；
```
int i = 1;
```
### 3.变量类型

1.有符号的整形变量，能存储正负数包括0的变量类型

	1.sbyte -128~127    占1个字节
	2.int   -21亿~21亿多   占4个字节
	3.short -32768~32767之间的数，-3万多到3万多   占2个字节
	4.long  -900万兆~900万兆  占8个字节
```
sbyte sb = 1;  
Console.WriteLine("sbyte变量sb中存储的值是:" + sb);//可以进行拼接打印  
int i = 2;  
Console.WriteLine("int变量i中存储的值是:" + i);  
short s = 3;  
Console.WriteLine("short变量s中存储的值是:" + s);  
long l = 4;  
Console.WriteLine("long变量l中存储的值是:" + l);
```
2.无符号的整形变量，存储一定范围 0和正数的变量类型

	1.byte 0~255   占1个字节
	2.uint 0~42亿多  占4个字节
	3.ushort 0~65535  占2个字节
	4.ulong 0~18百万兆  占8个字节


3.浮点数，

	1.float 占4个字节
	存储7/8位有效数字，编译器不同有效数字也可能不一样，从左到右从非0数开始算有效数字
	
	2.double 占8个字节
	存储15~17位有效数字，抛弃的数字会四舍五入
	
	3.decimal 占16个字节
	存储27~28位的有效数字，不建议使用 decimal de = 0.1234345445m;
	
	
	
float之所以要加double是因为c#中，申明的小数默认是double类型，要加上f告诉系统它是float


4.特殊类型

	1.bool,  占1个字节               true/false布尔类型
	2.char， 占2个字节               存储单个字符的变量类型，字符类型
	3.string，字符串类型，用来存储多个字符没有上限，因此无法使用sizeof来得到内存大小

### 4.变量的本质

1.变量的存储空间

	1.   1byte = 8bit //一字节为8位
	2.   1KB = 1024byte
	3.   1MB = 1024KB
	4.   1GB = 1024MB
	5.   1TB = 1024GB
	6.   使用sizeof方法 可以获取变量类型所占的内存空间

数据本质都是二进制，1bit就是一个数，要不就是0要不就是1
因此1byte 可以是 0000 0000 反正就是8位0和1的排列组合

### 5.变量命名规范

1.命名规则

	1.不能重名
	2.不能以数字开头
	3.不能使用程序关键字命名
	4.不能有特殊符号
	5.变量名最好有含义表示变量的作用

2.常用的命名规则

	1.驼峰命名法：首字母小写，之后单词首字母大写（变量）
	2.帕斯卡命名法：所有单词首字母都大写（函数、类）

## 常量

### 1.常量的申明

关键字const
固定写法：const 变量类型 变量名 = 初始值

例如：
```
int i = 10;
const int i2 = 20;
```

### 2.常量的特点

	1.必须初始化
	2.不能被修改
	3.一般用来申明一些常用不变的量

与变量的区别，变量申明可以不初始化，之后可以来修改

### 转义字符

### 1.转义字符的使用

	1.转义字符是字符串的一部分，用来表示一些特殊含义的字符
	2.在字符串中表现 单引号 引号 空行等等

固定写法

	1.单引号,  \'
	2.双引号,  \"
	3.换行,  \n
	4.斜杠,  \\ , 计算机文件的路径是用到\符号的
	
不常用转义字符

	1.制表符（空一个tab键） \t
	2.光标退格 \b
	3.空字符  \0
	4.警报音  \a
	
### 2.取消转移字符

	string str2 = @"22\22";
声明的时候在内容前添加一个@就行了

## 类型转换

### 隐式转换

1.相同大类之间的转换，有符号 long int short sbyte 无符号
有下面一组代码
```//隐式转换 int隐式转换成了long
long l = 1;
int i = 1;
short s = 1;
sbyte sb = 1;

l = i;
i = l;
```
但是不能用小范围的类型去装载大范围的类型，可以用大范围去装小范围类型

对于浮点数类型，
decimal没有办法用隐式转换的形式去存储double和float
float 是可以隐式转换成double

对于特殊类型 bool char string
不存在隐式转换

2.不同大类之间的隐式转换

无符号整型和有符号整形之间的转换
无符号整形不能装载负数，有符号可以装载负数，因此无符号整型不能转换成有符号整型,整型也不能隐式转换成浮点数


浮点数装整数
浮点数float是可以装载任何类型的整型，decimal可以隐式存储整型
double——>float——>所有整型（无符号、有符号）
decimal ——>所有整形（无符号、有符号）

其他类型
bool类型不能和其他类型相互隐式转换
char类型不能隐式存储其他类型的变量，可以转换成整型和浮点型

高精度（大范围）装低精度（小范围）
double ——> float ——>整数（无符号、有符号）——>char
decimal ——>整数（无符号、有符号）——>char
string和bool不参与隐式转换规则


### 显示转换

显示转换是手动处理进行强制转换

1.括号强转
一般情况下 将高精度的类型强制转换位低精度，否则会出现异常
语法： 变量类型  变量名 = （变量类型）变量；
注意：精度问题与范围问题

	1.有符号整型,可能会出现范围问题 造成的异常
```
	sbyte sb = 1;
	short s = 1;
	int i = 1;
	long l = 1;
	
	s = (short)i;
	
```

	2.无符号整型,可能会出现范围问题 造成的异常
```
	byte b = 1;
	uint ui = 1;
	b = (byte)ui;
```

	3.浮点之间,double的精度大于float,强制转换导致保留这个float的有效精度范围
```
	float f = 1.1f;
	double d = 1.11f;
	
	f =(float)d;
```

	4.无符号整型和有符号整型之间,如果i2是负数转成无符号的整型会导致异常
```
	uint ui2 = 1;
	int i2 = 1;
	
	ui2 =(uint)i2;
```

	5.浮点和整型，浮点强制转换成整型时会直接抛弃掉小数点后面的小数
```
	i2 = (int)1.24f;
```

	6.char和数值类型，
```
	int i2 = -1;
	i2 ='A';
	char c = (char)i2;
```

	7.bool和string不能通过括号进行形式强转
	
2.Parse法
把字符串类型转换位对应的类型
语法：变量类型Parse("字符串")
注意：字符串必须能够转换成对应类型 否则报错

	1.有符号整型
```
	int i4 = int.Parse("123");//必须是对应的类型字符，这里不能是123.23
	
	short s3 = short.Parse("4");//必须是能够被变量存储的值 否则报错，这里不能是4万
	
```

3.Convert法
更准确地将各个类型之间进行互相转换
语法：Convert.To目标类型（变量或常量）
注意：填写的变量或常量必须正确 否则出错

```
//字符串转 如果是把字符串转成对应类型 那字符串一定要合法合规
int a = Convert.ToInt32("12.2");
//精度比括号强转好一些，会四舍五入
a = Convert.ToInt32(2.65845f);

//bool类型转int
a = Convert.ToInt32(true); //打印结果为1
a = Convert.ToInt32(false); //打印结果为0

//char类型转int
a = Convert.ToInt32("A"); //打印结果为A的ASCII码 

//每个类型都存在对应的 Convert中的方法
sbyte sb5 = Convert.ToSByte("1");
short s5 = Convert.ToInt16("1");
int i5 = Convert.ToInt32("1");
long l5 = Convert.ToInt64("1");

byte b5 = Convert.ToByte("1");
ushort us5 = Convert.ToUInt16("1");
uint i5 = Convert.ToUInt32("1");
ulong l5 = Convert.ToUInt64("1");

float f5 = Convert.ToSingle("13.2");
double d5 = Convert.ToDouble("13.2");
decimal de5 = Convert.ToDecimal("13.2");

bool bo5 = Convert.ToBoolean("true");//打印结果是1


```

4.其他类型转string
拼接打印
语法：变量.toString();

```
string str6 = 1.Tostring;
str6 = true.ToString;
str6 = 'A'.ToString;

//进行字符串拼接时 就自动会调用toString 转成string
Console.WritrLine("123123" + 1 +ture);
```


## 异常捕获
异常捕获可以避免当代码报错时，造成的程序卡死的情况。
### 1.作用

下面是一段有误的代码
```
string str = Console.ReadLine();//获取玩家输入存入str中
int i = int.Parse(str);//字符串转int
```


### 2.基本语法
```
//必备部分
try
{
	//希望进行异常捕获的代码放到try中
}
catch
{
	//如果出错了 会执行 catch中的代码来捕获异常
	//也可以写成catch(Exception e)具体报错信息
}
//可选部分
finally
{
	//不管有没有出错都会执行其中的代码
	
}

```


## 算术运算符

### 1.赋值符号

直接在指定类型的变量下直接用等号连接,从右往左赋值
```
string myName = "字符串";
int age = 18;
``` 

### 2.算数运算符

1.加
```
int i = 1;
i = i + 2;
i + = 2;
```

2.减
```
int j = 1;  
j = j - 1;
```
3.乘除同理

4.取余%

### 3.算数运算符的优先级

1.乘除取余优先级高于加减 先算乘除后取余后算加减
2.括号可以改变优先级 优先计算括号内的内容
3.多组括号先算最里层括号 依次往外算

### 4.算术运算符的自增减
```
int i = 1;
i++;//先用再加
++i;//先加再用
```

## 字符串拼接

1.字符串拼接方式

加号拼接
```
string str ='123';
str = str + "456";//使用加号进行拼接

//复合运算符
str = '123';
str += "1" + 4 + true;//隐式转换成字符串，打印结果为12314true

str ="";
str += 1+2+""+(3+4)//打印结果为37
str += 1 + 2 +(3+4);//打印结果为10
```

Format拼接
固定语法：string.Format("待拼接的内容"，内容1，内容2)；
想要被拼接的内容用占位符替代{数字} 数字：0~n 依次往后
下方就是对应的示例代码。
```
string str2 = string.Format("我是{0}，今年{1}岁，我想要{2}"，"吴"，22，"找一份对口实习")
```

2.控制台打印拼接与format拼接类似
```
Console.WriteLine("asdf{0},{1},{2}",1,2,3);
```
## 条件运算符

### 1.基本应用

用于比较两个变量或常量
是否大于 >
是否小于 <
是否等于 ==
是否不等于 !=
是否大于等于 >=
是否小于等于 <=
```
bool result = a > b;
```

### 2.各种应用的写法

1.变量与变量比较,数值与数值比较
```
int a = 5;
int b = 10;
result = a < b;

result2 = 1 < 5;
```

2.变量和数值比较
```
result = a < 10;
```


### 3.不能进行范围比较
条件运算符不能进行范围比较，要使用逻辑运算符进行比较

### 4.不同类型之间的比较

1.不同数值类型之间可以随意进行条件运算符比较

2.特殊类型 char string bool 只能同类型进行 == 和 != 比较




## 逻辑运算符

### 1.逻辑与

符号：&&
对两个布尔值进行逻辑运算，同真为真，有假则假
### 2.逻辑或

符号：|| 
对两个布尔值进行逻辑运算，有真则真，同假则假
### 3.逻辑非
符号：！
对一个布尔值进行取反，真变假 ，假变真。

### 4.混合使用优先级问题

逻辑非优先级最高，逻辑与优先级高于逻辑或
但是逻辑运算符优先级低于算数运算符 条件运算符

先运算后条件最后逻辑

### 5.逻辑运算符的短路规则

逻辑或有真为真，左边只要真了，右侧就不重要
逻辑与同理，左边只要假了，右侧就不重要
```
bool result;  
int i = 1;  
result = i > 0 || ++i >= 1;//因为i在逻辑或中有真为真，因此后面的运算会省略
Console.WriteLine(i);//打印结果为1
```

## 位运算符

### 1.位与&
用于数值类型进行计算，将数值转换位2进制 再进行位运算
规则:连接两个数值进行位计算 将数值转换成2进制
有0则0

示例 a 的二进制是001 b的二进制是101
001
101
对位计算之后得到001也就是1
```
int a = 1;  
int b = 5;  
int c = a & b;  
Console.WriteLine(c);
```
多个数值进行位运算时 没有括 从左到右依次计算
### 2.位或|
对位运算 有1则1
```
int a = 1;  //001
int b = 5;  //101
int c = a | b;  
Console.WriteLine(c);//打印值为5
```

### 3.异或^
对位运算，相同为0 ，不同为1.
```
int a = 5; // 00000101
int b = 3; // 00000011
int c = a ^ b; // 00000110 = 6
```
### 4.位取反~
对位运算 每一位 0 变 1，1 变 0。
```
int x = 5;  // 00000000 00000000 00000000 00000101
int y = ~x; // 11111111 11111111 11111111 11111010
```

### 5.左移和右移<<  >>

1.左移
规则：二进制整体向左移动，低位补 0，高位丢弃。
```
int x = 5;      // 00000101
int y = x << 1; // 00001010 = 10
int z = x << 2; // 00010100 = 20
```

2.右移
“算术右移”：整体右移，高位补符号位。
```
int x = 5;      // ...00000101
int y = x >> 1; // ...00000010 = 2
```

## 三目运算符

### 1.基本语法
条件 ? 条件为 true 时的值 : 条件为 false 时的值
其中条件必须为布尔值
```
int age = 20;
string result = age >= 18 ? "成年" : "未成年";//如果年龄大于18则成年否则未成年
Console.WriteLine(result); // 成年
```
## 条件语句


### if
### 基本语法
```
if (条件)
{
    // 条件为 true 时执行
}
```
### if/else
```
if (条件)
{
    // true
}
else
{
    // false
}
```
例如
```
int age = 16;

if (age >= 18)
{
    Console.WriteLine("成年");
}
else
{
    Console.WriteLine("未成年");
}
```
### if / else if / else
```
int score = 75;

if (score >= 90)
{
    Console.WriteLine("A");
}
else if (score >= 60)
{
    Console.WriteLine("B");
}
else
{
    Console.WriteLine("C");
}
```

### switch

### 基本语法
```
switch (表达式)
{
    case 常量1:
        // 代码
        break;
    case 常量2:
        // 代码
        break;
    default:
        // 都不匹配时执行
        break;
}
```
case后面必须是编译期常量
例如
```
int day = 3;

switch (day)
{
    case 1:
        Console.WriteLine("周一");
        break;
    case 2:
        Console.WriteLine("周二");
        break;
    case 3:
        Console.WriteLine("周三");
        break;
    default:
        Console.WriteLine("其他");
        break;
}
```


## 循环语句

### while
语法：
while(condition)
{
	condition code;
}
```
int i = 0;
while()
{
	
}
```

### do while
语法:循环中的condition code 在测试之前至少执行一次
do
{
	condition code;
}
while(condition)


### for

### 1.基本语法
```
for(初始化;条件判断;迭代器)
{

}
```

1.正序遍历
```
string[] enemies = { "史莱姆", "哥布林", "巨龙" };

for (int i = 0; i < enemies.Length; i++)
{
    Console.WriteLine($"第 {i + 1} 个敌人是: {enemies[i]}");
}
```

2.多变量控制
```
for (int i = 0, j = 10; i < j; i++, j--)
{
    Console.WriteLine($"i={i}, j={j}");
}
// 输出：
// i=0, j=10
// i=1, j=9
 ... 
```
### 2.支持嵌套
```
for (int row = 0; row < 3; row++)
{
    for (int col = 0; col < 5; col++)
    {
        Console.Write("* ");
    }
    Console.WriteLine(); // 换行
}
```

### 3.特殊写法


