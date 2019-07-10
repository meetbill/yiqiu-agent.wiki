## 需求分析
<!-- vim-markdown-toc GFM -->

* [1 背景和目的](#1-背景和目的)
    * [1.1 yiqiu-agent 要解决的问题](#11-yiqiu-agent-要解决的问题)
        * [应用类型和架构不同](#应用类型和架构不同)
        * [应用组件代码打包不同](#应用组件代码打包不同)
        * [目标部署环境不同](#目标部署环境不同)
        * [部署过程要求不同](#部署过程要求不同)
        * [其他](#其他)
* [2 yiqiu-agent 设计原理和思想](#2-yiqiu-agent-设计原理和思想)
    * [2.1 针对 SOA 设计，灵活通用，局部独立部署](#21-针对-soa-设计灵活通用局部独立部署)
    * [2.2 应用代码与部署脚本是一体的](#22-应用代码与部署脚本是一体的)
    * [2.3 基于事件的流程](#23-基于事件的流程)
        * [部署流程](#部署流程)
        * [升级流程](#升级流程)
    * [2.4 对外开放 API](#24-对外开放-api)
* [其他相关项目](#其他相关项目)

<!-- vim-markdown-toc -->

## 1 背景和目的
### 1.1 yiqiu-agent 要解决的问题

yiqiu-agent 要解决的问题和 AWS CodeDeploy 类似,在基于 AWS CodeDeploy 之上，yiqiu-agent 还需要管理服务的升级，以及配置变更，日志管理

#### 应用类型和架构不同

> * 规模不同（小型应用，大规模分布式应用等）；
> * 架构不同（简单的，复杂的，各个业务领域的，Web 应用，平台系统等）。

#### 应用组件代码打包不同

> * 应用系统代码打包范围不同（如所有组件都打在一起或分开打包)；
> * 应用 Build 库不同（S3，Nexus，Git, SFTP 等)；
> * 应用代码结构不同 (Java，C++，Python，Ruby 等)。

#### 目标部署环境不同

> * 部署的基础资源环境不同（AWS，Azure，物理机等)；
> * 用途类型不同（开发，测试，试运行，产品，演示)；
> * 节点规模不同（几个，几十，几百，几千)；
> * 地域范围不同（单一地区，跨地区，跨国)；
> * 操作系统及运行环境不同（Ubuntu，CentOS，库包等)；
> * 遗留系统兼容要求不同（可以导入主机，需要新创建)。

#### 部署过程要求不同

> * 各组件部署的频率不同（不同组件同一个阶段中不同，一个组件不同阶段不同)；
> * 部署工作流节奏不同（不同类型组件同时部署，按顺序，一个组件分批部署)；
> * 服务允许中断时间 SLA 要求不同（可以中断几秒，几分钟，几小时，不能中断)；
> * 部署花费时间要求不同（几秒，几分钟，几小时)；
> * 能部署的人的范围不同（只有某些人有能力部署，所有人都能够部署)；
> * 部署的权限要求（只有某些人有权限，不做限制)；
> * 部署过程的可视化；
> * 部署后的验证。

#### 其他

> * 配置管理
> * 日志管理
>   * 切割日志和清理日志

## 2 yiqiu-agent 设计原理和思想
### 2.1 针对 SOA 设计，灵活通用，局部独立部署

将大系统分解为多个 SOA 服务，通过部署分解后的 SOA 服务来处理整个系统的部署。

相当于把整个系统部署分成多个局部部署，分而治之，这就是微服务、SOA 的理念在部署环节的体现。

### 2.2 应用代码与部署脚本是一体的

传统应用代码和部署脚本是分离的

将应用代码与部署脚本一体化，简化了代码和部署脚本的管理，避免代码版本与部署脚本版本需要对应的问题。

### 2.3 基于事件的流程

#### 部署流程

![snap](https://github.com/meetbill/yiqiu-agent/blob/master/images/deploy_flow.png)

在接口定义中，定义多个部署文件拷贝源目标部署映射 (files -> source-> destination)
    
部署中各个步骤及步骤之间的执行顺序 (ApplicationStop -> BeforeInstall -> Install -> AfterInstall -> ApplicationStart -> ValidateService)
    
各个步骤要执行的脚本，执行超时时间和执行用户

#### 升级流程

### 2.4 对外开放 API

方便集成

## 其他相关项目
> * https://github.com/ncarlier/webhookd
> * https://github.com/adnanh/webhook
> * aws-codedeploy: https://github.com/aws/aws-codedeploy-agent
> * 类 aws-codedeploy: https://github.com/meanstrong/deploy4s
> * [剖析 AWS CodeDeploy](https://infoq.cn/article/analysis-of-aws-codedeploy)
>    * [构建独立部署系统，从部署规范开始](http://blog.fit2cloud.com/2016/04/16/deployment-standard.html)

