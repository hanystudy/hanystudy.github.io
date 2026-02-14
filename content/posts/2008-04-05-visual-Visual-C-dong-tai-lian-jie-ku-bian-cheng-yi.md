+++


title = "Visual C++动态链接库编程（一）"
slug = "2008-04-05-visual-Visual-C-dong-tai-lian-jie-ku-bian-cheng-yi"
date = 2008-04-05
description = "最近在网上闲逛，一是为了巩固和拓展一下对C/C++的研习，二是大致感受下windows编程原理。当然最近被汇编也搞的比较晕乎，找机会出来透点新鲜空气。"

[taxonomies]
tags = ["dll", "vc++", "转载"]
+++

最近在网上闲逛，一是为了巩固和拓展一下对C/C++的研习，二是大致感受下windows编程原理。当然最近被汇编也搞的比较晕乎，找机会出来透点新鲜空气。

 要说我接触VC的时间很短，仅凭一两个工程实例和一本本科阶段教材恐怕也是微不足道。下面这篇文章就是对书本之外相当不错的补充，当然此类书籍绝不缺少字纸版本。只不过，文章作者宋宝华老师所展现给我们的，却不比任何动辄数百页的书商们逊色。

 　　<strong>1.概论</strong>

　　先来阐述一下DLL(Dynamic Linkable Library)的概念，你可以简单的把DLL看成一种仓库，它提供给你一些可以直接拿来用的变量、函数或类。在仓库的发展史上经历了“无库－静态链接库－动态链接库”的时代。静态链接库与动态链接库都是共享代码的方式，如果采用静态链接库，则无论你愿不愿意，lib中的指令都被直接包含在最终生成的EXE文件中了。但是若使用DLL，该DLL不必被包含在最终EXE文件中，EXE文件执行时可以“动态”地引用和卸载这个与EXE独立的DLL文件。静态链接库和动态链接库的另外一个区别在于静态链接库中不能再包含其他的动态链接库或者静态库，而在动态链接库中还可以再包含其他的动态或静态链接库。

  对动态链接库，我们还需建立如下概念：

　　（1）DLL 的编制与具体的编程语言及编译器无关

　　只要遵循约定的DLL接口规范和调用方式，用各种语言编写的DLL都可以相互调用。譬如Windows提供的系统DLL（其中包括了Windows的API），在任何开发环境中都能被调用，不在乎其是Visual Basic、Visual C++还是Delphi。

　　（2）动态链接库随处可见

　　我们在Windows目录下的system32文件夹中会看到kernel32.dll、user32.dll和gdi32.dll，windows的大多数API都包含在这些DLL中。kernel32.dll中的函数主要处理内存管理和进程调度；user32.dll中的函数主要控制用户界面；gdi32.dll中的函数则负责图形方面的操作。

　　一般的<a target="_blank" href="http://dev.yesky.com/" class="bluekey">程序</a>员都用过类似MessageBox的函数，其实它就包含在user32.dll这个动态链接库中。由此可见DLL对我们来说其实并不陌生。

　　(3)VC动态链接库的分类

　　Visual C++支持三种DLL，它们分别是Non-MFC DLL（非MFC动态库）、MFC Regular DLL（MFC规则DLL）、MFC Extension DLL（MFC扩展DLL）。

　　非MFC动态库不采用MFC类库结构，其导出函数为标准的C接口，能被非MFC或MFC编写的应用程序所调用；MFC规则DLL 包含一个继承自CWinApp的类，但其无消息循环；MFC扩展DLL采用MFC的动态链接版本创建，它只能被用MFC类库所编写的应用程序所调用。

　　由于本文篇幅较长，内容较多，势必需要先对阅读本文的有关事项进行说明，下面以问答形式给出。

　　问：本文主要讲解什么内容？

　　答：本文详细介绍了DLL编程的方方面面，努力学完本文应可以对DLL有较全面的掌握，并能编写大多数DLL程序。

　　问：如何看本文？

　　答：本文每一个主题的讲解都附带了源代码例程，可以随文下载（每个工程都经WINRAR压缩）。所有这些例程都由笔者编写并在VC++6.0中调试通过。

　　当然看懂本文不是读者的最终目的，读者应亲自动手实践才能真正掌握DLL的奥妙。

　　问：学习本文需要什么样的基础知识？

　　答：如果你掌握了C，并大致掌握了C++，了解一点MFC的知识，就可以轻松地看懂本文。

　<strong>　2.静态链接库</strong>

　　对静态链接库的讲解不是本文的重点，但是在具体讲解DLL之前，通过一个静态链接库的例子可以快速地帮助我们建立“库”的概念。
<table border="0" align="center" width="90%">
<tr>
<td>
<p align="center"><img border="0" src="http://dev.yesky.com/imagelist/05/10/6v58bw881n81.jpg" />
图1 建立一个静态链接库</td>
</tr>
</table>
　　如图1，在VC++6.0中new一个名称为libTest的static library工程（单击此处下载本工程），并新建lib.h和lib.cpp两个文件，lib.h和lib.cpp的源代码如下：
<table border="1" bgColor="#e3e3e3" align="center" width="90%" borderColor="#cccccc">
<tr>
<td>//文件：lib.h

