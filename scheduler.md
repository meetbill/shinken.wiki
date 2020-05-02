## scheduler
## 启动
> 循环
```
# Main loop for nearly all daemon
# the scheduler is not managed by it :'(
def do_mainloop(self):
    while True:
        self.do_loop_turn()
        # If ask us to dump memory, do it
        if self.need_dump_memory:
            self.dump_memory()
            self.need_dump_memory = False
        if self.need_objects_dump:
            logger.debug('Dumping objects')
            self.need_objects_dump = False
        # Maybe we ask us to die, if so, do it :)
        if self.interrupted:
            break
```
> do_loop_turn
```
def do_loop_turn(self):
    # Ok, now the conf
    self.wait_for_initial_conf()
    if not self.new_conf:
        return
    logger.info("New configuration received")
    self.setup_new_conf()
    logger.info("New configuration loaded")
    self.sched.run()
    if self.new_conf and self.graceful_enabled:
        self.switch_process()
```
## 功能
```
此程序负责：

分发检查（Check）给 Poller、分发动作（Action）给 Reactionner。它自己不会执行检查或动作
处理检查结果队列（Check result queue）、分析结果，根据结果可能将动作请求纳入队列

和 Scheduler 相关的模块包括：
用于状态保持的模块：pickle、nagios、memcache、redis、MongoDB
```
> main(shinken/daemons/schedulerdaemon.py:main)
```
def main(self):
    try:
        self.load_config_file()       -----------------  （shinken/daemon.py）
        # Setting log level
        logger.setLevel(self.log_level)
        # Force the debug level if the daemon is said to start with such level
        if self.debug:
            logger.setLevel('DEBUG')

        self.look_for_early_exit()    ------------------  （shinken/daemon.py）
        self.do_daemon_init_and_start()-----------------  （shinken/daemon.py）
        self.load_modules_manager()
        self.http_daemon.register(self.interface)  -----   (注册接口)
        self.http_daemon.register(self.istats)

        # self.inject = Injector(self.sched)
        # self.http_daemon.register(self.inject)

        self.http_daemon.unregister(self.interface)
        self.uri = self.http_daemon.uri
        logger.info("[scheduler] General interface is at: %s", self.uri)
        self.do_mainloop()
    except Exception, exp:
        self.print_unrecoverable(traceback.format_exc())
        raise

```

> 启动
```
[1588049920] INFO: [Shinken] Trying to initialize additional groups for the daemon
[1588049920] WARNING: [Shinken] Cannot call the additional groups setting with initgroups (Operation not permitted)
[1588049920] INFO: [Shinken] Stale pidfile exists at invalid literal for int() with base 10: '' (./data/schedulerd.pid). Reusing it.
[1588049920] INFO: [Shinken] Opening HTTP socket at http://0.0.0.0:7768
[1588049920] INFO: [Shinken] Initializing a wsgiref backend with 16 threads
[1588049920] INFO: [Shinken] Using the local log file './data/log/schedulerd.log'
[1588049922] INFO: [Shinken] Printing stored debug messages prior to our daemonization
[1588049922] INFO: [Shinken] Successfully changed to workdir: /home/users/wangbin34/test/shinken-2.4.3/data
[1588049922] INFO: [Shinken] Opening pid file: /home/users/wangbin34/test/shinken-2.4.3/data/schedulerd.pid
[1588049922] INFO: [Shinken] Redirecting stdout and stderr as necessary..
[1588049922] INFO: [Shinken] We are now fully daemonized :) pid=6570
[1588049922] INFO: [Shinken] Starting HTTP daemon
[1588049922] INFO: [Shinken] Modules directory: ./data/lib/modules
[1588049922] INFO: [Shinken] Using a 16 http pool size
[1588049922] INFO: [Shinken] Modules directory: ./data/lib/modules
[1588049922] INFO: [Shinken] [scheduler] General interface is at: http://0.0.0.0:7768
[1588049922] INFO: [Shinken] Waiting for initial configuration
[1588049946] INFO: [Shinken] New configuration received
[1588049946] INFO: [Shinken] I correctly loaded the modules: []
[1588049946] INFO: [Shinken] Loading configuration.
[1588049946] INFO: [Shinken] New configuration loaded
[1588049946] INFO: [Shinken] [scheduler-master] First scheduling launched
[1588049946] INFO: [Shinken] [scheduler-master] First scheduling done
```