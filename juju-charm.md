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


