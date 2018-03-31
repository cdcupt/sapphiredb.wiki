# 总览
sapphiredb是一个分布式的kv，通过basic raft的一致性保证来实现一个线性一致性的分布式系统。在repo中，除了底层的kv引擎，主要分为common部分和raft部分，common部分主要包含底层的依赖库，如日志库，网络库，线程库，raft就是basic raft的服务。下面将分开叙述各部分的实现。

# common
包括一个日志库spdlog, 网络库，序列号生成服务，线程库，定时器(弃用)。
## spdlog(日志库)
spdlog是一个高性能的开源日志库，用c++11编写。
* Very fast - performance is the primary goal (see benchmarks below).
* Headers only, just copy and use.
* Feature rich call style using the excellent fmt library.
* Optional printf syntax support.
* Extremely fast asynchronous mode (optional) - using lockfree queues and other tricks to reach millions of calls/sec.
* Custom formatting.
* Conditional Logging
* Multi/Single threaded loggers.
* Various log targets:
* Rotating log files.
* Daily log files.
* Console logging (colors supported).
* syslog.
* Windows debugger (OutputDebugString(..))
* Easily extendable with custom log targets (just implement a single function in the sink interface).
* Severity based filtering - threshold levels can be modified in runtime as well as in compile time.
这些是wiki上的一些特性
## 网络库
最开始打算采用的传输层协议是UDP多播+TCP的方案，因为上层的raft是基于消息系统来在副本域之间传递的，所以网络层会有大量小字节的负荷流动。
UDP多播可以减少每次消息传输的负荷，降低网络的拥塞。关于TCP的delay ack与nagle优化，不适用于消息的传递，因为raft虽然不保证可用性，
但也要减少网络延迟尽量减小网络抖动确保基本可用。但是UDP多播有几个问题，一是在广域网中网络设备如路由器都不支持转发多播数据，因为怕产生网络风暴，所以UDP多播的应用场景有局限，二是大量数据包的的涌入可能会造成网络利用率低下，而TCP的流量控制及拥塞控制能很好地解决这一问题。基于以上两点的考量，传输层协议采用TCP。

目前设计师基于reactor模式设计的一个事件分离器，分别提供kequeue(BSD内核)，epoll(Linux)实例化方法。分别对应common下的kqueue.cc及
epoll_et.cc源文件。