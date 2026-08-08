# 2.6 卸载、调试与性能分析

**中文** | [English](../../en/chapter-2-implementation/06-teardown-debug-performance.md) | [目录](../index.md)

> 第二章：FUSE 代码实现分析 · 第 6/6 篇

最后一篇把正常路径之外的工程问题串起来：连接销毁、强制 abort、fusectl、tracepoints、延迟拆分、性能调优和故障测试。一个 FUSE 实现只有在 daemon 消失和系统压力下仍有确定行为，才算完整。

## 1. 退出不只是 `umount`

相关事件至少有：

- 正常 unmount；
- lazy unmount；
- daemon 主动关闭 transport；
- 管理员通过 fusectl abort；
- mount namespace 消失；
- virtio 设备移除或 host backend 断开；
- 初始化未完成时失败；
- 系统 shutdown。

每种入口都应汇入一致的 connection teardown，而不能各自释放一部分对象。

## 2. 销毁顺序的核心约束

概念上的安全顺序是：

```text
阻止或拒绝新请求
  -> 标记 disconnected/aborted
  -> transport 不再把请求交给 daemon
  -> 结束 pending 和 processing 请求
  -> 唤醒应用、daemon reader 和 background producer
  -> 清理 DAX/passthrough/open/lookup 状态
  -> 等待异步引用与 RCU/workqueue 回调退出
  -> 释放 mount、channel、connection
```

实际代码会因引用关系交错而并行执行其中部分步骤，但必须满足“对象在最后一个可能访问者之后才释放”。

## 3. dirty data 是最困难的退出状态

daemon 消失时，页缓存中可能仍有脏数据。内核不能凭空把它写到后端，也不能把未持久化数据报告为成功。后续 writeback/fsync 应收到连接错误，mapping error 必须可被应用观察。

强制 unmount/abort 的目标是终止挂死和释放资源，不保证挽救脏数据。生产系统需要在控制面明确区分：优雅 drain、有限时间 shutdown、最后的强制 abort。

## 4. fusectl 控制文件系统

挂载 `fusectl` 后，每个连接目录提供关键文件：

| 文件 | 含义 |
| --- | --- |
| `waiting` | 当前等待或进行中的 FUSE 请求数量，用于发现卡住连接 |
| `abort` | 写入以中止连接并唤醒请求 |
| `max_background` | 后台请求上限，可读写 |
| `congestion_threshold` | 连接开始被视作拥塞的阈值 |

`waiting` 持续非零只能说明有未完成工作。要判断 daemon、后端还是 DAX slot 卡住，仍需请求级时间戳和 daemon 指标。

## 5. 内核 tracepoints

`fs/fuse/fuse_trace.h` 定义了请求生命周期 tracepoints：

- `fuse_request_send`：准备发送；
- `fuse_request_sent`：请求已交给 transport/daemon；
- `fuse_request_end`：请求完成。

配合 opcode、node ID、unique 和 error，可以测出内核排队加 daemon/backend 的总耗时。若 daemon 同时记录 dequeue 与 backend completion，就能进一步拆分。

还可以结合：

- syscall tracepoints 或 `strace`：用户看到的边界；
- VFS、writeback、filemap 和 iomap tracepoints；
- `perf`：CPU、锁竞争和 copy 热点；
- eBPF/kprobe：给缺少 tracepoint 的函数补临时观测；
- PSI、调度和 block/network 指标：判断 daemon 被饿死还是后端慢。

## 6. 四段延迟模型

一次请求的延迟可以分为：

```text
T_total = T_kernel_queue
        + T_transport_and_daemon_queue
        + T_backend
        + T_reply_and_wakeup
```

对缓存命中，可能根本没有 FUSE request；对一个 syscall，也可能有多个 request。所以应按 unique 测请求，再按 syscall/request group 汇总，不能简单拿两条日志相减。

## 7. 性能调优顺序

建议按以下顺序优化：

