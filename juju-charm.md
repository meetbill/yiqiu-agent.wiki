# 1 什么是 Juju?
Juju 是 Canonical 公司提供的服务编排工具。它是Ubuntu云套件的一部分，与Ubuntu 服务器、OpenStack、用于裸机配置的MAAS 、以及 用于系统管理和监控的Landscape 一起组成 Ubuntu 云套件。OSP 也是基于 Juju 的概念实现。

# 2 什么是服务编排？
这个名词有几种不同的定义，但我们认为服务编排是要具备这些能力，快速、轻松地部署和管理服务（无论它是一个类似 OpenStack的云计算基础设施，或如Hadoop的一个工作负载） ，建立它们之间的关系，并快速适应需求变化，一切都无需中断你的云环境。关于服务的详细内容，包括配置、依赖关系等被封装在名为“Charm”的服务定义文件。所有你必须做的是调用一个可用的Charm（或者编写一个自己的） ，然后相应的服务将在几秒中之内被部署。

# 3 Charm 是使用什么语言编写的？
```
Charm 也就是 Osp 的 program
```
通常使用bash脚本、 Perl 、PHP或Python等语言编写Charm，但实际上可以使用运行在 Ubuntu 上的任何语言 。

# 4 目前都有哪些 Charm 可用？
数百个常用的开源应用程序都有可用的 Charm，例如MySQL、MongoDB等。

https://charmhub.io/
# 5 Charm 框架
https://github.com/canonical/operator
# 6 Charm 历史
https://documentation.ubuntu.com/juju/3.6/explanation/charming-history/
该文档围绕 Juju 生态中核心组件“Charm（运维脚本包）”的开发框架演进展开，梳理了自 2009 年 Juju 诞生以来 Charm 开发体系的迭代历程、核心特性及不变原则，核心总结如下：

## 6.1 背景
1. **Juju 核心目标**：2009 年由 Mark Shuttleworth 等人提出，初衷是简化应用及配套服务的部署、配置与集成，支持图形化/非图形化建模复杂部署场景。
2. **Charm 核心特性（始终未变）**：
   - 语言无关性：可使用任意语言编写，社区最终沉淀 Python 为首选（因生态成熟、适配自动化场景）；
   - 核心逻辑不变：Juju 运维工作负载的底层思路与 2009 年一致，仅新增了 Kubernetes 等更多计算平台支持。

## 6.2 Charm 开发框架的三阶段演进
| 时间阶段       | 框架名称               | 核心定位与创新点                                                                 |
|----------------|------------------------|----------------------------------------------------------------------------------|
| 2014 年        | 服务框架（Services Framework） | 源于 charmhelpers 库，首次推动 Charm 事件处理与结构标准化，迈向声明式运维的初步探索，提升 Charm 生态一致性。 |
| 2015 年        | 响应式框架（Reactive Framework） | 基于响应式编程，沿用“钩子上下文”（hook contexts），采用事件驱动模式简化开发；新增“分层（layers）”概念，支持代码复用与组合。 |
| 2019 年-至今   | 操作器框架（Ops Framework）    | 最新且推荐使用的框架，初始聚焦 Kubernetes 场景，后扩展至多云/多底层平台；<br>核心创新：事件驱动+观察者模式、引入“Charm 库”（共享复用优质代码）；<br>配套工具：新增 `charmcraft`，支持快速创建模板化 Charm、发布至 Charmhub（开源操作器仓库）。 |

## 6.3 关键结论
1. **演进核心方向**：从早期的“标准化结构”到“事件驱动+复用”，再到“跨平台统一+生态化工具链”，逐步降低 Charm 开发门槛、提升复用性与适配性；
2. **兼容性保障**：基于旧框架（服务框架、响应式框架）开发的 Charm 仍可正常运行，新框架不强制迁移；
3. **当前推荐方案**：优先使用 `Ops Framework + Charmcraft` 组合开发新 Charm，是官方指定的标准方案。
# 7 Juju 后端的元数据库
## 7.1 MongoDB 数据库（Juju 2.x 及更早版本）：
Juju 控制器内部运行一个 MongoDB 实例，所有模型的状态和元数据都持久化在此数据库中。
## 7.2 Dqlite 数据库（从 Juju 3.0 开始默认使用）：
Juju 3.0+ 默认使用基于 Raft 协议的分布式 SQLite（即 Dqlite）作为其状态存储后端。
元数据（包括 charm 信息、应用拓扑、配置、状态等）都保存在控制器节点上的 Dqlite 数据库中。
从4.0+ 开始将会完全去掉 MongoDB
# 8 代码分析
```
juju 2.9&3.6 均为长期维护版本，使用2.9 的代码分析下内部存储的元数据
```
https://github.com/juju/juju/tree/increment-to-2.9.54 

