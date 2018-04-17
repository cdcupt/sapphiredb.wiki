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

_**这些是wiki上的一些特性**_
## 网络库
最开始打算采用的传输层协议是UDP多播+TCP的方案，因为上层的raft是基于消息系统来在副本域之间传递的，所以网络层会有大量小字节的负荷流动。
UDP多播可以减少每次消息传输的负荷，降低网络的拥塞。关于TCP的delay ack与nagle优化，不适用于消息的传递，因为raft虽然不保证可用性，
但也要减少网络延迟尽量减小网络抖动确保基本可用。但是UDP多播有几个问题，一是在广域网中网络设备如路由器都不支持转发多播数据，因为怕产生网络风暴，所以UDP多播的应用场景有局限，二是大量数据包的的涌入可能会造成网络利用率低下，而TCP的流量控制及拥塞控制能很好地解决这一问题。基于以上两点的考量，传输层协议采用TCP。

在test目录中给出了一个用网络库编写的一个web服务器epweb_test.cc，使用wrk在8线程200连接和12线程400连接30s的测试结果如下

Running 30s test @ http://127.0.0.1:19999

  8 threads and 200 connections
```
Thread Stats |  Avg    |  Stdev   |  Max |  +/- Stdev
--------------------------------------
Latency |  280.10us | 447.74us |  5.35ms  | 88.81%
Req/Sec |  354.11   | 407.74  |   1.97k  |  86.36%
```

```
Latency| Distribution
---------------
50% | 138.00us
75% | 236.00us
90% | 835.00us
99%  |  1.89ms
```

  3306 requests in 30.10s, 807.13KB read

  Socket errors: connect 0, read 6737, write 145, timeout 0

Requests/sec:    109.84

Transfer/sec:     26.82KB


Running 30s test @ http://127.0.0.1:19999

  12 threads and 400 connections

```
Thread Stats |  Avg   |   Stdev  |   Max |  +/- Stdev
--------------------------------------
Latency  | 252.70us | 736.41us | 45.64ms  | 95.45%
Req/Sec  | 170.22  |  250.51  |   1.61k  |  85.82%
```
```
Latency| Distribution
---------------
50% | 130.00us
75% | 197.00us
90% | 498.00us
99%  |  1.64ms
```

  8514 requests in 30.10s, 2.03MB read

  Socket errors: connect 0, read 9686, write 2, timeout 0

Requests/sec:    282.84

Transfer/sec:     69.05KB

目前设计师基于reactor模式设计的一个事件分离器，分别提供kequeue(BSD内核)，epoll(Linux)实例化方法。分别对应common下的kqueue.cc及
epoll_et.cc源文件。
## unique id
目前有几种序列号生成的方案
1. UUID，这种方案的好处是简单快捷，但是由于生成的id过长所以不考虑
2. 类snowflake方案，这种方案的好处是可以生成较短的id，缺点是不容易维护，类似的有美团的leaf，微信的序列号生成器
3. 依赖外部数据库的自增，这种方案不适用于对性能有较高要求的场景

由于这个项目希望有一套轻量级的服务所以采用了一种类snowflake形式的服务来提供uniqueid，不过服务会比较简单通过时间戳+随机序列
实现了一个简单的uniqueid服务。具体源文件在common/uniqueid.cc中
## 线程库
这里的线程库是对pthread的一些封装，主要提供了一个用c++11写的线程池，在common/pthread_pool.h中可以看到
## 定时器
定时器有3种比较经典的实现方式，最小堆，红黑树，时间轮
**复杂度比较：**
```
algo   | Add()    | Cancel() | Tick()   
--------------------------------------
最小堆 | O(log N) | O(N)     | O(1)     
红黑树 | O(log N) | O(N)     | O(log N) 
时间轮 | O(1)     | O(1)     | O(1)     
```
这里用时间轮实现了一个简单的定时器，不过该项目中并未使用。
# Raft
当前业界有很多分布式一致性复制协议，比如Paxos，Zab，Viewstamped Replication等，其中Lamport提出的Paxos被认为是分布式一致性复制协议的根本，其他的一致性复制协议都是其变种。但是Paxos论文中只给出了单个提案的过程，并没有给出复制状态机中需要的MultiPaxos的相关细节描述。Zab协议被应用在Zookeeper中，业界使用广泛，但是没有抽象成通用library。Viewstamped Replication虽然出来的比较早，但是一直没有流行起来，也没有几个实现。基于这几类分布式一致性复制协议可以构建满足CP(强一致性和分区容忍性)的分布式系统，对于可用性会因为保证多数副本存活和选主期间不可读写而打些折扣。 RAFT是斯坦福大学RamCloud项目中提出的分布式一致性复制协议，以易于理解著称，自推出之后业界涌现了很多RAFT的实现，包括CoreOS的etcd等。

