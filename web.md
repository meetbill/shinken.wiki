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