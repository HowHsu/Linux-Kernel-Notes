# Catalog

This blog is based on github pages, comments are welcome through github issues :)

* ### [PCIe protocol](./kernel/pcie/pcie.md)
* ### Nvme Driver
    * #### [nvme driver init](./kernel/nvme/driver_init.md)
    * #### [nvme device init](./kernel/nvme/nvme_probe.md)
        * ##### [nvme_reset_work](./kernel/nvme/nvme_reset_work.md)
        * ##### [nvme_scan_work](./kernel/nvme/nvme_scan_work)
* ### Generic Block Layer
    * #### [tagset](./kernel/block/tagset.md)
    * #### [life cycle of bio](./kernel/block/bio.md)
    * #### [life cycle of request](./kernel/block/request.md)
* ### Scheduler
    * #### [preempt](./kernel/scheduler/preempt.md)
    * #### [schedule() function](./kernel/scheduler/schedule.md)
* ### VFS
    * #### [dentry_inode](./kernel/vfs/dentry_inode.md)
    * #### [mount](./kernel/vfs/mount.md)
    * #### [mount_lock](./kernel/vfs/mount_lock.md)
    * #### [extent](./kernel/vfs/extent.md)
    * #### [iomap](./kernel/vfs/iomap.md)
    * #### [open](./kernel/vfs/open.md)
    * #### [bind_mount](./kernel/vfs/bind_mount/bind_mount.md)
    	* ##### [lock_mount()(WIP)](./kernel/vfs/bind_mount/lock_mount.md)
    	* ##### [__do_loopback()(WIP)](./kernel/vfs/bind_mount/__do_loopback.md)
    	* ##### [graft_tree()(WIP)](./kernel/vfs/bind_mount/graft_tree.md)
    * #### [selinux(WIP)](./kernel/vfs/selinux.md)
    * #### [posix_acl(WIP)](./kernel/vfs/posix_acl.md)
    * #### [getdents64_and_dentry_and_fuse(WIP)](./kernel/vfs/getdents64_and_dentry_and_fuse.md)
    * #### [dentry_lifecycle(TODO)](./kernel/vfs/dentry_lifecycle.md)
    * #### [page_cache_lifecycle.md(TODO)](./kernel/vfs/page_cache_lifecycle.md)
    * #### [devtmpfs(TODO)](./kernel/vfs/devtmpfs.md)
    * #### [bdev_filesystem(TODO)](./kernel/vfs/bdev.md)
    * #### [dentry_state(TODO)](./kernel/vfs/dentry_state.md)
* ### virtiofs
    * #### [virtiofs](./kernel/virtiofs/virtiofs.md)
    * #### [virtiofsd](./kernel/virtiofs/virtiofsd.md)
* ###cloud-hypervisor 
    * #### [vm create and boot](./kernel/cloud-hypervisor/vm_create_boot.md)
    * #### [cpu initialization](./kernel/cloud-hypervisor/cpu.md)
    * #### [mem initialization](./kernel/cloud-hypervisor/mem.md)
    * #### [device initialization](./kernel/cloud-hypervisor/device.md)
    * #### [fs initialization](./kernel/cloud-hypervisor/fs.md)
* ### [FUSE subsystem tutorial / FUSE 子系统教程 by AI (注：这一章由AI生成供个人学习使用未进行正确性准确性验证)](./kernel/FUSE/fuse.md)
    * #### [中文目录](./kernel/FUSE/zh/index.md)
        * ##### 第一章：FUSE 子系统设计
            * [1.1 边界、分层与端到端架构](./kernel/FUSE/zh/chapter-1-design/01-boundary-and-architecture.md)
            * [1.2 核心对象、协议身份与能力协商](./kernel/FUSE/zh/chapter-1-design/02-object-model-and-protocol.md)
            * [1.3 缓存、I/O 模式与一致性模型](./kernel/FUSE/zh/chapter-1-design/03-caching-and-coherency.md)
            * [1.4 并发、背压、安全与失败模型](./kernel/FUSE/zh/chapter-1-design/04-concurrency-security-and-failure.md)
        * ##### 第二章：FUSE 代码实现分析
            * [2.1 源码地图、模块初始化、挂载与 FUSE_INIT](./kernel/FUSE/zh/chapter-2-implementation/01-source-map-mount-init.md)
            * [2.2 路径解析、目录操作、属性与引用记账](./kernel/FUSE/zh/chapter-2-implementation/02-namespace-and-metadata.md)
            * [2.3 OPEN、缓存读写、Direct I/O、Writeback 与 RELEASE](./kernel/FUSE/zh/chapter-2-implementation/03-open-read-write.md)
            * [2.4 请求分配、队列状态机与 /dev/fuse 传输](./kernel/FUSE/zh/chapter-2-implementation/04-request-transport.md)
            * [2.5 普通 mmap 与 virtio-fs DAX](./kernel/FUSE/zh/chapter-2-implementation/05-mmap-and-dax.md)
            * [2.6 卸载、Abort、调试方法与性能分析](./kernel/FUSE/zh/chapter-2-implementation/06-teardown-debug-performance.md)
    * #### [English contents](./kernel/FUSE/en/index.md)
        * ##### Chapter 1: FUSE subsystem design
            * [1.1 Boundaries, layers, and end-to-end architecture](./kernel/FUSE/en/chapter-1-design/01-boundary-and-architecture.md)
            * [1.2 Core objects, protocol identity, and capability negotiation](./kernel/FUSE/en/chapter-1-design/02-object-model-and-protocol.md)
            * [1.3 Caching, I/O modes, and coherency](./kernel/FUSE/en/chapter-1-design/03-caching-and-coherency.md)
            * [1.4 Concurrency, backpressure, security, and failure](./kernel/FUSE/en/chapter-1-design/04-concurrency-security-and-failure.md)
        * ##### Chapter 2: Linux implementation
            * [2.1 Source map, module initialization, mount, and FUSE_INIT](./kernel/FUSE/en/chapter-2-implementation/01-source-map-mount-init.md)
            * [2.2 Path walking, directory operations, attributes, and references](./kernel/FUSE/en/chapter-2-implementation/02-namespace-and-metadata.md)
            * [2.3 OPEN, cached I/O, direct I/O, writeback, and RELEASE](./kernel/FUSE/en/chapter-2-implementation/03-open-read-write.md)
            * [2.4 Request allocation, queue state machine, and /dev/fuse transport](./kernel/FUSE/en/chapter-2-implementation/04-request-transport.md)
            * [2.5 Ordinary mmap and virtio-fs DAX](./kernel/FUSE/en/chapter-2-implementation/05-mmap-and-dax.md)
            * [2.6 Teardown, abort, debugging, and performance analysis](./kernel/FUSE/en/chapter-2-implementation/06-teardown-debug-performance.md)
* ### virtio
    * #### [virtio](./kernel/virtio/virtio.md)
    * #### [vhost](./kernel/virtio/vhost.md)
    * #### [vhost-user](./kernel/virtio/vhost-user.md)
* ### [dax](./kernel/dax/dax.md)
* ### vfio
    * #### [iommu](./kernel/vfio/iommu.md)
    * #### [sriov](./kernel/vfio/sriov.md)
* ### io_uring
    * #### [uringlet](./kernel/io_uring/uringlet/uringlet.md)
* ### [user && group && permission](./kernel/user_group_permission.md)
