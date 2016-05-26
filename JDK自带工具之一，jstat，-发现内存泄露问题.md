# 说明
当java程序出现OOM异常而你需要重现分析并诊断时，或者你想检查你的应用程序是否有内存泄露的问题时，你该怎么办?

很明显，top, ps之类的工具是远远不够的，这时候你可以选择一些工具，比如Jprobe,Jprofiler,Rational Purify等等这些商业授权的Java剖析工具，它们很好用，但是还得需要MONEY；或许我们可以考虑一下JDK自带的一些免费工具，比如: jstack, jconsole, jinfo, jmap, jdb, jstat

jstat工具特别强大，有众多的可选项，详细查看堆内各个部分的使用量，以及加载类的数量。使用时，需加上查看进程的进程id，和所选参数。
执行：cd $JAVA_HOME/bin中执行jstat，注意jstat后一定要跟参数。

# jstat -help
    Usage: jstat -help|-options
           jstat -<option> [-t] [-h<lines>] <vmid> [<interval> [<count>]]
    
    Definitions:
      <option>      An option reported by the -options option
      <vmid>        Virtual Machine Identifier. A vmid takes the following form:
                         <lvmid>[@<hostname>[:<port>]]
                    Where <lvmid> is the local vm identifier for the target
                    Java virtual machine, typically a process id; <hostname> is
                    the name of the host running the target Java virtual machine;
                    and <port> is the port number for the rmiregistry on the
                    target host. See the jvmstat documentation for a more complete
                    description of the Virtual Machine Identifier.
      <lines>       Number of samples between header lines.
      <interval>    Sampling interval. The following forms are allowed:
                        <n>["ms"|"s"]
                    Where <n> is an integer and the suffix specifies the units as 
                    milliseconds("ms") or seconds("s"). The default units are "ms".
      <count>       Number of samples to take before terminating.
      -J<flag>      Pass <flag> directly to the runtime system.
    
## jstat 参数解释
    Options — 选项，我们一般使用 -gcutil 查看gc情况
    
    vmid — VM的进程号，即当前运行的java进程号
    
    interval — 间隔时间，单位为秒或者毫秒
    
    count — 打印次数，如果缺省则打印无数次

## Options选项
    -class：统计class loader行为信息
    -compile：统计编译行为信息
    -gc：统计jdk gc时heap信息
    -gccapacity：统计不同的generations（不知道怎么翻译好，包括新生区，老年区，permanent区）相应的heap容量情况
    -gccause：统计gc的情况，（同-gcutil）和引起gc的事件
    -gcnew：统计gc时，新生代的情况
    -gcnewcapacity：统计gc时，新生代heap容量
    -gcold：统计gc时，老年区的情况
    -gcoldcapacity：统计gc时，老年区heap容量
    -gcpermcapacity：统计gc时，permanent区heap容量
    -gcutil：统计gc时，heap情况
    -printcompilation：在Java的方法被编译时，打印其跟踪信息

# DEMO，OOM先兆
    sudo /usr/java/jdk1.6.0_15/bin/jstat -gcutil -h320 13456 1000
![执行gcutil结果](https://github.com/hyatzh/classroom/blob/master/jstat_gc.png)

## 命令输出的内容解释
    S0     Heap上的 Survivor space 0 区已使用空间的百分比
    S1     Heap上的 Survivor space 1 区已使用空间的百分比
    E      Heap上的 Eden space 区已使用空间的百分比
    O      Heap上的 Old space 区已使用空间的百分比
    P      Perm space 区已使用空间的百分比
    YGC    从应用程序启动到采样时发生 Young GC 的次数
    YGCT   从应用程序启动到采样时 Young GC 所用的时间(单位秒)
    FGC    从应用程序启动到采样时发生 Full GC 的次数
    FGCT   从应用程序启动到采样时 Full GC 所用的时间(单位秒)
    GCT    从应用程序启动到采样时用于垃圾回收的总时间(单位秒)

监控内存使用情况 参数 （查看内存溢出相对有用）

jstat -gccause 2083 5000 （每隔5秒监控一次）

输出内容含义如下：

    S0	    Survivor space 0 utilization as a percentage of the space's current capacity.
    S1	    Survivor space 1 utilization as a percentage of the space's current capacity.
    E	    Eden space utilization as a percentage of the space's current capacity.
    O	    Old space utilization as a percentage of the space's current capacity.
    P	    Permanent space utilization as a percentage of the space's current capacity.
    YGC	    Number of young generation GC events.
    YGCT    Young generation garbage collection time.
    FGC	    Number of full GC events.
    FGCT    Full garbage collection time.
    GCT	    Total garbage collection time.
    LGCC    Cause of last Garbage Collection.
    GCC	    Cause of current Garbage Collection.

# JVM内存介绍和GC机制
## JVM内存组成
1. 永久存储区（Permanent Space），none heap
2. 堆空间（The Heap Space）， heap

其中堆空间又分为新生区（Young (New) generation space）和养老区（Tenure (Old) generation space），新生区又分为伊甸园（Eden space），幸存者0区（Survivor 0 space）和幸存者1区（Survivor 1 space）。具体分区如下图：
![JVM内存组成](https://github.com/hyatzh/classroom/blob/master/jvm.gif)

**永久存储区（Permanent Space）**：永久存储区是JVM的驻留内存，用于存放JDK自身所携带的Class,Interface的元数据，应用服务器允许必须的 Class,Interface的元数据和Java程序运行时需要的Class和Interface的元数据。被装载进此区域的数据是不会被垃圾回收器回收掉的，关闭JVM时，释放此区域所控制的内存。

**堆空间（The Heap Space）**：是JAVA对象生死存亡的地区，JAVA对象的出生，成长，死亡都在这个区域完成。堆空间又分别按JAVA对象的创建和年龄特征分为养老区和新生区。

**新生区（Young (New) generation space）**：新生区的作用包括JAVA对象的创建和从JAVA对象中筛选出能进入养老区的JAVA对象。

**伊甸园（Eden space）**：JAVA对空间中的所有对象在此出生，该区的名字因此而得名。也即是说当你的JAVA程序运行时，需要创建新的对象，JVM将在该区为你创建一个指定的对象供程序使用。创建对象的依据即是永久存储区中的元数据。

**幸存者0区（Survivor 0 space）和幸存者1区（Survivor1 space）**：当伊甸园的控件用完时，程序又需要创建对象；此时JVM的垃圾回收器将对伊甸园区进行垃圾回收，将伊甸园区中的不再被其他对象所引用的对象进行销毁工作。同时将伊甸园中的还有其他对象引用的对象移动到幸存者0区。幸存者0区就是用于存放伊甸园垃圾回收时所幸存下来的JAVA对象。当将伊甸园中的还有其他对象引用的对象移动到幸存者0区时，如果幸存者0区也没有空间来存放这些对象时，JVM的垃圾回收器将对幸存者0区进行垃圾回收处理，将幸存者0区中不在有其他对象引用的JAVA对象进行销毁，将幸存者0区中还有其他对象引用的对象移动到幸存者1区。幸存者1区的作用就是用于存放幸存者0区垃圾回收处理所幸存下来的JAVA对象。

**养老区（Tenure (Old) generation space）**：用于保存从新生区筛选出来的JAVA对象。