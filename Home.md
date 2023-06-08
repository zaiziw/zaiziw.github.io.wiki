Welcome to the zaiziw.github.io wiki!
```mermaid
graph TD
A[源程序]
    A-->|预处理器|B[经过预处理的源程序]
    B-->|编译器|C[目标汇编程序]
    C-->|汇编器|D[可重定位机器代码]
    D-->|链接器 + 加载器 + 库文件/可重定向对象文件|E[目标机器代码]
    F[语言处理系统]
```