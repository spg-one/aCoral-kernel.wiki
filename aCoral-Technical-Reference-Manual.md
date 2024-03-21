# 1. 启动
对于不同的SOC，上电之后的启动流程各不相同，因此本仓库中并没有SOC上电之后最初的启动代码（一般常见的名称包括start.S、crt.S等），这部分代码由SOC的厂商提供。最初的上电启动代码中应包含时钟初始化、存储器初始化、堆栈初始化、串口初始化、等bootloader的基本内容，最后跳转到aCoral内核中kernel/core.c的acoral_start()函数。
```
void acoral_start()
{
	ACORAL_LOG_TRACE("Kernel Module Init Start!\n");

	/*内核模块初始化*/
	acoral_module_init();

	/*主cpu开始函数*/
	acoral_core_cpu_start();
}
```
* acoral_module_init()就是对内核模块中的线程管理、线程交互、内存管理、中断管理四个子模块进行初始化；
* acoral_core_cpu_start()中会创建init、idle、daem三个最基础的线程，分别用于系统初始化、系统空转、线程回收，最后开启系统调度器，并切换到init、idle、daem三个中优先级最高的init线程，从此一去不返...

# 2. 线程管理