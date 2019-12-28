# 启动
> $ARK_DEV_PATH/ark/are/loader.py
```
def loader(mode):
    """
    加载执行Guardian

    .. Note:: 不捕获异常，以便可以进行错误追踪

    :param mode: 所要使用的持久化类型
    :return: 无返回
    :rtype: None
    """
    main = __import__('main')
    guardian = main.guardian_main(mode)
    guardian.start(mode)
```
loader(pmode)，其中 pmode 为
```
zookeeper
local（python $ARK_DEV_PATH/ark/are/loader.py main.py -p local -c ../conf/ark.conf）
```

loader.py 主要是为了进行启动配置的  guardian_main,guardian_main 为自定义内容
```
def guardian_main(mode):
    """

    :return:
    """
    guardian = LocalPullKeyMappingGuardian(
        "../event", {"hello": "say_hello"}, "strategy", DemoExecFuncSet())
    return guardian
```

这里就需要看下  LocalPullKeyMappingGuardian 的实现

> from ark.assemble.localpull_keymapping import LocalPullKeyMappingGuardian
```
"""
使用本地文件进行事件感知的key-mapping映射类型的Guardian
"""
from ark.are import decision
from ark.are import executor
from ark.are import framework
from ark.component.local_sensor import LocalCallbackSensor


class LocalPullKeyMappingGuardian(framework.GuardianFramework):
    """
    使用本地文件进行事件感知的key-mapping映射类型的Guardian
    """
    def __init__(self, event_file,
                 mapping, from_key, func_set,
                 process_count=1, query_interval=3):
        """
        初始化方法

        :param str event_file: 存放事件的文件路径
        :param dict mapping: 策略名和执行方法的映射
        :param str from_key: 关注的事件中的字段名
        :param BaseExecFuncSet func_set: 执行方法类
        :param int process_count: 进程数
        :param int query_interval: 查询事件的时间间隔
        """
        sen = LocalCallbackSensor(event_file, query_interval)
        dec = decision.KeyMappingDecisionMaker(mapping, from_key)
        exe = executor.CallbackExecutor(func_set, process_count)
        listener_list = [sen, dec, exe]
        for listener in listener_list:
            self.add_listener(listener)
```