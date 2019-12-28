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
```
from ark.assemble.localpull_keymapping import LocalPullKeyMappingGuardian
```