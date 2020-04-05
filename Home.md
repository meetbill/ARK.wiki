自愈机器人框架（Application Remediation & Keeping，以下简称 ARK）

* [百度智能运维工程架构](https://blog.csdn.net/g2V13ah/article/details/80288286)
* [百度智能运维框架ARK系统设计理解](http://www.sreguide.com/%e7%b3%bb%e7%bb%9f%e8%ae%be%e8%ae%a1/%e7%99%be%e5%ba%a6%e6%99%ba%e8%83%bd%e8%bf%90%e7%bb%b4%e6%a1%86%e6%9e%b6ark%e7%b3%bb%e7%bb%9f%e8%ae%be%e8%ae%a1%e7%90%86%e8%a7%a3.html)

> 调研
```
Google Auxon 容量规划框架
Facebook FBAR 服务自愈框架
Netflix Winston 服务自愈框架
```
> ARK
```
                感知接口
 +-----------+----->     +-----------+
 |           |           |           |
 |  Server   |           |    ARK    |
 |           |           |           |
 +-----------+----->     +-----------+
                操作接口
```
ARK 主要的角色是高可用的决策功能

## 使用
> * [start](https://github.com/meetbill/ARK/wiki/start)
>   * [状态机例子](https://github.com/meetbill/ARK/wiki/state)
> * [日志](https://github.com/meetbill/ARK/wiki/log)
> * [常见问题及处理](https://github.com/meetbill/ARK/wiki/FAQ)
### 启动分析
> 启动后有四个进程(一个父进程，3个子进程)
```
其中一个子进程是 Simpleserver 的 web 进程
```
## 源码分析
> * [are](https://github.com/meetbill/ARK/wiki/are) (ARK Runtime Environment，ARK 运行时环境)
> * [component](https://github.com/meetbill/ARK/wiki/component)
> * [opal](https://github.com/meetbill/ARK/wiki/opal) (Operation Abstraction Layer 操作抽象层)

## 传送门
[智能体（Intelligent Agent）](https://en.wikipedia.org/wiki/Intelligent_agent)