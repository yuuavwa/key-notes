# Key Notes

关键技术点与问题记录，整理日常学习、源码阅读、部署实践和故障排查中的笔记。内容涵盖 AI 与向量数据库、Kubernetes 与容器、JuiceFS、Linux、Go 和 Rust。

## 目录

- [AI 与向量数据库](#ai-与向量数据库)
- [Kubernetes 与容器](#kubernetes-与容器)
- [JuiceFS 与分布式文件系统](#juicefs-与分布式文件系统)
- [Linux 与 ZFS](#linux-与-zfs)
- [Go 语言](#go-语言)
- [Rust 语言](#rust-语言)
- [仓库结构](#仓库结构)
- [阅读说明](#阅读说明)

## AI 与向量数据库

围绕模型推理与微调、智能体工具和 Milvus，记录环境配置、运行机制与实际问题。

| 文档 | 主要内容 |
| --- | --- |
| [AIBrix 推理实践](./AI/aibrix-notes.md) | 张量与流水线并行、KV Cache 分层缓存、Prefill/Decode 分离、NCCL/RDMA 通信、监控与压测排障 |
| [DCU 微调及推理实践](./AI/dcu-finetune.md) | 模型与数据集准备、单节点微调、Ray 与 DDP 多节点训练、平台适配脚本、微调模型验证 |
| [Ollama 使用笔记](./AI/ollama-notes.md) | Docker 镜像源、NVIDIA 驱动、模型运行与向量接口测试 |
| [CrewAI 使用笔记](./AI/crewai-notes.md) | 框架与 Studio 安装、命令行使用、Memory 与 Ollama Embedder 配置、模型接入排障 |
| [Langflow 使用笔记](./AI/langflow-notes.md) | 安装运行、SSH 隧道访问、浏览器语言引起的页面展示问题 |
| [Claude Code 使用笔记](./AI/claude-notes.md) | 安装、DeepSeek 接入、CLI 配置、VS Code 集成与常见问题 |
| [OpenClaw 配置笔记](./AI/openclaw-notes.md) | qmd 记忆后端配置、自我进化技能配置 |
| [Milvus 原理与排障](./AI/milvus-notes.md) | 数据持久化、Flush、Segment、TSO/TimeTick、高可用及集群部署问题 |
| [Milvus 编译构建](./AI/milvus-build.md) | 容器与源码构建、Go/C++ 依赖、单元测试、Mock 接口与编译排障 |

## Kubernetes 与容器

涵盖集群运维、控制器机制、网络和存储接口，以及容器镜像构建与运行问题。

| 文档 | 主要内容 |
| --- | --- |
| [Kubernetes 实践笔记](./k8s/k8s-notes.md) | CCM、RBAC、Pod 与命名空间、API 访问、PV/PVC、监控、CPU 独占及 Helm 排障 |
| [Controller 核心机制](./k8s/controller-notes.md) | Informer、Indexer、Lister、Leader Election 与 Lease 释放 |
| [CNI 网络插件](./k8s/cni-notes.md) | 插件运行方式、安装位置、规范与常见插件 |
| [CSI 存储接口](./k8s/csi-notes.md) | Stage/Publish、Attach/Mount、卷绑定、快照、Sidecar、监控与存储挂载排障 |
| [OpenEBS / Mayastor 笔记](./k8s/openebs-notes.md) | io-engine 绑核、DiskPool 配置、元数据查询与编译问题 |
| [Docker 实践笔记](./k8s/docker-notes.md) | 多架构镜像构建、GPU 与 FUSE、镜像同步、代理、存储路径及容器运行排障 |

## JuiceFS 与分布式文件系统

记录 JuiceFS 的部署调试、元数据与缓存机制、Hadoop 集成，以及关键读写路径的源码流程。

### 实践与机制

| 文档 | 主要内容 |
| --- | --- |
| [JuiceFS 实践笔记](./juicefs/juicefs-notes.md) | FUSE 挂载、文件描述符、缓存与读写问题、性能优化、MinIO/Redis 测试环境与 TiKV 操作 |
| [JuiceFS 调试](./juicefs/juicefs-debug.md) | 依赖下载与 Delve 调试配置 |
| [go-fuse 实现逻辑](./juicefs/go-fuse.md) | `/dev/fuse` 请求结构化、操作注册、参数解析与主流程 |
| [元数据接口](./juicefs/meta-interface.md) | Meta、baseMeta 与具体元数据引擎的接口关系 |
| [元数据容量测算](./juicefs/metadata-measurement.md) | 小文件基准、Redis/TiKV 元数据容量、冷热存储与后端存储规划 |
| [groupcache 分布式缓存](./juicefs/juicefs-groupcache.md) | 缓存查找、数据传递、阻塞问题与缓存验证 |
| [Hadoop SDK 集成实践](./juicefs/sdk-for-hadoop.md) | JuiceFS 接入 Hadoop、Hive 建表与写入问题排查 |

### 源码阅读

| 文档 | 主要内容 |
| --- | --- |
| [挂载流程](./juicefs/code-walkthrough/juicefs-mount.md) | Mount 与进程启动逻辑 |
| [配置热加载](./juicefs/code-walkthrough/juicefs-config.md) | 会话刷新、心跳与配置重新加载 |
| [创建文件](./juicefs/code-walkthrough/juicefs-create.md) | 文件创建调用流程 |
| [读取流程](./juicefs/code-walkthrough/juicefs-read.md) | 文件读取路径与相关调用逻辑 |
| [写入流程](./juicefs/code-walkthrough/juicefs-write.md) | 文件写入路径与相关调用逻辑 |
| [分块上传](./juicefs/code-walkthrough/juicefs-upload.md) | Chunk 与 Block 上传逻辑 |
| [元数据事务](./juicefs/code-walkthrough/juicefs-transaction.md) | 元数据事务处理流程 |
| [内存管理](./juicefs/code-walkthrough/juicefs-heap-memory.md) | 内存管理与 sync.Pool 使用 |
| [缓存预热](./juicefs/code-walkthrough/juicefs-warmup.md) | Warmup 调用流程 |
| [数据同步](./juicefs/code-walkthrough/juicefs-sync.md) | Sync 实现、同步实践与问题排查 |
| [Hadoop SDK 调用链](./juicefs/code-walkthrough/juicefs-sdk-for-hadoop.md) | Go、cgo、JNR 与 Java 之间的调用关系 |

## Linux 与 ZFS

| 文档 | 主要内容 |
| --- | --- |
| [Linux 系统笔记](./linux/linux-notes.md) | PCIe 与网卡带宽分析、硬件拓扑查询、动态库版本命名 |
| [ZFS 编译与排障](./linux/zfs-notes.md) | 指定内核编译、容器内安装、内核源码与依赖兼容问题 |

## Go 语言

| 文档 | 主要内容 |
| --- | --- |
| [Go 实践笔记](./golang/go-notes.md) | 一元拦截器、GDB 调试、单元测试、私有库依赖与代理配置排障 |
| [GMP 调度模型](./golang/gmp-scheduler-notes.md) | P 的作用、M/P 与 G/P 解绑、G 入队顺序、本地运行队列限制 |

## Rust 语言

| 文档 | 主要内容 |
| --- | --- |
| [Rust 核心概念笔记](./rust/rust-notes.md) | 所有权与借用、NLL、共享所有权、解引用、Send/Sync、Copy/Clone、无锁队列与 ABA 问题 |
| [Rust 内部可变性](./rust/rust-interior-mutability.md) | 内部可变性的用途、Cell/RefCell 区别、实践与性能对比 |

## 仓库结构

```text
.
├── AI/                       # AI 工具、推理微调与 Milvus 笔记
├── golang/                   # Go 语言与 GMP 调度
├── juicefs/                  # JuiceFS 实践与机制
│   └── code-walkthrough/     # JuiceFS 源码阅读
├── k8s/                      # Kubernetes、Docker 与 OpenEBS
├── linux/                    # Linux 与 ZFS
├── rust/                     # Rust 语言与内部可变性
├── images/                   # 各主题文档引用的截图与插图
└── README.md                 # 项目概览与文档导航
```

## 阅读说明

- 各篇笔记按主题独立组织，可通过上方索引直接查阅；源码阅读可从挂载流程开始，再按创建、读写、上传和元数据事务等路径展开。
- 文档中的命令、配置和排障结论来自具体实践环境，使用时需结合对应的软件版本、硬件和部署配置。
- 图片统一存放在 `images/` 下，并通过相对路径引用；本地阅读时请保留仓库目录结构。
