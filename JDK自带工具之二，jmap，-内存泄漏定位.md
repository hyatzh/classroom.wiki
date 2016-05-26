# 前言
Jmap是JDK自带的一个轻量级小工具。位于java的bin目录下，它能够打印出某个java进程（使用pid）内存中所有‘对象’的情况（如：产生那些对象，及其数量）。它不仅可以输出所有内存中对象的工具，甚至可以将VM 中的heap，以二进制输出成文本。使用方法 jmap -histo pid。也可以将其保存到文本中去，在一段时间后，使用文本对比工具，可以对比出GC回收了哪些对象。还可以和jhat (Java Heap Analysis Tool)一起使用，能够以图像的形式直观的展示当前内存是否有问题。

# jmap -help
    Usage:
        jmap [option] <pid>
            (to connect to running process)
        jmap [option] <executable <core>
            (to connect to a core file)
        jmap [option] [server_id@]<remote server IP or hostname>
            (to connect to remote debug server)
    
    where <option> is one of:
        <none>               to print same info as Solaris pmap
        -heap                to print java heap summary
        -histo[:live]        to print histogram of java object heap; if the "live"
                             suboption is specified, only count live objects
        -permstat            to print permanent generation statistics
        -finalizerinfo       to print information on objects awaiting finalization
        -dump:<dump-options> to dump java heap in hprof binary format
                             dump-options:
                               live         dump only live objects; if not specified,
                                            all objects in the heap are dumped.
                               format=b     binary format
                               file=<file>  dump heap to <file>
                             Example: jmap -dump:live,format=b,file=heap.bin <pid>
        -F                   force. Use with -dump:<dump-options> <pid> or -histo
                             to force a heap dump or histogram when <pid> does not
                             respond. The "live" suboption is not supported
                             in this mode.
        -h | -help           to print this help message
        -J<flag>             to pass <flag> directly to the runtime system
    
## jmap 参数介绍
    注意：jmap大部分功能都只能在Linux下运行，在windows下只有-dump和-histo选项有效
    -dump:[live,]format=b,file=<filename>    使用hprof二进制形式,输出jvm的heap内容到文件=. live子选项是可选的，假如指定live选项,那么只输出活的对象到文件.
    -finalizerinfo                           打印正等候回收的对象的信息.
    -heap                                    打印heap的概要信息，GC使用的算法，heap的配置及wise heap的使用情况.
    -histo[:live]                            打印每个class的实例数目,内存占用,类全名信息. VM的内部类名字开头会加上前缀”*”. 如果live子参数加上后,只统计活的对象数量.
    -permstat                                打印classload和jvm heap持久代的信息. 包含每个classloader的名字,活泼性,地址,父classloader和加载的class数量. 另外,内部String的数量和占用内存数也会打印出来.
    -F                                       强迫，在pid没有相应的时候使用-dump或者-histo参数. 在这个模式下,live子参数无效.
    -h | -help                               打印辅助信息