## 8.1 `domain/[模块]/state/`
Juju 采用“领域驱动设计（DDD）”重构后，将不同业务维度的数据模型/状态管理逻辑，拆分到 `domain` 下的对应子模块中，每个子模块的 `state/` 目录就是该领域的数据模型核心，包含：
- `types.go`：该领域核心数据结构（模型字段、枚举、常量）的定义（最核心的“数据模型”文件）；
- `state.go`：该领域数据模型的持久化、查询、更新等操作逻辑；
- 其他 `.go` 文件：该领域模型的扩展功能（如 watcher、migration、测试文件等）。

## 8.2 各核心业务领域的数据模型位置
| 核心模型 | 位置（数据模型+操作）| 核心文件 |
|----------------------|---------------------------------------------|-----------------------|
| Model（模型）| `juju/domain/model/state/`                  | `types.go`/`state.go` |
| Controller（控制器） | `juju/domain/controller/state/`             | `types.go`/`state.go` |
| Application（应用）| `juju/domain/application/state/`           | `types.go`/`state.go` |
| Unit（单元）| `juju/domain/unitstate/state/`              | `types.go`/`state.go` |
| Machine（机器）| `juju/domain/machine/state/`                | `types.go`/`state.go` |
| Relation（关系）| `juju/domain/relation/state/`               | `types.go`/`state.go` |
| Storage（存储）| `juju/domain/storage/state/`                | `types.go`/`state.go` |
| Network（网络）| `juju/domain/network/state/`                | `types.go`/`state.go` |

## 8.3 快速定位数据模型的关键规则
1. **所有领域的核心数据结构都在 `types.go`**：  
   比如要找“应用模型”的字段定义，直接看 `juju/domain/application/state/types.go`；要找“机器模型”的定义，看 `juju/domain/machine/state/types.go`。
2. **数据模型的操作逻辑在 `state.go`**：  
   `state.go` 中封装了对应模型的 CRUD（创建/查询/更新/删除）、持久化（对接数据库）、事件监听等逻辑，是模型“行为”的实现。
3. **通用/顶层模型拆分到专属 domain**：  
   - 模型配置：`juju/domain/modelconfig/state/`  
   - 控制器配置：`juju/domain/controllerconfig/state/`  
   - 跨模型关系：`juju/domain/crossmodelrelation/state/`  
## 8.4 一级目录说明
* 领域拆分：domain/[业务域] 是核心，每个业务域下的 types.go 定义该域的核心数据模型（如 UnitEndpointPortRange），依赖 core/ 的通用抽象；
* 分层解耦：core/ 定义抽象接口，domain/ 实现业务逻辑，api//apiserver/ 对外暴露能力，internal/ 封装底层细节；
* 通用化抽象：如 core/network/PortRange 是全项目通用的端口范围抽象，domain/port 基于此封装 “单元 - 端点 - 端口” 的业务逻辑。
```
外部调用方（CLI/第三方工具）
    ↓（发起 HTTP/RPC 请求）
juju/api/ （API 客户端：封装请求、处理认证、建立连接）
    ↓（转发请求到 API 服务器）
juju/apiserver/ （API 服务器：路由、鉴权）
    ↓（调用领域层逻辑）
juju/domain/controller/service/ （控制器 Service：执行业务逻辑）
    ↓（操作状态层）
juju/domain/controller/state/ （控制器 State：持久化状态）
    ↓（返回结果）
反向流程：Service → apiserver → api → 调用方
```