#ifndef LIB_H
#define LIB_H
extern "C" int add(int x,int y);　　　//声明为C编译、连接方式的外部函数
#endif

//文件：lib.cpp

#include "lib.h"
int add(int x,int y)
{
　return x + y;
}</td>
</tr>
</table>
　　编译这个工程就得到了一个.lib文件，这个文件就是一个函数库，它提供了add的功能。将头文件和.lib文件提交给用户后，用户就可以直接使用其中的add函数了。

　　标准Turbo C2.0中的C库函数（我们用来的scanf、printf、memcpy、strcpy等）就来自这种静态库。

　　下面来看看怎么使用这个库，在libTest工程所在的工作区内new一个libCall工程。libCall工程仅包含一个main.cpp文件，它演示了静态链接库的调用方法，其源代码如下：
<table border="1" bgColor="#e3e3e3" align="center" width="90%" borderColor="#cccccc">
<tr>
<td>#include &lt;stdio.h&gt;
#include "..\lib.h"
#pragma comment( lib, "..\\debug\\libTest.lib" ) 　//指定与静态库一起连接

int main(int argc, char* argv[])
{
　printf( "2 + 3 = %d", add( 2, 3 ) );
}</td>
</tr>
</table>
　　静态链接库的调用就是这么简单，或许我们每天都在用，可是我们没有明白这个概念。代码中#pragma comment( lib , "..\\debug\\libTest.lib" )的意思是指本文件生成的.obj文件应与libTest.lib一起连接。如果不用#pragma comment指定，则可以直接在VC++中设置，如图2，依次选择tools、options、directories、library files菜单或选项，填入库文件路径。图2中加红圈的部分为我们添加的libTest.lib文件的路径。
<table border="0" align="center" width="90%">
<tr>
<td>
<p align="center"><img border="0" src="http://dev.yesky.com/imagelist/05/10/rcw6s5cz52wb.jpg" />
图2 在VC中设置库文件路径</td>
</tr>
</table>
　　这个静态链接库的例子至少让我们明白了库函数是怎么回事，它们是哪来的。我们现在有下列模糊认识了：

　　（1）库不是个怪物，编写库的程序和编写一般的程序区别不大，只是库不能单独执行；

　　（2）库提供一些可以给别的程序调用的东东，别的程序要调用它必须以某种方式指明它要调用之。

　　以上从静态链接库分析而得到的对库的懵懂概念可以直接引申到动态链接库中，动态链接库与静态链接库在编写和调用上的不同体现在库的外部接口定义及调用方式略有差异。

<strong>3.库的调试与查看

</strong>　　在具体进入各类DLL的详细阐述之前，有必要对库文件的调试与查看方法进行一下介绍，因为从下一节开始我们将面对大量的例子工程。

　　由于库文件不能单独执行，因而在按下F5（开始debug模式执行）或CTRL+F5（运行）执行时，其弹出如图3所示的对话框，要求用户输入可执行文件的路径来启动库函数的执行。这个时候我们输入要调用该库的EXE文件的路径就可以对库进行调试了，其调试技巧与一般应用工程的调试一样。
<table border="0" align="center" width="90%">
<tr>
<td>
<p align="center"><img border="0" src="http://dev.yesky.com/imagelist/05/10/xupwa5a7t93h.jpg" />
图3 库的调试与“运行”</td>
</tr>
</table>
　　通常有比上述做法更好的调试途径，那就是将库工程和应用工程（调用库的工程）放置在同一VC工作区，只对应用工程进行调试，在应用工程调用库中函数的语句处设置断点，执行后按下F11，这样就单步进入了库中的函数。第2节中的libTest和libCall工程就放在了同一工作区，其工程结构如图4所示。
<table border="0" align="center" width="90%">
<tr>
<td>
<p align="center"><img border="0" src="http://dev.yesky.com/imagelist/05/10/lv690b4m255y.jpg" />
图4　把库工程和调用库的工程放入同一工作区进行调试</td>
</tr>
</table>
　　上述调试方法对静态链接库和动态链接库而言是一致的。所以本文提供下载的所有源代码中都包含了库工程和调用库的工程，这二者都被包含在一个工作区内，这是笔者提供这种打包下载的用意所在。

　　动态链接库中的导出接口可以使用Visual C++的Depends工具进行查看，让我们用Depends打开系统目录中的user32.dll，看到了吧？红圈内的就是几个版本的MessageBox了！原来它真的在这里啊，原来它就在这里啊！
<table border="0" align="center" width="90%">
<tr>
<td>
<p align="center"><img border="0" src="http://dev.yesky.com/imagelist/05/10/4q1kv1nrlhov.jpg" />
图5　用Depends查看DLL</td>
</tr>
</table>
　　当然Depends工具也可以显示DLL的层次结构，若用它打开一个可执行文件则可以看出这个可执行文件调用了哪些DLL。

　　好，让我们正式进入动态链接库的世界，先来看看最一般的DLL，即非MFC DLL。