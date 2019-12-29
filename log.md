## 相关日志

> 配置
```
{
    "STATE_SERVICE_HOSTS": "/tmp/pertst",
    "ARK_SERVER_PORT": "8088",
    "GUARDIAN_ID": "11111",
    "INSTANCE_ID": "22222",
    "ARK_ES_HOST": "",
    "ARK_ES_PORT": "8089"
}
```
> 启动日志
```
# are/ha.py:        self._pd.add_listener(self.state_listener) # 配置高可用，初始化时会 HAMaster.init_environment() 会用到
INFO.ARK 2019-12-28 21:41:45,776 MainProcess.MainThread@11111 persistence.py:665/add_listener# nothing to do in FilePersistence.add_listener()
# leader_election.create_instance()
DEBUG.ARK 2019-12-28 21:41:45,780 MainProcess.MainThread@11111 persistence.py:644/create_node# create node success, path:/tmp/pertst/11111/alive_clients/22222#, value:, ephemeral:True, sequence:True, makepath:True
# leader_election.choose_master()
# 成为主时会执行回调函数 self._start_scheduler_func = start_scheduler_func
INFO.ARK 2019-12-28 21:41:45,783 MainProcess.MainThread@11111 context.py:56/load_context# load context success
INFO.ARK 2019-12-28 21:41:45,787 MainProcess.MainThread@11111 context.py:139/update_lock# update context lock, True
INFO.ARK 2019-12-28 21:41:45,798 MainProcess.MainThread@11111 ha.py:92/choose_master# I am new master, scheduler
INFO.ARK 2019-12-28 21:41:45,799 MainProcess.MainThread@11111 ha.py:105/choose_master# choose master finishe
```
> echo '{"strategy": "hello"}' > event
```
INFO.ARK 2019-12-28 22:44:18,309 MainProcess.Thread-2@11111 sensor.py:153/event_dealer# get a new event from external system
INFO.ARK 2019-12-28 22:44:18,310 MainProcess.MainThread@11111 sensor.py:50/on_sensor_message# get new event:{u'strategy': u'hello'}
INFO.ARK 2019-12-28 22:44:18,311 MainProcess.MainThread@11111 sensor.py:90/get_operation_id# event operation_id:86d8768a-2980-11ea-a0eb-8c8590a6b8cd
DEBUG.ARK 2019-12-28 22:44:18,312 MainProcess.MainThread@11111 persistence.py:644/create_node# create node success, path:/tmp/pertst/11111/operations/86d8768a-2980-11ea-a0eb-8c8590a6b8cd, value:, ephemeral:False, sequence:False, makepath:False
DEBUG.ARK 2019-12-28 22:44:18,314 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/operations/86d8768a-2980-11ea-a0eb-8c8590a6b8cd
INFO.ARK 2019-12-28 22:44:18,315 MainProcess.MainThread@11111 context.py:108/save_operation# save operation_id:86d8768a-2980-11ea-a0eb-8c8590a6b8cd success
INFO.ARK 2019-12-28 22:44:18,316 MainProcess.MainThread@11111 context.py:153/create_operation# create new operation success, operation_id:86d8768a-2980-11ea-a0eb-8c8590a6b8cd
DEBUG.ARK 2019-12-28 22:44:18,317 MainProcess.MainThread@11111 framework.py:219/send# send message to message pump success, message:SENSED_MESSAGE
INFO.ARK 2019-12-28 22:44:18,318 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd decision.py:38/on_decision_message# on decision message:SENSED_MESSAGE
INFO.ARK 2019-12-28 22:44:18,319 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd decision.py:99/decision_logic# begin decision logic, message:SENSED_MESSAGE
DEBUG.ARK 2019-12-28 22:44:18,320 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd framework.py:219/send# send message to message pump success, message:DECIDED_MESSAGE
DEBUG.ARK 2019-12-28 22:44:18,321 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-28 22:44:18,322 MainProcess.MainThread@11111 context.py:128/save_context# save context success
INFO.ARK 2019-12-28 22:44:18,323 MainProcess.MainThread@11111 framework.py:442/on_persistence# context persistent success
DEBUG.ARK 2019-12-28 22:44:18,325 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-28 22:44:18,326 MainProcess.MainThread@11111 context.py:128/save_context# save context success
INFO.ARK 2019-12-28 22:44:18,326 PoolWorker-3.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd executor.py:170/message_handler# process new message
INFO.ARK 2019-12-28 22:44:18,327 MainProcess.MainThread@11111 framework.py:442/on_persistence# context persistent success
DEBUG.ARK 2019-12-28 22:44:18,329 PoolWorker-3.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd executor.py:171/message_handler# process new message,param:{'.inner_executor_key': 'say_hello', u'strategy': u'hello'}
INFO.GUARDIAN 2019-12-28 22:44:18,332 PoolWorker-3.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd main.py:25/say_hello# hello, event params:{'.inner_executor_key': 'say_hello', u'strategy': u'hello'}
INFO.ARK 2019-12-28 22:44:18,334 MainProcess.MainThread@11111 framework.py:522/on_message# execute message return:<ark.are.framework.OperationMessage object at 0x10443b4d0>
DEBUG.ARK 2019-12-28 22:44:18,335 MainProcess.MainThread@11111 framework.py:219/send# send message to message pump success, message:COMPLETE_MESSAGE
DEBUG.ARK 2019-12-28 22:44:18,337 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd persistence.py:521/delete_node# delete node success, path:/tmp/pertst/11111/operations/86d8768a-2980-11ea-a0eb-8c8590a6b8cd
INFO.ARK 2019-12-28 22:44:18,337 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd context.py:168/delete_operation# delete operation from context success, operation_id:86d8768a-2980-11ea-a0eb-8c8590a6b8cd
INFO.ARK 2019-12-28 22:44:18,339 MainProcess.MainThread@11111.86d8768a-2980-11ea-a0eb-8c8590a6b8cd decision.py:38/on_decision_message# on decision message:COMPLETE_MESSAGE
DEBUG.ARK 2019-12-28 22:44:18,340 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-28 22:44:18,341 MainProcess.MainThread@11111 context.py:128/save_context# save context success
INFO.ARK 2019-12-28 22:44:18,341 MainProcess.MainThread@11111 framework.py:442/on_persistence# context persistent success
```