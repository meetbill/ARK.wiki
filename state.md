# 状态机使用
> guardian
```
#!/usr/bin/python
# coding=utf8

import os
import sys
sys.path.append(os.path.abspath(os.path.dirname(__file__) + '/' + '../lib/'))
from ark.assemble.localpull_statemachine import LocalPullStateMachineGuardian
from ark.are.executor import BaseExecFuncSet
from ark.are import log
from ark.are import graph
import time


class State1(graph.State):
    """
	状态机的第一个阶段，该阶段执行完成之后，接着返回的下一待执行阶段，本例中返回"state2"
    """
    def process(self, session, current_node, nodes_process):
        """

        :param session:
        :param current_node:
        :param nodes_process:
        :return:
        """
        log.info("state1 process---------------")
        time.sleep(2)
        #print "state1 process---------------"
        return "state2"


class State2(graph.State):
    """
	状态机的第二个阶段，该阶段执行完之后，返回"ARK_NODE_END"，表示执行完成
    """
    def process(self, session, current_node, nodes_process):
        """

        :param session:
        :param current_node:
        :param nodes_process:
        :return:
        """
        log.info("state2 process-----------")
        time.sleep(2)
        #print "state2 process---------------"
        return "ARK_NODE_END"


def guardian_main(mode):
    """

    :return:
    """
    nodes = [State1("state1"), State2("state2")]
    ls = LocalPullStateMachineGuardian('../event', nodes)
    return ls
```
> 启动顺序
```
1 初始化 Guardian
用户 Guardian
-----------------------------
sen = LocalCallbackSensor(event_file, query_interval)
dec = decision.StateMachineDecisionMaker()
exe = executor.StateMachineExecutor(nodes, process_count)
listener_list = [sen, dec, exe]
for listener in listener_list:
    self.add_listener(listener)
-----------------------------
framework.py:234 add_listener

2 启动 Guardian，framework.py:364 start (GuardianFramework)
>>> 加载配置: config.GuardianConfig.load_config()
>>> 启动 report web 服务: ArkServer().start()【读取的 ES 中数据，需要改造】
>>> 初始化 Guardian 运行环境: HAMaster.init_environment()
>>>>>>创建 Guardian 在持久化文件，上下文路径(context),(alive_clients),(operations)
>>> 选主
>>>>>> leader_election = HAMaster(self.obtain_leader, self.release_leader)
>>>>>> leader_election.create_instance() 创建临时有序节点
>>>>>> leader_election.choose_master() 选主成功后会回调 self.obtain_leader

3 进入循环: run_loop
>>> 当消息泵中无消息时,添加空闲消息到 self._message_queue(_message_queue 是个列表)
>>> 读取消息：message = self._message_queue[0]
>>> 循环 self._listener_list，并执行 listener.on_message(message)
-----------------------------------
if not self._message_queue:
    self._message_queue.append(IDLEMessage())
message = self._message_queue[0]
for listener in self._listener_list:
    # self.list_listener_concern(listener) 用于获取消息处理器关注的消息类型列表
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
-----------------------------------
```
> 启动 log
```
# framework.py:377 config.GuardianConfig.load_config() ==> config.py:86 cls.load_remote_env()
CRITICAL.ARK 2020-04-05 07:56:44,642 MainProcess.MainThread@migrate persistence.py:460/_run_catch# Node not exist:/home/users/meetbill/test/ARK/demo/local_guardian_state/pertst/migrate/config
Traceback (most recent call last):
  File "/home/users/meetbill/test/ARK/ark/are/persistence.py", line 457, in _run_catch
    raise exception.EPNoNodeError()
EPNoNodeError

# 初始化 ha 实例 leader_election = HAMaster(self.obtain_leader, self.release_leader) 
## self._pd.add_listener(self.state_listener)
INFO.ARK 2020-04-05 07:56:44,657 MainProcess.MainThread@migrate persistence.py:665/add_listener# nothing to do in FilePersistence.add_listener()

# 创建临时有序节点
## leader_election.create_instance()
DEBUG.ARK 2020-04-05 07:56:44,670 MainProcess.MainThread@migrate persistence.py:644/create_node# create node success, path:/home/users/meetbill/test/ARK/demo/local_guardian_state/pertst/migrate/alive_clients/1001#, value:, ephemeral:True, sequence:True, makepath:True

# 选主
## 选主后进行回调 self.obtain_leader
INFO.ARK 2020-04-05 07:56:44,680 MainProcess.MainThread@migrate context.py:56/load_context# load context success
INFO.ARK 2020-04-05 07:56:44,694 MainProcess.MainThread@migrate context.py:139/update_lock# update context lock, True
INFO.ARK 2020-04-05 07:56:44,712 MainProcess.MainThread@migrate ha.py:92/choose_master# I am new master, scheduler
INFO.ARK 2020-04-05 07:56:44,720 MainProcess.MainThread@migrate ha.py:105/choose_master# choose master finished
```
## Listener 关注的消息
> 代码
```
if not self._message_queue:
    self._message_queue.append(IDLEMessage())
message = self._message_queue[0]
# 输出 message name
print "==========================>", message.name
for listener in self._listener_list:
    # 输出 listener 及其关注的消息类型列表
    print listener, self.list_listener_concern(listener)
    if message.name not in self.list_listener_concern(listener):
        continue
    else:
        pass
    # 输出 message name
    print "-----------", message.name
...
```
> 输出
```
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> SENSED_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
----------- SENSED_MESSAGE
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
==========================> DECIDED_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- DECIDED_MESSAGE
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> STATE_COMPLETE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> STATE_COMPLETE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> STATE_COMPLETE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
==========================> COMPLETE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
----------- COMPLETE_MESSAGE
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
==========================> IDLE_MESSAGE
<ark.component.local_sensor.LocalCallbackSensor object at 0x7f235e6eef90> ['IDLE_MESSAGE']
----------- IDLE_MESSAGE
<ark.are.decision.StateMachineDecisionMaker object at 0x7f235e6f3090> ['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
<ark.are.executor.StateMachineExecutor object at 0x7f235e6f3150> ['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
----------- IDLE_MESSAGE
```
### 各 listener 关注的消息类型
> sensor 感知
```
 ['IDLE_MESSAGE']
```
> decision 决策
```
['SENSED_MESSAGE', 'COMPLETE_MESSAGE']
```
> executor 执行
```
['IDLE_MESSAGE', 'DECIDED_MESSAGE', 'CONTROL_MESSAGE']
```