## 相关日志
## 日志文件命名规范
> 完整日志
```
guardian-all.log
```
> 用户日志
```
guardian.log
guardian.debug.log
```
> 框架日志
```
framework.debug.log
framework.info.log
```

## demo 日志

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
> 启动的进程
```
809987243  5218 77548   0  2:40PM ttys005    0:03.13 /usr/local/Cellar/python@2/2.7.14_3/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python /Users/wangbin34/test/ARK/ark/are/loader.py main.py -p local -c ../conf/ark.conf
809987243  5219  5218   0  2:40PM ttys005    0:00.02 /usr/local/Cellar/python@2/2.7.14_3/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python /Users/wangbin34/test/ARK/ark/are/loader.py main.py -p local -c ../conf/ark.conf
809987243  5220  5218   0  2:40PM ttys005    0:00.19 /usr/local/Cellar/python@2/2.7.14_3/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python /Users/wangbin34/test/ARK/ark/are/loader.py main.py -p local -c ../conf/ark.conf
809987243  5221  5218   0  2:40PM ttys005    0:00.05 /usr/local/Cellar/python@2/2.7.14_3/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python /Users/wangbin34/test/ARK/ark/are/loader.py main.py -p local -c ../conf/ark.conf
```
> echo '{"strategy": "hello"}' > event
```
INFO.ARK 2019-12-29 14:46:59,065 MainProcess.Thread-2@11111 sensor.py:153/event_dealer# get a new event from external system
>-----------------------------------------------sleep 20

INFO.ARK 2019-12-29 14:47:14,900 MainProcess.MainThread@11111 sensor.py:50/on_sensor_message# get new event:{u'strategy': u'hello'}
INFO.ARK 2019-12-29 14:47:14,902 MainProcess.MainThread@11111 sensor.py:90/get_operation_id# event operation_id:0c6079a3-2a07-11ea-9d49-8c8590a6b8cd
DEBUG.ARK 2019-12-29 14:47:14,904 MainProcess.MainThread@11111 persistence.py:644/create_node# create node success, path:/tmp/pertst/11111/operations/0c6079a3-2a07-11ea-9d49-8c8590a6b8cd, value:, ephemeral:False, sequence:False, makepath:False
DEBUG.ARK 2019-12-29 14:47:14,905 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/operations/0c6079a3-2a07-11ea-9d49-8c8590a6b8cd
INFO.ARK 2019-12-29 14:47:14,906 MainProcess.MainThread@11111 context.py:108/save_operation# save operation_id:0c6079a3-2a07-11ea-9d49-8c8590a6b8cd success
INFO.ARK 2019-12-29 14:47:14,907 MainProcess.MainThread@11111 context.py:153/create_operation# create new operation success, operation_id:0c6079a3-2a07-11ea-9d49-8c8590a6b8cd
DEBUG.ARK 2019-12-29 14:47:14,908 MainProcess.MainThread@11111 framework.py:219/send# send message to message pump success, message:SENSED_MESSAGE
>-----------------------------------------------sleep 20

INFO.ARK 2019-12-29 14:47:34,914 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd decision.py:38/on_decision_message# on decision message:SENSED_MESSAGE
INFO.ARK 2019-12-29 14:47:34,916 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd decision.py:99/decision_logic# begin decision logic, message:SENSED_MESSAGE
DEBUG.ARK 2019-12-29 14:47:34,918 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd framework.py:219/send# send message to message pump success, message:DECIDED_MESSAGE
DEBUG.ARK 2019-12-29 14:47:34,919 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-29 14:47:34,920 MainProcess.MainThread@11111 context.py:128/save_context# save context success
INFO.ARK 2019-12-29 14:47:34,921 MainProcess.MainThread@11111 framework.py:443/on_persistence# context persistent success
>-----------------------------------------------sleep 20

DEBUG.ARK 2019-12-29 14:47:54,925 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-29 14:47:54,926 PoolWorker-3.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd executor.py:170/message_handler# process new message
INFO.ARK 2019-12-29 14:47:54,931 MainProcess.MainThread@11111 context.py:128/save_context# save context success
DEBUG.ARK 2019-12-29 14:47:54,931 PoolWorker-3.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd executor.py:171/message_handler# process new message,param:{'.inner_executor_key': 'say_hello', u'strategy': u'hello'}
INFO.ARK 2019-12-29 14:47:54,932 MainProcess.MainThread@11111 framework.py:443/on_persistence# context persistent success
INFO.GUARDIAN 2019-12-29 14:47:54,933 PoolWorker-3.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd main.py:25/say_hello# hello, event params:{'.inner_executor_key': 'say_hello', u'strategy': u'hello'}
>-----------------------------------------------sleep 20

INFO.ARK 2019-12-29 14:48:14,938 MainProcess.MainThread@11111 framework.py:523/on_message# execute message return:<ark.are.framework.OperationMessage object at 0x106362890>
DEBUG.ARK 2019-12-29 14:48:14,940 MainProcess.MainThread@11111 framework.py:219/send# send message to message pump success, message:COMPLETE_MESSAGE
>-----------------------------------------------sleep 20

DEBUG.ARK 2019-12-29 14:48:34,945 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd persistence.py:521/delete_node# delete node success, path:/tmp/pertst/11111/operations/0c6079a3-2a07-11ea-9d49-8c8590a6b8cd
INFO.ARK 2019-12-29 14:48:34,946 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd context.py:168/delete_operation# delete operation from context success, operation_id:0c6079a3-2a07-11ea-9d49-8c8590a6b8cd
INFO.ARK 2019-12-29 14:48:34,947 MainProcess.MainThread@11111.0c6079a3-2a07-11ea-9d49-8c8590a6b8cd decision.py:38/on_decision_message# on decision message:COMPLETE_MESSAGE
DEBUG.ARK 2019-12-29 14:48:34,948 MainProcess.MainThread@11111 persistence.py:510/save_data# save data success, path:/tmp/pertst/11111/context
INFO.ARK 2019-12-29 14:48:34,949 MainProcess.MainThread@11111 context.py:128/save_context# save context success
INFO.ARK 2019-12-29 14:48:34,950 MainProcess.MainThread@11111 framework.py:443/on_persistence# context persistent success
```