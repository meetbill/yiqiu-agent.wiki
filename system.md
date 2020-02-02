## 系统设计

## 1 功能设计

> * [ ] 支持认证
> * [ ] 支持 hook

### 1.1 支持认证
#### 分析
> * [webhookd](https://github.com/ncarlier/webhookd) 使用 htpasswd 生成密码

### 1.2 服务标准化
将服务标准化，以达到“You build it，you run it.”的目的

#### 部署
> * 服务部署包为 tar.gz 包
> * 进行部署时，先部署 butterfly
>   * (1) butterfly 部署完成后，可以对接口发起传送 program 包（服务部署包）
>   * (2) butterfly 目录下有 program 目录，用于存放解压后的 program 部署包
>   * (3) 对 butterfly 发起部署和变更等操作

部署时需要配置端口，这个端口的配置需要获取到

#### 配置管理
对管理的服务提供配置管理功能
> * 对其发起更改配置 hook，然后对应 hook 进行执行并处理

#### 日志管理
日志切割和日志清理功能
> * 日志切割
>   * mv 日志，以及重新加载程序，释放文件句柄
> * 日志清理
>   * 清理带过期时间，并且时间是在设定保留天数前的日志

#### 守护进程
[进程管理对比](https://github.com/meetbill/monit/wiki/monit_vs_other)

> * 守护 agent
>   * [X] 使用 python 编写的守护进程进行守护 [daemon](https://github.com/meetbill/MyPythonLib/tree/master/My_lib/daemon)
>   * [ ] 使用 shell 编写的守护进程进行守护
>   * [ ] 使用 supervise(C 软件)进行守护
> * 守护 agent 管理的服务
>   * [X] 使用 [monit](https://github.com/meetbill/monit)(C 软件) 进行守护
>   * [ ] 使用 supervisord(Python 软件)进行守护

## 2 program

服务的 program 主要包括三部分：meta.yaml、config.yaml 和 hooks
```
Program                     // 程序包名称
    --meta.yaml             // 描述了关联关系、资源需求(端口)、日志切分策略
    --config.yaml           // 配置描述，包括默认值、类型和描述信息
    +--hooks                // hook目录
       --install            // 服务安装部署 hook
       --config-change      // 配置变更 hook
       --start              // 起服务 hook
       --stop               // 停服务 hook
       --upgrade            // 服务升级 hook
       --relation-change    // 关联变更 hook
       --relation-join      // 加入关联 hook
       --......             // 其他 hook
```

