# 状态机使用

```
CRITICAL.ARK 2020-04-05 07:56:44,642 MainProcess.MainThread@migrate persistence.py:460/_run_catch# Node not exist:/home/users/meetbill/test/ARK/demo/local_guardian_state/pertst/migrate/config
Traceback (most recent call last):
  File "/home/users/meetbill/test/ARK/ark/are/persistence.py", line 457, in _run_catch
    raise exception.EPNoNodeError()
EPNoNodeError
INFO.ARK 2020-04-05 07:56:44,657 MainProcess.MainThread@migrate persistence.py:665/add_listener# nothing to do in FilePersistence.add_listener()
DEBUG.ARK 2020-04-05 07:56:44,670 MainProcess.MainThread@migrate persistence.py:644/create_node# create node success, path:/home/users/meetbill/test/ARK/demo/local_guardian_state/pertst/migrate/alive_clients/1001#, value:, ephemeral:True, sequence:True, makepath:True
INFO.ARK 2020-04-05 07:56:44,680 MainProcess.MainThread@migrate context.py:56/load_context# load context success
INFO.ARK 2020-04-05 07:56:44,694 MainProcess.MainThread@migrate context.py:139/update_lock# update context lock, True
INFO.ARK 2020-04-05 07:56:44,712 MainProcess.MainThread@migrate ha.py:92/choose_master# I am new master, scheduler
INFO.ARK 2020-04-05 07:56:44,720 MainProcess.MainThread@migrate ha.py:105/choose_master# choose master finished
```