这个项目的raft和etcd的raft很相似，提供一套比较纯的raft机制，由网络库来支持通信。在这个raft里每个node都有一个消息的接收区和消息的发送区，每个节点只负责处理消息接收区中的消息逻辑，并将心跳，日志复制等rpc均看成是对其他节点的消息发送压到消息发送区中，然后由网络库负责发送到其他节点的接收区中。所有消息都是以protobuf格式序列化的，序列化的文件在raft/raftpb中。
```protobuf
enum MessageType {
    MsgHeartbeat = 0;    //心跳消息
    MsgHeartbeatResp = 1;    //心跳回复消息
    MsgVote = 2;    //选举消息
    MsgVoteResp = 3;    //选举回复消息
    MsgApp = 4;    //附加日志消息
    MsgAppResp = 5;    //附加日志回复消息
    MsgHup = 6;    //暂时未用
    MsgCheckQuorum = 7;    //检查是否还是leader消息
    MsgTransferLeader = 8;    //领导人变更消息
    MsgSnap = 9;    //节点落后太多时，发送快照消息
    MsgNode = 10;    //新节点配置消息
}
```
在代码中每个节点都有两个function函数用来在leader-candidater-follower中切换，消息会传入_step可能对应stepLeader，stepFollower
等来处理消息逻辑
```c++
::std::function<void(sapphiredb::raft::Raft* r, raftpb::Message msg)> _step;
::std::function<void(sapphiredb::raft::Raft* r)> _tick;
```
_tick对应tickLeader，tickFollower等用来处理时钟逻辑。
> 这里有一个问题，这里的tick是1ms也就是说每隔ms_tick函数就要被回调一次，可能带来的影响是，函数执行/1ms过高带来的系统偏差较大。
但如果设置较大的tick又可能造成心跳的延时过高，脑裂情况不能被及时发现。因为按照论文的说法选举时间在150-300ms左右，那么心跳时间就
应该在15ms左右，如果tick设置在10ms那么心跳的偏差就可能在0-10m左右，相当于两倍的心跳间隔，会对系统的可用性带来不小的影响。

~~在论文中提到node有三种状态Leader，Candidater，Folloer，在这里加了一种Locking状态。在new node加入集群时需要一段时间同步
才能与大多数node保持基本一致，如果在新节点加入时立即参与选举，那么其实不能反映集群的真实状态。在论文中也有提到新配置加入时会经历三个阶段
才会同步到基本一致的状态，这里简化了一下，新节点加入时，先变为Locking并发送MsgNode消息，等收到Leader的snap并且大多数node有回应时时才变为Follower。~~

~~对于领导人的转换，对于多raft group的系统，领导人的转换可以均衡负载，由于引入了locking状态，leader转换之后会先退化成locking状态，等待新领导人的心跳包。如果转换失败，旧领导人超时之后又会恢复成leader。~~
>~~这里可能由于网络延迟出现脑裂情况，即两个领导人同时存在，可能还是不是最优的解决方案。~~

新加入的节点首先会成为follower并直接参与选举抑或成为candidate，这样对整个系统其实并没有太大的影响，因为这种情况是针对单个节点
的addNode行为来讨论的。这与新配置的改变对于大量节点的涌入，引入一个中间状态是必要的，这在后面会有讨论。

## 一些优化
### ReadIndex&&LeaseRead
Linearizable Read通俗来讲，就是读请求需要读到最新的已经commit的数据，不会读到老数据，一般的读操作要经过一次raft到最终log被状态机应用要经历过长的执行流，在论文中有提到两种优化读的方法及线性读和租约读。
线性读其实要解决两个问题，即避免腐朽读和避免由于网络传输的延时而无法在短时间内检测到脑裂情况，假设存在一个5副本的集群，那么脑裂情况可能导致2-3分开而2集群的那部分就是过期数据。
这里通过两个方法来保证线性一致性的模型：
1. 在当前任期内leader必须commit过数据
2. 向其他节点确认自己还是leader，即得到了大多数节点的保证，避免在脑裂中的小部分分区中
通过以上两个保证，即可确保读出来的数据是线性一致的。

在 Raft 论文里面，提到了一种通过 clock + heartbeat 的 lease read 优化方法。 leader在发送 heartbeat 的时候，会首先记录一个时间点 start，当系统大部分节点都回复了 heartbeat response，那么我们就可以认为 leader 的 lease 有效期可以到 start + election timeout / clock drift bound 这个时间点。
为什么能够这么认为呢？主要是在于 Raft 的选举机制，因为 follower 会在至少 election timeout 的时间之后，才会重新发生选举，所以下一个 leader 选出来的时间一定可以保证大于 start + election timeout / clock drift bound。
虽然采用 lease 的做法很高效，但仍然会面临风险问题，也就是我们有了一个预设的前提，各个服务器的 CPU clock 的时间是准的，即使有误差，也会在一个非常小的 bound 范围里面，如果各个服务器之间 clock 走的频率不一样，有些太快，有些太慢，这套 lease 机制就可能出问题。
### 日志空洞&&乱序提交
在去年的阿里的PolarDB中提到了一种优化raft的方法，即像muti paxos那样允许存在日志的空洞，这样可以减少网络抖动。但是在raft中，
日志的连续性是作为leader机制的基础，安全性没法保证，如果在协议层做优化，相当于退化成muti paxos。我考虑的实现是，log的提交是有序的，
但是在状态机加一层中间层来支持乱序提交。
# kv引擎
目前实现的方案为基于levelDB的LSM结构的实现，通过WAL来加速写，这部分还处于未完成阶段，暂时由levelDB替代。
