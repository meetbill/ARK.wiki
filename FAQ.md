## 常见问题处理

## python issue 3770
> 问题
```python
Traceback (most recent call last):
  File "/home/work/meetbill/ARK/ark/are/loader.py", line 69, in <module>
    loader(pmode) # 加载 guardian 文件
  File "/home/work/meetbill/ARK/ark/are/loader.py", line 36, in loader
    guardian.start(mode) # 启动 guardian
  File "/home/work/meetbill/ARK/ark/are/framework.py", line 382, in start
    leader_election.choose_master() # 选主
  File "/home/work/meetbill/ARK/ark/are/ha.py", line 90, in choose_master
    self._start_scheduler_func() # 如果是主，则执行回调程序 obtain_leader，此程序会加载运行上下文信息，并使各 listener 生效
  File "/home/work/meetbill/ARK/ark/are/framework.py", line 406, in obtain_leader
    listener.active() # 使各 listener 生效 
  File "/home/work/meetbill/ARK/ark/are/executor.py", line 107, in active
    self._process_pool = multiprocessing.Pool(processes=self._process_count) # 生效执行器（执行器可使用多进程，默认进程为1）
  File "/home/work/.jumbo/lib/python2.7/multiprocessing/__init__.py", line 232, in Pool
    return Pool(processes, initializer, initargs, maxtasksperchild) # 以下都是 multiprocessing 的函数了，/dev/shm 未挂载或权限不足，会触发 3770 异常
  File "/home/work/.jumbo/lib/python2.7/multiprocessing/pool.py", line 115, in __init__
    self._setup_queues()
  File "/home/work/.jumbo/lib/python2.7/multiprocessing/pool.py", line 209, in _setup_queues
    from .queues import SimpleQueue
  File "/home/work/.jumbo/lib/python2.7/multiprocessing/queues.py", line 48, in <module>
    from multiprocessing.synchronize import Lock, BoundedSemaphore, Semaphore, Condition
  File "/home/work/.jumbo/lib/python2.7/multiprocessing/synchronize.py", line 59, in <module>
    " function, see issue 3770.")
ImportError: This platform lacks a functioning sem_open implementation, therefore, the required synchronization primitives needed will not function, see issue 3770.
```
> 问题分析
```
这个是因为机器上的 /dev/shm 未挂载或权限不足, 而 Linux 下 sem_open 是需要往 /dev/shm 下写入内容的.

执行器中中的部分，使用的多进程逻辑
File "/home/work/meetbill/ARK/ark/are/executor.py", line 107, in active
  self._process_pool = multiprocessing.Pool(processes=self._process_count)

```
> 问题解决
```
解决方法（1~3需要 root 权限）:
1、修改/etc/fstab 增加：tmpfs /dev/shm tmpfs defaults 0 0
2、mount /dev/shm
3、chmod 777 /dev/shm
4、直接使用jumbo强制重装Python（不影响已安装的 python库）。运行 jumbo install -f python。
```