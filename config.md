# 配置
> /etc/shinken/daemons/schedulerd.ini【1个子进程】
```
[daemon]

# The daemon will chdir into the directory workdir when launched
workdir = /var/run/shinken
logdir  = /var/log/shinken

pidfile=%(workdir)s/schedulerd.pid

port=7768
#host=0.0.0.0
#user=shinken
#group=shinken
idontcareaboutsecurity=0

# To be changed, to match your real modules directory installation
#modulesdir=modules

# Set to 0 if you want to make this daemon NOT run
daemon_enabled=1


#-- SSL configuration --
use_ssl=0
# WARNING : Use full paths for certs
#ca_cert=/etc/shinken/certs/ca.pem
#server_cert=/etc/shinken/certs/server.cert
#server_key=/etc/shinken/certs/server.key
hard_ssl_name_check=0
http_backend=auto
daemon_thread_pool_size=16

#-- Local log management --
# Enabled by default to ease troubleshooting
use_local_log=1
local_log=%(logdir)s/schedulerd.log

# accepted log level values= DEBUG,INFO,WARNING,ERROR,CRITICAL
log_level=WARNING

# The path to the modules directory
modules_dir=/var/lib/shinken/modules

modules_dir=/var/lib/shinken/modules
user=shinken
group=shinken
```

> /etc/shinken/daemons/pollerd.ini【默认端口是 7771】2个子进程
```
[daemon]

#-- Global Configuration
#user=shinken         ; if not set then by default it's the current user.
#group=shinken        ; if not set then by default it's the current group.
# Set to 0 if you want to make this daemon NOT run
daemon_enabled=1

#-- Path Configuration
# The daemon will chdir into the directory workdir when launched
# paths variables values, if not absolute paths, are relative to workdir.
# using default values for following config variables value:
workdir = /var/run/shinken
logdir  = /var/log/shinken
pidfile=%(workdir)s/pollerd.pid

#-- Network configuration
# host=0.0.0.0
# port=7771
# http_backend=auto
# idontcareaboutsecurity=0

#-- SSL configuration --
use_ssl=0
# WARNING : Put full paths for certs
#ca_cert=/etc/shinken/certs/ca.pem
#server_cert=/etc/shinken/certs/server.cert
#server_key=/etc/shinken/certs/server.key
#hard_ssl_name_check=0

#-- Local log management --
# Enabled by default to ease troubleshooting
use_local_log=1
local_log=%(logdir)s/pollerd.log
# accepted log level values= DEBUG,INFO,WARNING,ERROR,CRITICAL
log_level=WARNING

# The path to the modules directory
modules_dir=/var/lib/shinken/modules

modules_dir=/var/lib/shinken/modules
user=shinken
group=shinken
```
> /etc/shinken/daemons/reactionnerd.ini  2个子进程
```
[daemon]

# The daemon will chdir into the directory workdir when launched
workdir = /var/run/shinken
logdir  = /var/log/shinken

pidfile=%(workdir)s/reactionnerd.pid

port=7769
#host=0.0.0.0
#user=shinken
#group=shinken
idontcareaboutsecurity=0

# Set to 0 if you want to make this daemon NOT run
daemon_enabled=1

#-- SSL configuration --
use_ssl=0
#ca_cert=/etc/shinken/certs/ca.pem
#server_cert=/etc/shinken/certs/server.cert
#server_key=/etc/shinken/certs/server.key
#hard_ssl_name_check=0
http_backend=auto
daemon_thread_pool_size=16

#-- Local log management --
# Enabled by default to ease troubleshooting
use_local_log=1
local_log=%(logdir)s/reactionnerd.log

# accepted log level values= DEBUG,INFO,WARNING,ERROR,CRITICAL
log_level=WARNING

# The path to the modules directory
modules_dir=/var/lib/shinken/modules

modules_dir=/var/lib/shinken/modules
user=shinken
group=shinken
```
> /etc/shinken/daemons/brokerd.ini 1个子进程
```
[daemon]

# The daemon will chdir into the directory workdir when launched
workdir = /var/run/shinken
logdir  = /var/log/shinken

pidfile=%(workdir)s/brokerd.pid

# Using default values for following config variables value:
# Paths, if not absolute paths, are relative to workdir.

#user=shinken         ; by default it's the current user
#group=shinken        ; by default it's the current group


#host=0.0.0.0
#port=7772

#idontcareaboutsecurity=0

# Set to 0 if you want to make this daemon NOT run
daemon_enabled=1

#-- SSL configuration --
use_ssl=0
#ca_cert=/etc/shinken/certs/ca.pem
#server_cert=/etc/shinken/certs/server.cert
#server_key=/etc/shinken/certs/server.key
#hard_ssl_name_check=0
http_backend=auto
daemon_thread_pool_size=16

#-- Local log management --
# Enabled by default to ease troubleshooting
use_local_log=1
local_log=%(logdir)s/brokerd.log
# Accepted log level values: DEBUG,INFO,WARNING,ERROR,CRITICAL
log_level=WARNING


#-- External modules watchdog --
# If a module got a brok queue() higher than this value, it will be
# killed and restart. Put to 0 to disable it
max_queue_size=100000

# The path to the modules directory
modules_dir=/var/lib/shinken/modules

modules_dir=/var/lib/shinken/modules
user=shinken
group=shinken
```
> /etc/shinken/daemons/receiverd.ini
```
[daemon]

# The daemon will chdir into the directory workdir when launched
workdir = /var/run/shinken
logdir  = /var/log/shinken

pidfile=%(workdir)s/receiverd.pid

port=7773
#host=0.0.0.0
#user=shinken
#group=shinken
idontcareaboutsecurity=0

# Set to 0 if you want to make this daemon NOT run
daemon_enabled=1

#-- SSL configuration --
use_ssl=0
#ca_cert=/etc/shinken/certs/ca.pem
#server_cert=/etc/shinken/certs/server.cert
#server_key=/etc/shinken/certs/server.key
#hard_ssl_name_check=0
http_backend=auto

#-- Local log management --
# Enabled by default to ease troubleshooting
use_local_log=1
local_log=%(logdir)s/receiverd.log

# accepted log level values= DEBUG,INFO,WARNING,ERROR,CRITICAL
log_level=WARNING

# The path to the modules directory
modules_dir=/var/lib/shinken/modules

modules_dir=/var/lib/shinken/modules
user=shinken
group=shinken
```