1. **减少请求数**：合理的 entry/attr timeout、readdirplus、批量 FORGET；
2. **避免无效复制**：根据负载评估 passthrough、splice、DAX 或较大请求；
3. **提高并行度**：daemon worker、background slots、后端连接池；
4. **控制尾延迟**：限流、公平队列、deadline 和避免超长单任务；
5. **改进数据局部性**：readahead、writeback 聚合、DAX 工作集；
6. **最后再微调锁和分配**。

若瓶颈是每次 pathname 的远程 RTT，把 context switch 降低几个百分点不会改变数量级。

## 8. 参数调优的权衡

- 增大 `max_background`：吞吐可能提高，但内存、后端排队和 abort 时间也上升；
- 增大 I/O size：减少请求头和往返，但单请求占用 worker 更久，short I/O 影响更大；
- 延长 cache timeout：减少 metadata 请求，但扩大陈旧窗口；
- 开启 writeback cache：聚合更好，但错误延迟且一致性更复杂；
- 增大 DAX window：减少回收等待，但占用更多 guest/host 地址空间与共享内存；
- aggressive reclaim：释放更快，但 layout break 和 mapping 抖动可能反而降低性能。

任何参数都应结合 p50/p99、请求率、队列深度和错误率评估。

## 9. 常见故障定位表

| 症状 | 首要检查 |
| --- | --- |
| mount 卡在 INIT | daemon 是否读取/回复 INIT、版本与响应长度 |
| `stat` 很慢 | dentry/attr lease、LOOKUP/GETATTR 请求数、远程 RTT |
| read 吞吐低 | cache 命中、request size、readahead、daemon copy 与 backend |
| write 返回快但 fsync 慢 | writeback 队列、daemon 持久化、mapping error |
| waiting 持续增长 | daemon workers、backend 饱和、request deadlock |
| mmap 随机卡住 | fault、invalidate lock、writeback 或 DAX range wait |
| DAX 大 I/O 频繁短读写 | window slot 耗尽、mapping reclaim、部分完成后的错误 |
| unmount 卡住 | open handles、background requests、daemon recursion、dirty data |

## 10. 故障注入测试矩阵

全面测试至少覆盖：

- 每种 opcode 在 daemon dequeue 前、处理中、reply 前杀 daemon；
- reply 截断、过长、错误 unique、重复和迟到；
- signal 与正常完成竞态；
- lookup/forget/open/unlink/rename 交错；
- writeback 期间 ENOSPC、EIO、连接断开；
- 队列达到 background 上限；
- daemon 自身发生内存回收和 backing-FS I/O；
- DAX free range 为零、所有 mapping 有引用、REMOVEMAPPING 延迟；
- truncate 与 DAX read/write/fault 并发；
- timeout 前零进度、部分进度和 timeout 后迟到完成；
- unmount 时仍有 mmap、open file 和 dirty folio。

## 11. 代码修改的验证层次

修改 FUSE 内核代码后，应按风险逐层验证：

1. 编译涉及的配置组合：FUSE、CUSE、virtio-fs、DAX、io_uring；
2. 运行现有 xfstests 和 FUSE/virtio-fs 专项测试；
3. 用最小 daemon 验证协议边界与错误注入；
4. 使用 KASAN/KCSAN/lockdep 检查生命周期与竞态；
5. 压测回收、writeback、mmap 与 unmount；
6. 比较功能修改前后的请求数、CPU、吞吐和尾延迟。

timeout/fallback 修改尤其需要验证迭代器、`ki_pos` 和返回值，而不只是确认“应用没有挂住”。

## 12. 全教程总结

FUSE 的实现是一组跨 VFS、协议队列、daemon 和后端的状态机。性能来自缓存和并行，正确性来自 identity、lease、请求所有权和明确的失败语义。读源码时沿“VFS 入口 → `fuse_args` → channel/request → daemon reply → cache/对象更新”追踪，就能把分散在多个文件中的实现还原为完整链路。

[上一篇：mmap、virtio-fs 与 DAX](05-mmap-and-dax.md) | [返回中文目录](../index.md) | [教程首页](../../fuse.md)
