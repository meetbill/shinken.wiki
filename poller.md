# poller

<!-- vim-markdown-toc GFM -->

* [注册的方法](#注册的方法)
* [API](#api)
    * [get_raw_stats](#get_raw_stats)

<!-- vim-markdown-toc -->
## 注册的方法

```
self.http_daemon.register(self.interface)
self.http_daemon.register(self.brok_interface)
self.http_daemon.register(self.scheduler_interface)
self.http_daemon.register(self.istats)
```
> self.interface【7个方法】
```
self.interface = IForArbiter(self)

remove_from_conf(self, sched_id)
what_i_managed(self)
wait_new_conf(self)
push_broks(self, broks)
get_external_commands(self)
got_conf(self)
push_host_names(self, sched_id, hnames)
```
> self.brok_interface【1 个方法】
```
self.brok_interface = IBroks(self)

get_broks(self, bname)
```
> self.scheduler_interface【2 个方法】
```
self.scheduler_interface = ISchedulers(self)

push_actions(self, actions, sched_id)
get_returns(self, sched_id)
```
> self.istats【1 个方法】
```
self.istats = IStats(self)

get_raw_stats(self)
```

## API
> curl http://127.0.0.1:7771/api_full |json_pp
```
{
   "push-actions" : {   ===============================================> shinken/satellite.py:ISchedulers
      "proto" : "push-actions(actions, sched_id)",
      "need_lock" : true,
      "method" : "POST",
      "doc" : "Push new actions to the scheduler (internal)",
      "encode" : "json"
   },
   "remove-from-conf" : {  ============================================> shinken/satellite.py:IForArbiter
      "proto" : "remove-from-conf(sched_id)",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Remove a scheduler connection (internal)",
      "encode" : "json"
   },
   "get-log-level" : {
      "proto" : "get-log-level()",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Get the current log level in [NOTSET, DEBUG, INFO, WARNING, ERROR, CRITICAL, UNKNOWN]",
      "encode" : "json"
   },
   "api-full" : {
      "proto" : "api-full()",
      "need_lock" : true,
      "method" : "GET",
      "encode" : "json"
   },
   "api" : {
      "proto" : "api()",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "List the api methods and their parameters",
      "encode" : "json"
   },
   "get-returns" : {    ===============================================> shinken/satellite.py:ISchedulers
      "proto" : "get-returns(sched_id)",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Get the returns of the actions (internal)",
      "encode" : "json"
   },
   "got-conf" : {       ============================================> shinken/satellite.py:IForArbiter
      "proto" : "got-conf()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Does the daemon got configuration (receiver)",
      "encode" : "json"
   },
   "push-broks" : {     ============================================> shinken/satellite.py:IForArbiter
      "proto" : "push-broks(broks)",
      "need_lock" : false,
      "method" : "POST",
      "doc" : "Push broks objects to the daemon (internal)",
      "encode" : "json"
   },
   "push-host-names" : {  ============================================> shinken/satellite.py:IForArbiter
      "proto" : "push-host-names(sched_id, hnames)",
      "need_lock" : true,
      "method" : "POST",
      "doc" : "Push hostname/scheduler links (receiver in direct routing)",
      "encode" : "json"
   },
   "set-log-level" : {
      "proto" : "set-log-level(loglevel)",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Set the current log level in [NOTSET, DEBUG, INFO, WARNING, ERROR, CRITICAL, UNKNOWN]",
      "encode" : "json"
   },
   "get-running-id" : {
      "proto" : "get-running-id()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Get the current running id of the daemon (scheduler)",
      "encode" : "json"
   },
   "get-start-time" : {
      "proto" : "get-start-time()",
      "need_lock" : true,
      "method" : "GET",
      "encode" : "json"
   },
   "get-external-commands" : {  ============================================> shinken/satellite.py:IForArbiter
      "proto" : "get-external-commands()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Get the external commands from the daemon (internal)",
      "encode" : "json"
   },
   "what-i-managed" : {   ============================================> shinken/satellite.py:IForArbiter
      "proto" : "what-i-managed()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Return the managed configuration ids (internal)",
      "encode" : "json"
   },
   "have-conf" : {
      "proto" : "have-conf()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Does the daemon got an active configuration",
      "encode" : "json"
   },
   "ping" : {
      "proto" : "ping()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Test the connection to the daemon. Returns: pong",
      "encode" : "json"
   },
   "profiling-data" : {
      "proto" : "profiling-data()",
      "need_lock" : false,
      "method" : "GET",
      "doc" : "Profiling data",
      "encode" : "json"
   },
   "wait-new-conf" : {    ============================================> shinken/satellite.py:IForArbiter
      "proto" : "wait-new-conf()",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Ask the daemon to drop its configuration and wait for a new one",
      "encode" : "json"
   },
   "get-raw-stats" : {    ============================================> shinken/satellite.py:IStats
      "proto" : "get-raw-stats()",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Get raw stats from the daemon",
      "encode" : "json"
   },
   "put-conf" : {
      "proto" : "put-conf(conf)",
      "need_lock" : true,
      "method" : "POST",
      "doc" : "Send a new configuration to the daemon (internal)",
      "encode" : "json"
   },
   "get-broks" : {    ============================================> shinken/satellite.py:IBroks
      "proto" : "get-broks(bname)",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Get broks from the daemon",
      "encode" : "json"
   }
}
```
### get_raw_stats
> curl http://127.0.0.1:7771/get_raw_stats | json_pp
```
{
   "0" : [
      {
         "queue_number" : 0,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 1,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 2,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 3,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 4,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 5,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 6,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 7,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 8,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 9,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 10,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 11,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 12,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 13,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 14,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      },
      {
         "queue_number" : 15,
         "return_queue_len" : 0,
         "queue_size" : 0,
         "module" : "fork",
         "scheduler_name" : "scheduler-master"
      }
   ]
}
```
