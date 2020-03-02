# 本地测试
```
cd ARK
ARK_DEV_PATH=$(pwd)
export PYTHONPATH=$ARK_DEV_PATH:$PYTHONPATH
cd $ARK_DEV_PATH/demo/local_guardian/bin
python $ARK_DEV_PATH/ark/are/loader.py main.py -p local -c ../conf/ark.conf
```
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
        # 感知
        sen = LocalCallbackSensor(event_file, query_interval)
        # 决策
        dec = decision.KeyMappingDecisionMaker(mapping, from_key)
        # 执行
        exe = executor.CallbackExecutor(func_set, process_count)
        listener_list = [sen, dec, exe]
        for listener in listener_list:
            self.add_listener(listener)
```
> framework.GuardianFramework
```
class MessagePump(object):
    """
    消息泵，控制消息的生成处理流转。

    消息泵会定期取出消息，并分发给关注此类型消息的处理器，以驱动消息的处理。

    """
    _message_queue = []
    _listener_list = []
    _listener_table = {}
    _stop_tag = False

    def add_listener(self, listener):
        """
        添加一个消息处理器

        :param Listener listener: 消息处理器
        :return: 无返回
        :rtype: None
        """
        self._listener_list.append(listener)
        self._listener_table[listener] = listener.list()

    def del_listener(self, listener):
        """
        删除一个消息处理器

        :param Listener listener: 消息处理器
        :return: 无返回
        :rtype: None
        :raises ValueError: 消息处理器不存在
        """
        try:
            self._listener_list.remove(listener)
            del self._listener_table[listener]
        except ValueError as e:
            log.r(e, "del listener failed")

    def validate_listeners(self):
        """
        验证消息处理器是否符合要求。通常，我们认为一个Guardian包含的消息处理器数量应该为：
        至少一个感知器、一个决策器、一个执行器。

        :return: 无返回
        :rtype: None
        :raises ETypeMismatch: 消息处理器验证失败
        """
        sensor_count, decision_count, executor_count = 0, 0, 0
        for listener in self._listener_list:
            if isinstance(listener, BaseSensor):
                sensor_count += 1
            elif isinstance(listener, BaseDecisionMaker):
                decision_count += 1
            elif isinstance(listener, BaseExecutor):
                executor_count += 1
            else:
                raise exception.ETypeMismatch("listener type is not match")
        if sensor_count < 1 or decision_count != 1 or executor_count != 1:
            raise exception.ETypeMismatch(
                "listener must be: one decision, "
                "one executor, at least one sensor")

    def list_listener_concern(self, listener):
        """
        列出一个消息处理器关注的消息类型列表

        :param Listener listener: 要查询的消息处理器
        :return: 所有关注的消息类型列表
        :rtype: list(str)
        """
        return self._listener_table[listener]

    def put(self, message):
        """
        发送一个消息至消息泵

        :param Message message: 消息对象
        :return: 无返回
        :rtype: None
        """
        self._message_queue.append(message)

    def on_persistence(self):
        """
        数据持久化操作

        .. Note:: 该方法会在消息泵中消息发生变化时调用，如有特殊的持久化逻辑，需重写该方法

        :return:
        """
        pass

    def run_loop(self):
        """
        消息泵驱动逻辑。从消息泵中取消息并分发给关注此消息的处理器执行。
        为避免执行异常退出，消息泵捕获处理器执行的所有异常。当消息泵中无消息时，
        添加空闲消息，以驱动需要持续运行的消息处理器执行。

        :return: 无返回
        :rtype: None
        """
        while not self._stop_tag:
            if not self._message_queue:
                self._message_queue.append(IDLEMessage())
            message = self._message_queue[0]
            for listener in self._listener_list:
                if message.name not in self.list_listener_concern(listener):
                    continue
                else:
                    pass
                try:
                    if isinstance(message, OperationMessage):
                        log.Logger.setoid(message.operation_id)
                    listener.on_message(message)
                except:
                    log.f("error occurred on listener:{}".format(listener.__class__))
                finally:
                    log.Logger.clearoid()

            self._message_queue.remove(message)
            if not isinstance(message, IDLEMessage):
                self.on_persistence()


class GuardianFramework(MessagePump):
    """
    ``GuardianFramework`` 提供了面向感知、决策、执行的处理框架。

    * 感知：数据采集单元。针对状态信息或者监控数据，汇总成后续处理感兴趣的事件。感知仅关心 **实时数据** ，可存在多个感知模块。
    * 决策：带历史的数据分析单元，根据感知事件及策略，产出一系列的处理动作事件。 决策关心 **历史的事件与处理结果** ，仅能存在一个决策模块。
    * 执行：根据决策生成的处理事件执行相应的处理动作。执行关心 **具体操作的运行结果** ，执行器支持并行操作。

    感知、决策、执行三部分相互之间通过消息机制进行通讯，即输入和输出均为消息（感知部分可对接外部事件源）
    其运行逻辑如下图所示：

    .. image:: ../../../image/pump.png
    """
    _context = None
    _is_leader = False
    _run_tag = True
    __TIME_INTERVAL = 3

    def start(self, pmode):
        """
        Guardian启动函数，当Guardian获得领导权后，消息泵开始工作。

        :param str pmode: 所要使用的持久化类型，可选zookeeper或者local
        :return: 无返回
        :rtype: None
        """
        from ark.are import persistence
        if pmode == "zookeeper":
            persistence.PersistenceDriver = persistence.ZkPersistence
        else:
            persistence.PersistenceDriver = persistence.FilePersistence
        config.GuardianConfig.load_config()
        ArkServer().start()
        #------------------------------------ha choose_master
        HAMaster.init_environment()
        leader_election = HAMaster(self.obtain_leader, self.release_leader) # self.obtain_leader 和 self.release_leader 是两个回调函数
        leader_election.create_instance()
        leader_election.choose_master()
        #------------------------------------ha choose_master  end
        while self._run_tag:
            if self._is_leader:
                self.run_loop()
            else:
                time.sleep(self.__TIME_INTERVAL)
        else:
            pass

    def obtain_leader(self):
        """
        获取领导权。Guardian获得领导权后，加载运行上下文信息，并开始运行。

        :return: 无返回
        :rtype: None
        """
        self._is_leader = True
        self._stop_tag = False
        self._context = context.GuardianContext.load_context()
        MessagePump._message_queue = self._context.message_list
        self._recover_executing_message()
        self._context.update_lock(True)
        for listener in self._listener_list:
            listener.bind_pump(self)
            listener.active()

    def _recover_executing_message(self):
        for operation in self._context.operations.itervalues():
            if operation.status != "FINISH":
                operation_id = operation.operation_id
                ret = self._context.is_operation_id_in_message_list(operation_id)
                if not ret:
                    name = "DECIDED_MESSAGE"
                    params_cp = operation.operation_params
                    message = OperationMessage(name, operation_id, copy.deepcopy(params_cp))
                    log.i("recover_message operation_id:{}".format(
                        operation_id))
                    self._context.message_list.append(message)

    def release_leader(self):
        """
        释放领导权

        :return: 无返回
        :rtype: None
        """
        for listener in self._listener_list:
            listener.inactive()
        self._is_leader = False
        self._stop_tag = True
        self._context.update_lock(False)

    def on_persistence(self):
        """
        数据持久化操作

        :return: 无返回
        :rtype: None
        """
        self._context.save_context()
        log.i("context persistent success")
```