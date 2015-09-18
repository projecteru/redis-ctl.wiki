执行集群任务的时候会使用 MySQL 锁, 防止一个任务被许多个 daemon 进程同时执行.

当 daemon 进程意外终止时, 此锁可能不会正常释放, 这时需要

* 确认终止所有其他的 daemon (然而, 推荐一个时间只有一个 daemon 进程运行)
* 执行 `python release_task_lock.py`
