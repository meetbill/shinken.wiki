# web 插件化
> 注册插件
```
[call stack]:
<frame 0>:/home/meetbill/shinken/http_daemon.py, line:349  func:                logger.debug_trace("Registering")
<frame 1>:/home/meetbill/shinken/satellite.py, line:898  func:        self.uri2 = self.http_daemon.register(self.interface)
<frame 2>:/home/meetbill/shinken/satellite.py, line:1127  func:            self.do_post_daemon_init()
<frame 3>:/home/meetbill/bin/shinken-poller, line:91  func:        daemon.main()
<frame 4>:/home/meetbill/bin/shinken-poller, line:99  func:    main()
```

> satellite.py:896:do_post_daemon_init
```
# Do this satellite (poller or reactionner) post "daemonize" init:
    # we must register our interfaces for 3 possible callers: arbiter,
    # schedulers or brokers.
    def do_post_daemon_init(self):
        # And we register them
        self.uri2 = self.http_daemon.register(self.interface)
        self.uri3 = self.http_daemon.register(self.brok_interface)
        self.uri4 = self.http_daemon.register(self.scheduler_interface)
        self.uri5 = self.http_daemon.register(self.istats)

        # self.s = Queue() # Global Master -> Slave
        # We can open the Queue for fork AFTER
        self.q_by_mod['fork'] = {}

        # Under Android, we do not have multiprocessing lib
        # so use standard Queue threads things
        # but in multiprocess, we are also using a Queue(). It's just
        # not the same
        if is_android:
            self.returns_queue = Queue()
        else:
            self.returns_queue = self.manager.Queue()

        # For multiprocess things, we should not have
        # socket timeouts.
        import socket
        socket.setdefaulttimeout(None)
```