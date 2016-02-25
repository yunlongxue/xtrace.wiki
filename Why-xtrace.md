为什么不用gdb

	gdb作为可执行码级别的调试工具，性能强大。但是在实际使用时，会遇到如下几个问题：

要开启gdb调试，编译时候需要加-g选项，正常情况下很容易，但有时候很难，甚至是让人无能为力。在一些大项目中，为了确保编译的一致性，其Makefile是项目组维护的，每个人使用的同一份Makefile，因此个人没有权限改动。这就导致gdb的不可用性。

多进程/多线程。对于多进程和多线程程序，要使用gdb调试时，通常是先对gdb的入口点加一段sleep代码，调试完再改回去。如果一次调试不成功，多调试机器，该改动的工作量还是相当大，令人生烦。更甚者，有些进程线程时序严格，调试过程中会破坏时序。

权限问题。有一类插件型的项目是这样的：项目有一个主进程daemon；开发人员将需要实现的功能编译成so；由daemon负责触发。a)如果要调试自己开发的so代码，则需要在so入口点加sleep，通过daemon触发该so；进程树中找到该pid，gdb attach 该pid进行调试。b)实际情况可能相反，如果项目有很多开发人员，项目组为了保证该daemon进程不被破外导致所有开发人员都无法工作，用高权限的用户运行该daemon进程； 此时用gdb attach so进程，就出现权限不足错误。



为什么用xtrace

	xtrace 为了解决上述gdb出现的问题而开发。

部署方便。xtrace设计成只有一个可执行文件既xtrace；不需要任何配置文件，不需要其他的lib协助，不需要额外的权限，只需要复制该可执行文件到开发环境上任何目录即可以运行。

高可用性。。a) xtrace直接对源码进行调试，不需要改动项目的任何配置。b)xtrace不需要任何而外权限，只要开发人员对代码有写权限，既可以用xtrace调试。

功能强大。xtrace可以调试常规程序，daemon, so, 多进程/多线程等。不需要开发人员改动任何代码，既可以分析出程序的异常位置，运行时序，运行效率等。


xtrace功能

采用xtrace对源代码进行调试，只需要一次调试运行，可以分析出此次代码运行的流程； 如 main -> fun1 -> mysort -> fun2

采用xtrace对源代码进行调试，只需要一次调试运行，可以分析出代码的core dump位置； 包括导致core dump的源代码文件名，哪一行，哪一个函数； 以及是在循环中的第几次循环导致该core dump

采用xtrace对源代码进行调试，只需要一次调试运行，可以分析出程序的运行效率问题。如整个程序用了2.1s； fun函数用了2s；则效率问题在fun函数中。


xtrace示例

代码

示例程序xdump.c:(该代码在源代码中xdemo目录)：
`#include`
BEGIN=======================================================
#include <stdio.h>

void fun( )
{
        sleep( 2 );
}

int main(  )
{
        int i, j;

        fun();
        for ( i = 1; i < 10; i++ )  {
                j = 10 / ( i - 2 );
        }
        printf( "%d\n", j );
        return 0;
}
xdump.c:END=======================================================


进行xtrace调试
cd ~/xtrace/xdemo; make;
	xdump.c 编译后的可执行码是xdump;
	运行 ./xdump查看运行输出

xdump输出：
XTRACE|27142|Process (ppid=27065) start at: 2015-3-3:21-32-5
XTRACE|27142|xdump.c-15-main|1|0s|0s-523us|
XTRACE|27142|xdump.c-16-main|1|0s|0s-160us|
XTRACE|27142|xdump.c-10-fun|1|0s|0s-135us|
XTRACE|27142|xdump.c-11-fun|1|2s|2s-230us|
XTRACE|27142|xdump.c-18-main|1|2s|0s-253us|
XTRACE|27142|xdump.c-19-main|1|2s|0s-129us|
XTRACE|27142|xdump.c-20-main|1|2s|0s-145us|
XTRACE|27142|xdump.c-19-main|2|2s|0s-126us|
Floating point exception (core dumped)
根据输出信息， 分析xdump.c程序：
程序开始时间：2015-3-3:21-32-5 程序开始运行到完成，使用时间：2s
程序的执行路径如下: main -> fun -> main
程序的性能瓶颈在函数fun， 文件第11行，本处执行用了时间：2s 性能瓶颈代码：sleep( 2 );
程序在第19行第二次循环后产生异常。 所以dump.c在第20行，for循环执行第二次循环时候，程序出现异常。

`












