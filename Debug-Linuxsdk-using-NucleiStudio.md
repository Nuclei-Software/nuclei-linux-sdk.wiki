# How to debug linux sdk on Nuclei Studio

> 关于Nuclei Linux SDK的编译开发使用, 参见 https://github.com/Nuclei-Software/nuclei-linux-sdk

本文档主要说明如何调试在板子上运行的程序，调试原理是用pc端openocd做gdb server，接收pc端gdb发送过来的命令，通过jtag与板子进行通信，完成相应命令的处理。gdb 和openocd 可以不是用一台pc，关于openocd的具体工作原理不在本文介绍之列，可以网上自行查阅相关资料。

下面以调试linux kernel 为例子说明如何使用nuclei studio 来单步调试程序, 其他程序调试可以参考此例子。