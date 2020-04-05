## 1.ARE
ARE（ARK Runtime Environment，ARK运行时环境），提供支持 User code 和 OPAL 的通用组件，包括一些公用的函数库与工具，具体有：

> * 通用的日志模块
> * 通用的锁服务，可以实现可用度等逻辑
> * 并发执行远程或本地任务模块

基于ARE提供的函数与工具，用户可在ARK框架基础上封装自己的逻辑，完成特定运维需求的机器人开发。

## Listener
```
消息处理器基类，包含对消息的注册、处理等功能
是 "GuardianFramework" 消息驱动模型中消息处理的主体部分。感知器、决策器、执行器都是该类的子类。
```
[实例属性和类属性](https://www.liaoxuefeng.com/wiki/1016959663602400/1017594591051072)
> _concerned_message_list
```
_concerned_message_list 在基类中是类属性，在子类中初始化为实例属性
_concerned_message_list 是个 list ，记录着该 Listener 关注的消息类型列表
```