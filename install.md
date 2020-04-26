> 下载
```
wget  https://github.com/meetbill/shinken/archive/2.4.3.tar.gz
```
> 部署
```
tar -zxvf 2.4.3.tar.gz
cd shinken-2.4.3/
```
> python setup.py install
```
('updating path in %s', 'build/shinken.cfg')
running install
running bdist_egg
running egg_info
creating Shinken.egg-info
writing requirements to Shinken.egg-info/requires.txt
writing Shinken.egg-info/PKG-INFO
writing top-level names to Shinken.egg-info/top_level.txt
writing dependency_links to Shinken.egg-info/dependency_links.txt
writing manifest file 'Shinken.egg-info/SOURCES.txt'
reading manifest file 'Shinken.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
warning: no files found matching '.bat' under directory 'windows'
warning: no files found matching '.reg' under directory 'windows'
warning: no files found matching 'test'
warning: no previously-included files matching '.git' found anywhere in distribution
warning: no previously-included files matching '*.pyc' found anywhere in distribution
warning: no previously-included files matching '*.pyo' found anywhere in distribution
warning: no previously-included files matching '.debug' found anywhere in distribution
warning: no previously-included files matching '.pid' found anywhere in distribution
warning: no previously-included files matching '.exe' found anywhere in distribution
warning: no previously-included files matching '*~' found anywhere in distribution
warning: no files found matching 'var/void_for_git'
writing manifest file 'Shinken.egg-info/SOURCES.txt'
installing library code to build/bdist.linux-x86_64/egg
running install_lib
running build_py
creating build/lib
creating build/lib/modules
copying modules/__init__.py -> build/lib/modules
creating build/lib/shinken
copying shinken/scheduler.py -> build/lib/shinken
copying shinken/satellitelink.py -> build/lib/shinken
copying shinken/receiverlink.py -> build/lib/shinken
copying shinken/commandcall.py -> build/lib/shinken
copying shinken/stats.py -> build/lib/shinken
copying shinken/action.py -> build/lib/shinken
copying shinken/daterange.py -> build/lib/shinken
copying shinken/profilermgr.py -> build/lib/shinken
copying shinken/db_oracle.py -> build/lib/shinken
copying shinken/external_command.py -> build/lib/shinken
copying shinken/macroresolver.py -> build/lib/shinken
copying shinken/db_mysql.py -> build/lib/shinken
copying shinken/complexexpression.py -> build/lib/shinken
copying shinken/dispatcher.py -> build/lib/shinken
copying shinken/pollerlink.py -> build/lib/shinken
copying shinken/basemodule.py -> build/lib/shinken
copying shinken/brokerlink.py -> build/lib/shinken
copying shinken/http_client.py -> build/lib/shinken
copying shinken/trigger_functions.py -> build/lib/shinken
copying shinken/satellite.py -> build/lib/shinken
copying shinken/autoslots.py -> build/lib/shinken
copying shinken/http_daemon.py -> build/lib/shinken
copying shinken/worker.py -> build/lib/shinken
copying shinken/brok.py -> build/lib/shinken
copying shinken/modulesctx.py -> build/lib/shinken
copying shinken/db_sqlite.py -> build/lib/shinken
copying shinken/daemon.py -> build/lib/shinken
copying shinken/comment.py -> build/lib/shinken
copying shinken/easter.py -> build/lib/shinken
copying shinken/eventhandler.py -> build/lib/shinken
copying shinken/safepickle.py -> build/lib/shinken
copying shinken/load.py -> build/lib/shinken
copying shinken/message.py -> build/lib/shinken
copying shinken/__init__.py -> build/lib/shinken
copying shinken/property.py -> build/lib/shinken
copying shinken/db.py -> build/lib/shinken
copying shinken/dependencynode.py -> build/lib/shinken
copying shinken/notification.py -> build/lib/shinken
copying shinken/reactionnerlink.py -> build/lib/shinken
copying shinken/arbiterlink.py -> build/lib/shinken
copying shinken/check.py -> build/lib/shinken
copying shinken/graph.py -> build/lib/shinken
copying shinken/acknowledge.py -> build/lib/shinken
copying shinken/util.py -> build/lib/shinken
copying shinken/modulesmanager.py -> build/lib/shinken
copying shinken/old_daemon_link.py -> build/lib/shinken
copying shinken/schedulerlink.py -> build/lib/shinken
copying shinken/memoized.py -> build/lib/shinken
copying shinken/borg.py -> build/lib/shinken
copying shinken/sorteddict.py -> build/lib/shinken
copying shinken/downtime.py -> build/lib/shinken
copying shinken/contactdowntime.py -> build/lib/shinken
copying shinken/log.py -> build/lib/shinken
creating build/lib/modules/dummy_scheduler
copying modules/dummy_scheduler/module.py -> build/lib/modules/dummy_scheduler
copying modules/dummy_scheduler/__init__.py -> build/lib/modules/dummy_scheduler
creating build/lib/modules/dummy_arbiter
copying modules/dummy_arbiter/module.py -> build/lib/modules/dummy_arbiter
copying modules/dummy_arbiter/__init__.py -> build/lib/modules/dummy_arbiter
creating build/lib/modules/dummy_broker
copying modules/dummy_broker/module.py -> build/lib/modules/dummy_broker
copying modules/dummy_broker/__init__.py -> build/lib/modules/dummy_broker
creating build/lib/modules/dummy_poller
copying modules/dummy_poller/module.py -> build/lib/modules/dummy_poller
copying modules/dummy_poller/__init__.py -> build/lib/modules/dummy_poller
creating build/lib/modules/dummy_broker_external
copying modules/dummy_broker_external/module.py -> build/lib/modules/dummy_broker_external
copying modules/dummy_broker_external/__init__.py -> build/lib/modules/dummy_broker_external
creating build/lib/shinken/webui
copying shinken/webui/bottlecore.py -> build/lib/shinken/webui
copying shinken/webui/bottlewebui.py -> build/lib/shinken/webui
copying shinken/webui/__init__.py -> build/lib/shinken/webui
creating build/lib/shinken/daemons
copying shinken/daemons/arbiterdaemon.py -> build/lib/shinken/daemons
copying shinken/daemons/reactionnerdaemon.py -> build/lib/shinken/daemons
copying shinken/daemons/receiverdaemon.py -> build/lib/shinken/daemons
copying shinken/daemons/__init__.py -> build/lib/shinken/daemons
copying shinken/daemons/brokerdaemon.py -> build/lib/shinken/daemons
copying shinken/daemons/schedulerdaemon.py -> build/lib/shinken/daemons
copying shinken/daemons/pollerdaemon.py -> build/lib/shinken/daemons
creating build/lib/shinken/misc
copying shinken/misc/logevent.py -> build/lib/shinken/misc
copying shinken/misc/perfdata.py -> build/lib/shinken/misc
copying shinken/misc/filter.py -> build/lib/shinken/misc
copying shinken/misc/_importlib.py -> build/lib/shinken/misc
copying shinken/misc/sorter.py -> build/lib/shinken/misc
copying shinken/misc/common.py -> build/lib/shinken/misc
copying shinken/misc/md5crypt.py -> build/lib/shinken/misc
copying shinken/misc/datamanager.py -> build/lib/shinken/misc
copying shinken/misc/termcolor.py -> build/lib/shinken/misc
copying shinken/misc/regenerator.py -> build/lib/shinken/misc
copying shinken/misc/__init__.py -> build/lib/shinken/misc
copying shinken/misc/importlib.py -> build/lib/shinken/misc
creating build/lib/shinken/objects
copying shinken/objects/hostescalation.py -> build/lib/shinken/objects
copying shinken/objects/satellitelink.py -> build/lib/shinken/objects
copying shinken/objects/config.py -> build/lib/shinken/objects
copying shinken/objects/resultmodulation.py -> build/lib/shinken/objects
copying shinken/objects/receiverlink.py -> build/lib/shinken/objects
copying shinken/objects/checkmodulation.py -> build/lib/shinken/objects
copying shinken/objects/macromodulation.py -> build/lib/shinken/objects
copying shinken/objects/timeperiod.py -> build/lib/shinken/objects
copying shinken/objects/module.py -> build/lib/shinken/objects
copying shinken/objects/contact.py -> build/lib/shinken/objects
copying shinken/objects/serviceextinfo.py -> build/lib/shinken/objects
copying shinken/objects/discoveryrule.py -> build/lib/shinken/objects
copying shinken/objects/service.py -> build/lib/shinken/objects
copying shinken/objects/host.py -> build/lib/shinken/objects
copying shinken/objects/contactgroup.py -> build/lib/shinken/objects
copying shinken/objects/command.py -> build/lib/shinken/objects
copying shinken/objects/pollerlink.py -> build/lib/shinken/objects
copying shinken/objects/brokerlink.py -> build/lib/shinken/objects
copying shinken/objects/hostextinfo.py -> build/lib/shinken/objects
copying shinken/objects/serviceescalation.py -> build/lib/shinken/objects
copying shinken/objects/matchingitem.py -> build/lib/shinken/objects
copying shinken/objects/notificationway.py -> build/lib/shinken/objects
copying shinken/objects/servicedependency.py -> build/lib/shinken/objects
copying shinken/objects/__init__.py -> build/lib/shinken/objects
copying shinken/objects/businessimpactmodulation.py -> build/lib/shinken/objects
copying shinken/objects/item.py -> build/lib/shinken/objects
copying shinken/objects/trigger.py -> build/lib/shinken/objects
copying shinken/objects/escalation.py -> build/lib/shinken/objects
copying shinken/objects/hostdependency.py -> build/lib/shinken/objects
copying shinken/objects/servicegroup.py -> build/lib/shinken/objects
copying shinken/objects/reactionnerlink.py -> build/lib/shinken/objects
copying shinken/objects/itemgroup.py -> build/lib/shinken/objects
copying shinken/objects/pack.py -> build/lib/shinken/objects
copying shinken/objects/arbiterlink.py -> build/lib/shinken/objects
copying shinken/objects/schedulingitem.py -> build/lib/shinken/objects
copying shinken/objects/schedulerlink.py -> build/lib/shinken/objects
copying shinken/objects/discoveryrun.py -> build/lib/shinken/objects
copying shinken/objects/realm.py -> build/lib/shinken/objects
copying shinken/objects/hostgroup.py -> build/lib/shinken/objects
creating build/lib/shinken/clients
copying shinken/clients/LSB.py -> build/lib/shinken/clients
copying shinken/clients/livestatus.py -> build/lib/shinken/clients
copying shinken/clients/__init__.py -> build/lib/shinken/clients
creating build/lib/shinken/discovery
copying shinken/discovery/__init__.py -> build/lib/shinken/discovery
copying shinken/discovery/discoverymanager.py -> build/lib/shinken/discovery
creating build/lib/shinken/bin
copying shinken/bin/__init__.py -> build/lib/shinken/bin
creating build/bdist.linux-x86_64
creating build/bdist.linux-x86_64/egg
creating build/bdist.linux-x86_64/egg/modules
creating build/bdist.linux-x86_64/egg/modules/dummy_scheduler
copying build/lib/modules/dummy_scheduler/module.py -> build/bdist.linux-x86_64/egg/modules/dummy_scheduler
copying build/lib/modules/dummy_scheduler/__init__.py -> build/bdist.linux-x86_64/egg/modules/dummy_scheduler
creating build/bdist.linux-x86_64/egg/modules/dummy_arbiter
copying build/lib/modules/dummy_arbiter/module.py -> build/bdist.linux-x86_64/egg/modules/dummy_arbiter
copying build/lib/modules/dummy_arbiter/__init__.py -> build/bdist.linux-x86_64/egg/modules/dummy_arbiter
creating build/bdist.linux-x86_64/egg/modules/dummy_broker
copying build/lib/modules/dummy_broker/module.py -> build/bdist.linux-x86_64/egg/modules/dummy_broker
copying build/lib/modules/dummy_broker/__init__.py -> build/bdist.linux-x86_64/egg/modules/dummy_broker
creating build/bdist.linux-x86_64/egg/modules/dummy_poller
copying build/lib/modules/dummy_poller/module.py -> build/bdist.linux-x86_64/egg/modules/dummy_poller
copying build/lib/modules/dummy_poller/__init__.py -> build/bdist.linux-x86_64/egg/modules/dummy_poller
copying build/lib/modules/__init__.py -> build/bdist.linux-x86_64/egg/modules
creating build/bdist.linux-x86_64/egg/modules/dummy_broker_external
copying build/lib/modules/dummy_broker_external/module.py -> build/bdist.linux-x86_64/egg/modules/dummy_broker_external
copying build/lib/modules/dummy_broker_external/__init__.py -> build/bdist.linux-x86_64/egg/modules/dummy_broker_external
creating build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/scheduler.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/satellitelink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/receiverlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/commandcall.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/webui
copying build/lib/shinken/webui/bottlecore.py -> build/bdist.linux-x86_64/egg/shinken/webui
copying build/lib/shinken/webui/bottlewebui.py -> build/bdist.linux-x86_64/egg/shinken/webui
copying build/lib/shinken/webui/__init__.py -> build/bdist.linux-x86_64/egg/shinken/webui
copying build/lib/shinken/stats.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/action.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/daterange.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/profilermgr.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/db_oracle.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/arbiterdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/reactionnerdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/receiverdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/__init__.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/brokerdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/schedulerdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/daemons/pollerdaemon.py -> build/bdist.linux-x86_64/egg/shinken/daemons
copying build/lib/shinken/external_command.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/macroresolver.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/db_mysql.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/logevent.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/perfdata.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/filter.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/_importlib.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/sorter.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/common.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/md5crypt.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/datamanager.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/termcolor.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/regenerator.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/__init__.py -> build/bdist.linux-x86_64/egg/shinken/misc
copying build/lib/shinken/misc/importlib.py -> build/bdist.linux-x86_64/egg/shinken/misc
creating build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/hostescalation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/satellitelink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/config.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/resultmodulation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/receiverlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/checkmodulation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/macromodulation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/timeperiod.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/module.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/contact.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/serviceextinfo.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/discoveryrule.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/service.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/host.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/contactgroup.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/command.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/pollerlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/brokerlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/hostextinfo.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/serviceescalation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/matchingitem.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/notificationway.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/servicedependency.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/__init__.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/businessimpactmodulation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/item.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/trigger.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/escalation.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/hostdependency.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/servicegroup.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/reactionnerlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/itemgroup.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/pack.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/arbiterlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/schedulingitem.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/schedulerlink.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/discoveryrun.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/realm.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/objects/hostgroup.py -> build/bdist.linux-x86_64/egg/shinken/objects
copying build/lib/shinken/complexexpression.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/dispatcher.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/pollerlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/basemodule.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/brokerlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/http_client.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/trigger_functions.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/satellite.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/autoslots.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/http_daemon.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/worker.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/brok.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/modulesctx.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/db_sqlite.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/daemon.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/comment.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/easter.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/eventhandler.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/safepickle.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/load.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/clients
copying build/lib/shinken/clients/LSB.py -> build/bdist.linux-x86_64/egg/shinken/clients
copying build/lib/shinken/clients/livestatus.py -> build/bdist.linux-x86_64/egg/shinken/clients
copying build/lib/shinken/clients/__init__.py -> build/bdist.linux-x86_64/egg/shinken/clients
copying build/lib/shinken/message.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/discovery
copying build/lib/shinken/discovery/__init__.py -> build/bdist.linux-x86_64/egg/shinken/discovery
copying build/lib/shinken/discovery/discoverymanager.py -> build/bdist.linux-x86_64/egg/shinken/discovery
copying build/lib/shinken/__init__.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/property.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/db.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/dependencynode.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/notification.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/reactionnerlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/arbiterlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/check.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/graph.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/acknowledge.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/util.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/modulesmanager.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/old_daemon_link.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/schedulerlink.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/memoized.py -> build/bdist.linux-x86_64/egg/shinken
creating build/bdist.linux-x86_64/egg/shinken/bin
copying build/lib/shinken/bin/__init__.py -> build/bdist.linux-x86_64/egg/shinken/bin
copying build/lib/shinken/borg.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/sorteddict.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/downtime.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/contactdowntime.py -> build/bdist.linux-x86_64/egg/shinken
copying build/lib/shinken/log.py -> build/bdist.linux-x86_64/egg/shinken
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_scheduler/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_scheduler/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_arbiter/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_arbiter/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_broker/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_broker/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_poller/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_poller/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_broker_external/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/modules/dummy_broker_external/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/scheduler.py to scheduler.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/satellitelink.py to satellitelink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/receiverlink.py to receiverlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/commandcall.py to commandcall.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/webui/bottlecore.py to bottlecore.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/webui/bottlewebui.py to bottlewebui.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/webui/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/stats.py to stats.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/action.py to action.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daterange.py to daterange.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/profilermgr.py to profilermgr.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/db_oracle.py to db_oracle.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/arbiterdaemon.py to arbiterdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/reactionnerdaemon.py to reactionnerdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/receiverdaemon.py to receiverdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/brokerdaemon.py to brokerdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/schedulerdaemon.py to schedulerdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemons/pollerdaemon.py to pollerdaemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/external_command.py to external_command.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/macroresolver.py to macroresolver.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/db_mysql.py to db_mysql.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/logevent.py to logevent.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/perfdata.py to perfdata.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/filter.py to filter.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/_importlib.py to _importlib.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/sorter.py to sorter.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/common.py to common.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/md5crypt.py to md5crypt.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/datamanager.py to datamanager.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/termcolor.py to termcolor.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/regenerator.py to regenerator.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/misc/importlib.py to importlib.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/hostescalation.py to hostescalation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/satellitelink.py to satellitelink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/config.py to config.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/resultmodulation.py to resultmodulation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/receiverlink.py to receiverlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/checkmodulation.py to checkmodulation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/macromodulation.py to macromodulation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/timeperiod.py to timeperiod.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/module.py to module.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/contact.py to contact.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/serviceextinfo.py to serviceextinfo.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/discoveryrule.py to discoveryrule.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/service.py to service.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/host.py to host.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/contactgroup.py to contactgroup.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/command.py to command.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/pollerlink.py to pollerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/brokerlink.py to brokerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/hostextinfo.py to hostextinfo.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/serviceescalation.py to serviceescalation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/matchingitem.py to matchingitem.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/notificationway.py to notificationway.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/servicedependency.py to servicedependency.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/businessimpactmodulation.py to businessimpactmodulation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/item.py to item.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/trigger.py to trigger.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/escalation.py to escalation.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/hostdependency.py to hostdependency.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/servicegroup.py to servicegroup.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/reactionnerlink.py to reactionnerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/itemgroup.py to itemgroup.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/pack.py to pack.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/arbiterlink.py to arbiterlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/schedulingitem.py to schedulingitem.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/schedulerlink.py to schedulerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/discoveryrun.py to discoveryrun.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/realm.py to realm.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/objects/hostgroup.py to hostgroup.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/complexexpression.py to complexexpression.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/dispatcher.py to dispatcher.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/pollerlink.py to pollerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/basemodule.py to basemodule.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/brokerlink.py to brokerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/http_client.py to http_client.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/trigger_functions.py to trigger_functions.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/satellite.py to satellite.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/autoslots.py to autoslots.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/http_daemon.py to http_daemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/worker.py to worker.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/brok.py to brok.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/modulesctx.py to modulesctx.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/db_sqlite.py to db_sqlite.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/daemon.py to daemon.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/comment.py to comment.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/easter.py to easter.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/eventhandler.py to eventhandler.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/safepickle.py to safepickle.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/load.py to load.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/clients/LSB.py to LSB.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/clients/livestatus.py to livestatus.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/clients/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/message.py to message.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/discovery/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/discovery/discoverymanager.py to discoverymanager.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/property.py to property.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/db.py to db.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/dependencynode.py to dependencynode.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/notification.py to notification.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/reactionnerlink.py to reactionnerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/arbiterlink.py to arbiterlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/check.py to check.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/graph.py to graph.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/acknowledge.py to acknowledge.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/util.py to util.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/modulesmanager.py to modulesmanager.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/old_daemon_link.py to old_daemon_link.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/schedulerlink.py to schedulerlink.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/memoized.py to memoized.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/bin/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/borg.py to borg.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/sorteddict.py to sorteddict.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/downtime.py to downtime.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/contactdowntime.py to contactdowntime.pyc
byte-compiling build/bdist.linux-x86_64/egg/shinken/log.py to log.pyc
installing package data to build/bdist.linux-x86_64/egg
running install_data
copying bin/init.d/shinken -> /etc/init.d
copying bin/init.d/shinken-arbiter -> /etc/init.d
copying bin/init.d/shinken-broker -> /etc/init.d
copying bin/init.d/shinken-receiver -> /etc/init.d
copying bin/init.d/shinken-poller -> /etc/init.d
copying bin/init.d/shinken-reactionner -> /etc/init.d
copying bin/init.d/shinken-scheduler -> /etc/init.d
copying build/bin/default/shinken -> /etc/default
copying bin/shinken-receiver -> /usr/bin
copying bin/shinken-poller -> /usr/bin
copying bin/shinken-reactionner -> /usr/bin
copying bin/shinken-arbiter -> /usr/bin
copying bin/shinken-broker -> /usr/bin
copying bin/shinken -> /usr/bin
copying bin/shinken-scheduler -> /usr/bin
copying bin/shinken-discovery -> /usr/bin
creating /etc/shinken
copying etc/sample.cfg -> /etc/shinken/
copying etc/dev.cfg -> /etc/shinken/
creating /etc/shinken/dependencies
copying etc/dependencies/sample.cfg -> /etc/shinken/dependencies
creating /etc/shinken/receivers
copying etc/receivers/receiver-master.cfg -> /etc/shinken/receivers
creating /etc/shinken/reactionners
copying etc/reactionners/reactionner-android-sms.cfg -> /etc/shinken/reactionners
copying etc/reactionners/reactionner-master.cfg -> /etc/shinken/reactionners
creating /etc/shinken/escalations
copying etc/escalations/sample.cfg -> /etc/shinken/escalations
creating /etc/shinken/services
copying etc/services/services.cfg -> /etc/shinken/services
creating /etc/shinken/pollers
copying etc/pollers/poller-master.cfg -> /etc/shinken/pollers
creating /etc/shinken/certs
copying etc/certs/index.txt -> /etc/shinken/certs
copying etc/certs/index.txt.old -> /etc/shinken/certs
copying etc/certs/ca.pem -> /etc/shinken/certs
copying etc/certs/serial -> /etc/shinken/certs
copying etc/certs/server-req.pem -> /etc/shinken/certs
copying etc/certs/openssl.conf -> /etc/shinken/certs
copying etc/certs/serial.old -> /etc/shinken/certs
copying etc/certs/README -> /etc/shinken/certs
copying etc/certs/server.key -> /etc/shinken/certs
copying etc/certs/index.txt.attr -> /etc/shinken/certs
copying etc/certs/server.cert -> /etc/shinken/certs
creating /etc/shinken/certs/newcerts
copying etc/certs/newcerts/1000.pem -> /etc/shinken/certs/newcerts
creating /etc/shinken/certs/private
copying etc/certs/private/cakey.pem -> /etc/shinken/certs/private
creating /etc/shinken/realms
copying etc/realms/all.cfg -> /etc/shinken/realms
creating /etc/shinken/hosts
copying etc/hosts/localhost.cfg -> /etc/shinken/hosts
creating /etc/shinken/schedulers
copying etc/schedulers/scheduler-master.cfg -> /etc/shinken/schedulers
creating /etc/shinken/contactgroups
copying etc/contactgroups/admins.cfg -> /etc/shinken/contactgroups
copying etc/contactgroups/users.cfg -> /etc/shinken/contactgroups
creating /etc/shinken/resource.d
copying etc/resource.d/nmap.cfg -> /etc/shinken/resource.d
copying etc/resource.d/active-directory.cfg -> /etc/shinken/resource.d
copying etc/resource.d/paths.cfg -> /etc/shinken/resource.d
copying etc/resource.d/snmp.cfg -> /etc/shinken/resource.d
creating /etc/shinken/notificationways
copying etc/notificationways/detailled-email.cfg -> /etc/shinken/notificationways
copying etc/notificationways/email.cfg -> /etc/shinken/notificationways
copying etc/notificationways/sms-android.cfg -> /etc/shinken/notificationways
creating /etc/shinken/arbiters
copying etc/arbiters/arbiter-master.cfg -> /etc/shinken/arbiters
creating /etc/shinken/sample
copying etc/sample/hostgroups.cfg -> /etc/shinken/sample
creating /etc/shinken/sample/triggers.d
copying etc/sample/triggers.d/avg_http.trig -> /etc/shinken/sample/triggers.d
creating /etc/shinken/sample/services
copying etc/sample/services/eue_glpi.cfg -> /etc/shinken/sample/services
creating /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-newyork.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-emc-clariion.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-esx.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/switch-cisco.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/br-erp.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-mongodb.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-postgresql.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-vmware-vm.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-windows.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-microsoft-dc.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-linux.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-exchange-ht.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-iis.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-oracle.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-exchange-mb.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-exchange-um.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-exchange-cas.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-netapp.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-mysql.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-webserver.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-collectd.cfg -> /etc/shinken/sample/hosts
copying etc/sample/hosts/srv-web-avg.cfg -> /etc/shinken/sample/hosts
creating /etc/shinken/discovery
copying etc/discovery/discovery_rules.cfg -> /etc/shinken/discovery
copying etc/discovery/discovery.cfg -> /etc/shinken/discovery
copying etc/discovery/discovery_runs.cfg -> /etc/shinken/discovery
creating /etc/shinken/modules
copying etc/modules/sample.cfg -> /etc/shinken/modules
creating /etc/shinken/hostgroups
copying etc/hostgroups/linux.cfg -> /etc/shinken/hostgroups
creating /etc/shinken/contacts
copying etc/contacts/guest.cfg -> /etc/shinken/contacts
copying etc/contacts/admin.cfg -> /etc/shinken/contacts
creating /etc/shinken/templates
copying etc/templates/time_templates.cfg -> /etc/shinken/templates
copying etc/templates/generic-service.cfg -> /etc/shinken/templates
copying etc/templates/generic-host.cfg -> /etc/shinken/templates
copying etc/templates/generic-contact.cfg -> /etc/shinken/templates
copying etc/templates/srv-pnp.cfg -> /etc/shinken/templates
creating /etc/shinken/servicegroups
copying etc/servicegroups/sample.cfg -> /etc/shinken/servicegroups
creating /etc/shinken/timeperiods
copying etc/timeperiods/workhours.cfg -> /etc/shinken/timeperiods
copying etc/timeperiods/none.cfg -> /etc/shinken/timeperiods
copying etc/timeperiods/24x7.cfg -> /etc/shinken/timeperiods
copying etc/timeperiods/us-holidays.cfg -> /etc/shinken/timeperiods
creating /etc/shinken/brokers
copying etc/brokers/broker-master.cfg -> /etc/shinken/brokers
creating /etc/shinken/commands
copying etc/commands/check_tcp.cfg -> /etc/shinken/commands
copying etc/commands/notify-service-by-android-sms.cfg -> /etc/shinken/commands
copying etc/commands/configuration-check.cfg -> /etc/shinken/commands
copying etc/commands/detailled-service-by-email.cfg -> /etc/shinken/commands
copying etc/commands/restart-shinken.cfg -> /etc/shinken/commands
copying etc/commands/notify-host-by-android-sms.cfg -> /etc/shinken/commands
copying etc/commands/notify-host-by-email.cfg -> /etc/shinken/commands
copying etc/commands/notify-service-by-email.cfg -> /etc/shinken/commands
copying etc/commands/detailled-host-by-email.cfg -> /etc/shinken/commands
copying etc/commands/check_snmp_service.cfg -> /etc/shinken/commands
copying etc/commands/check_ping.cfg -> /etc/shinken/commands
copying etc/commands/check_nrpe.cfg -> /etc/shinken/commands
copying etc/commands/check_dig.cfg -> /etc/shinken/commands
copying etc/commands/check_snmp_storage.cfg -> /etc/shinken/commands
copying etc/commands/notify-service-by-xmpp.cfg -> /etc/shinken/commands
copying etc/commands/check_nrpe_args.cfg -> /etc/shinken/commands
copying etc/commands/check_snmp_time.cfg -> /etc/shinken/commands
copying etc/commands/check_host_alive.cfg -> /etc/shinken/commands
copying etc/commands/reload-shinken.cfg -> /etc/shinken/commands
copying etc/commands/notify-host-by-xmpp.cfg -> /etc/shinken/commands
creating /etc/shinken/packs
copying etc/packs/readme.cfg -> /etc/shinken/packs
creating /etc/shinken/daemons
copying build/etc/daemons/brokerd.ini -> /etc/shinken/daemons
copying build/etc/daemons/reactionnerd.ini -> /etc/shinken/daemons
copying build/etc/daemons/pollerd.ini -> /etc/shinken/daemons
copying build/etc/daemons/schedulerd.ini -> /etc/shinken/daemons
copying build/etc/daemons/receiverd.ini -> /etc/shinken/daemons
copying build/shinken.cfg -> /etc/shinken
creating /var/lib/shinken
creating /var/lib/shinken/modules
copying modules/__init__.py -> /var/lib/shinken/modules
creating /var/lib/shinken/modules/dummy_scheduler
copying modules/dummy_scheduler/module.py -> /var/lib/shinken/modules/dummy_scheduler
copying modules/dummy_scheduler/__init__.py -> /var/lib/shinken/modules/dummy_scheduler
creating /var/lib/shinken/modules/dummy_arbiter
copying modules/dummy_arbiter/module.py -> /var/lib/shinken/modules/dummy_arbiter
copying modules/dummy_arbiter/__init__.py -> /var/lib/shinken/modules/dummy_arbiter
creating /var/lib/shinken/modules/dummy_broker
copying modules/dummy_broker/module.py -> /var/lib/shinken/modules/dummy_broker
copying modules/dummy_broker/__init__.py -> /var/lib/shinken/modules/dummy_broker
creating /var/lib/shinken/modules/dummy_poller
copying modules/dummy_poller/module.py -> /var/lib/shinken/modules/dummy_poller
copying modules/dummy_poller/__init__.py -> /var/lib/shinken/modules/dummy_poller
creating /var/lib/shinken/modules/dummy_broker_external
copying modules/dummy_broker_external/module.py -> /var/lib/shinken/modules/dummy_broker_external
copying modules/dummy_broker_external/__init__.py -> /var/lib/shinken/modules/dummy_broker_external
creating /var/lib/shinken/doc
copying doc/howto.txt -> /var/lib/shinken/doc
copying doc/Makefile -> /var/lib/shinken/doc
copying doc/make.bat -> /var/lib/shinken/doc
creating /var/lib/shinken/doc/source
copying doc/source/conf.py -> /var/lib/shinken/doc/source
copying doc/source/index.rst -> /var/lib/shinken/doc/source
creating /var/lib/shinken/doc/source/89_packages
copying doc/source/89_packages/index.rst -> /var/lib/shinken/doc/source/89_packages
creating /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/asterisk.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/monitoring-a-linux-via-snmp.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/mysql.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/configure-check-wmi-plus-onwindows.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/windows.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/linux.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/monitoring-a-linux.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/exchange.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/iis.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/dhcp.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/routers.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/printer.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/windows-monitoring-with-nsclient.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/network-service.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/oracle.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/mssql.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/index.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/vmware.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/dc.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/monitoring-a-linux-via-local-agent.rst -> /var/lib/shinken/doc/source/13_monitoring
copying doc/source/13_monitoring/router-or-switch.rst -> /var/lib/shinken/doc/source/13_monitoring
creating /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/timeperiods.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/statetypes.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/networkreachability.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/update.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/passivechecks.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/activechecks.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/configure-shinken.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/macrolist.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/plugins.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/active-module-checks.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/notifications.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/servicechecks.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/index.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/hostchecks.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/macros.rst -> /var/lib/shinken/doc/source/05_thebasics
copying doc/source/05_thebasics/dependencies-in-shinken.rst -> /var/lib/shinken/doc/source/05_thebasics
creating /var/lib/shinken/doc/source/04_runningshinken
copying doc/source/04_runningshinken/startstop.rst -> /var/lib/shinken/doc/source/04_runningshinken
copying doc/source/04_runningshinken/verifyconfig.rst -> /var/lib/shinken/doc/source/04_runningshinken
copying doc/source/04_runningshinken/index.rst -> /var/lib/shinken/doc/source/04_runningshinken
creating /var/lib/shinken/doc/source/14_contributing
copying doc/source/14_contributing/how-to-contribute.rst -> /var/lib/shinken/doc/source/14_contributing
copying doc/source/14_contributing/modules.rst -> /var/lib/shinken/doc/source/14_contributing
copying doc/source/14_contributing/spm.rst -> /var/lib/shinken/doc/source/14_contributing
copying doc/source/14_contributing/packs.rst -> /var/lib/shinken/doc/source/14_contributing
copying doc/source/14_contributing/index.rst -> /var/lib/shinken/doc/source/14_contributing
creating /var/lib/shinken/doc/source/_static
creating /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/poller_daemon_module.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/services-ext.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/services-std.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken_with_thruk.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken-external-commands.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/poller2.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/poller3.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/pnp.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/poller_daemon_module.svg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken-conf-dispatching.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken_webui.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/centreon.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken_multilayer_discovery.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/nagivs.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/poller1.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/thruk.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/nagios.jpg -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/snmpbooster_data_model.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/problems.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/livestatus_-_network_communications.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/multisite.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken-scheduler-lost.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/shinken-html-notification.png -> /var/lib/shinken/doc/source/_static/images
copying doc/source/_static/images/Capture-03.JPG -> /var/lib/shinken/doc/source/_static/images
creating /var/lib/shinken/doc/source/_static/images/official
creating /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/host-dependencies.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/cachedchecks1.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/pack-creation.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/monitoring-windows-shinken.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/multiple-templates1.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/reachability1.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/multiple-templates2.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/pack-agregation.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/plugins.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/monitoring-routers-shinken.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/reachability2.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/shinken-architecture-isolated-realms.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/security3.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/nsca.svg -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/nrpe.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/security2.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/checkmark.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/externalcommands.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/monitoring-printers-shinken.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/passivechecks.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/eventhandlers.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/switch.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/cachedchecks.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/nsca.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/service-dependencies.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/nrpe-shinken.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/objects-timeperiods.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/freshness.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/example_dep.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/tcpwrappers.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/reachability4.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/reachability3.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/configoverview-shinken.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/statetransitions2.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/integrationoverview.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/security1.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/objects-contacts.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/predictive-dependency-checks.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/shinken-architecture.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/printer.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/nscpp.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/downtime.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/cachedcheckgraphs.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/security.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/shinken-architecture-global-realm.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/activechecks.png -> /var/lib/shinken/doc/source/_static/images/official/images
copying doc/source/_static/images/official/images/statetransitions.png -> /var/lib/shinken/doc/source/_static/images/official/images
creating /var/lib/shinken/doc/source/01_introduction
copying doc/source/01_introduction/about.rst -> /var/lib/shinken/doc/source/01_introduction
copying doc/source/01_introduction/index.rst -> /var/lib/shinken/doc/source/01_introduction
creating /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/serviceextinfo.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/servicedependency.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/timeperiod.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/scheduler.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/command.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/service.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/hostgroup.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/arbiter.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/servicegroup.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/poller.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/contact.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/broker.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/hostescalation.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/reactionner.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/serviceescalation.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/contactgroup.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/hostextinfo.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/hostdependency.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/notificationway.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/index.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/realm.rst -> /var/lib/shinken/doc/source/08_configobjects
copying doc/source/08_configobjects/host.rst -> /var/lib/shinken/doc/source/08_configobjects
creating /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/test-driven-development.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/documentation.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/programming-rules.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/pluginapi.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/modules.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/index.rst -> /var/lib/shinken/doc/source/15_development
copying doc/source/15_development/hackingcode.rst -> /var/lib/shinken/doc/source/15_development
creating /var/lib/shinken/doc/source/98_deprecated
copying doc/source/98_deprecated/whatsnew.rst -> /var/lib/shinken/doc/source/98_deprecated
copying doc/source/98_deprecated/index.rst -> /var/lib/shinken/doc/source/98_deprecated
creating /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/configmain-advanced.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/config.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/objectdefinitions.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/configobject.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/configmain.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/index.rst -> /var/lib/shinken/doc/source/03_configuration
copying doc/source/03_configuration/customobjectvars.rst -> /var/lib/shinken/doc/source/03_configuration
creating /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/exceptions.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.clients.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.discovery.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.misc.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.objects.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.daemons.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/modules.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/shinken.rst -> /var/lib/shinken/doc/source/99_references
copying doc/source/99_references/index.rst -> /var/lib/shinken/doc/source/99_references
creating /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/the-shinken-architecture.rst -> /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/problems-and-impacts.rst -> /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/about-the-high-availability.rst -> /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/index.rst -> /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/advanced-features.rst -> /var/lib/shinken/doc/source/09_architecture
copying doc/source/09_architecture/how-dispatching-works.rst -> /var/lib/shinken/doc/source/09_architecture
creating /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/notification-escalations.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/passive-checks.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/business-rules.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/mix-windows-and-linux-polling.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/html-and-detailled-notifications.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/high-availability.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/notification-ways.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/dmz-monitoring.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/index.rst -> /var/lib/shinken/doc/source/06_medium
copying doc/source/06_medium/snapshots.rst -> /var/lib/shinken/doc/source/06_medium
creating /var/lib/shinken/doc/source/10_troubleshooting
copying doc/source/10_troubleshooting/troubleshooting-shinken.rst -> /var/lib/shinken/doc/source/10_troubleshooting
copying doc/source/10_troubleshooting/index.rst -> /var/lib/shinken/doc/source/10_troubleshooting
creating /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/integration.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/use-shinken-with.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/graphite.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/specific-cgi-parameters.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/nagvis.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/thruk.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/thruk-screenshot.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/multisite.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/centreon.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/index.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/old-cgi-and-vshell.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/pnp.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/tcpwrappers.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/snmptrap.rst -> /var/lib/shinken/doc/source/11_integration
copying doc/source/11_integration/webui.rst -> /var/lib/shinken/doc/source/11_integration
creating /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/tuning.rst -> /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/mrtggraphs.rst -> /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/largeinstalltweaks.rst -> /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/statistics.rst -> /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/security.rst -> /var/lib/shinken/doc/source/12_tuning
copying doc/source/12_tuning/index.rst -> /var/lib/shinken/doc/source/12_tuning
creating /var/lib/shinken/doc/source/02_gettingstarted
copying doc/source/02_gettingstarted/upgrading-shinken.rst -> /var/lib/shinken/doc/source/02_gettingstarted
copying doc/source/02_gettingstarted/index.rst -> /var/lib/shinken/doc/source/02_gettingstarted
copying doc/source/02_gettingstarted/beginners.rst -> /var/lib/shinken/doc/source/02_gettingstarted
creating /var/lib/shinken/doc/source/02_gettingstarted/installations
copying doc/source/02_gettingstarted/installations/shinken-installation.rst -> /var/lib/shinken/doc/source/02_gettingstarted/installations
copying doc/source/02_gettingstarted/installations/shinken-first-steps.rst -> /var/lib/shinken/doc/source/02_gettingstarted/installations
copying doc/source/02_gettingstarted/installations/shinken-env-setup.rst -> /var/lib/shinken/doc/source/02_gettingstarted/installations
copying doc/source/02_gettingstarted/installations/index.rst -> /var/lib/shinken/doc/source/02_gettingstarted/installations
creating /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/stalking.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/downtime.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/objecttricks.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/dependencies.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/checkscheduling.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/triggers.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/eventhandlers.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/distributed.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/distributed-with-realm.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/extcommands.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/redundancy.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/advanced-dependencies.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/check-modulations.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/volatileservices.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/sms-with-gateway.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/discovery-with-shinken.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/sms-with-android.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/result-modulations.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/cachedchecks.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/rule-agregation.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/scaling-shinken.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/discovery-with-shinken-advanced.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/migratingfromnagios.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/objectinheritance.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/flapping.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/oncallrotation.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/unused-nagios-parameters.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/multi-layer-discovery.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/perfdata.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/internals-monitoring.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/macro-modulations.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/adaptative.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/escalations.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/passivestatetranslation.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/index.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/businessimpact-modulations.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/multiple-urls.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/distributed-shinken.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/dependencychecks.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/freshness.rst -> /var/lib/shinken/doc/source/07_advanced
copying doc/source/07_advanced/clusters.rst -> /var/lib/shinken/doc/source/07_advanced
creating /var/lib/shinken/doc/tools
copying doc/tools/first_ref_generation.sh -> /var/lib/shinken/doc/tools
copying doc/tools/doku2rst.py -> /var/lib/shinken/doc/tools
copying doc/tools/doc_shinken_scrapper.py -> /var/lib/shinken/doc/tools
creating /var/lib/shinken/doc/theme
creating /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/theme.conf -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/layout_old.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/searchbox.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/search.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/__init__.py -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/layout.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/breadcrumbs.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/versions.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
copying doc/theme/sphinx_rtd_theme/footer.html -> /var/lib/shinken/doc/theme/sphinx_rtd_theme
creating /var/lib/shinken/doc/theme/sphinx_rtd_theme/static
creating /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/css
copying doc/theme/sphinx_rtd_theme/static/css/theme.css -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/css
copying doc/theme/sphinx_rtd_theme/static/css/badge_only.css -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/css
creating /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/font
copying doc/theme/sphinx_rtd_theme/static/font/fontawesome_webfont.eot -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/font
copying doc/theme/sphinx_rtd_theme/static/font/fontawesome_webfont.svg -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/font
copying doc/theme/sphinx_rtd_theme/static/font/fontawesome_webfont.ttf -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/font
copying doc/theme/sphinx_rtd_theme/static/font/fontawesome_webfont.woff -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/font
creating /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/js
copying doc/theme/sphinx_rtd_theme/static/js/theme.js -> /var/lib/shinken/doc/theme/sphinx_rtd_theme/static/js
creating /var/lib/shinken/inventory
copying inventory/.gitkeep -> /var/lib/shinken/inventory
copying inventory/readme.txt -> /var/lib/shinken/inventory
creating /var/lib/shinken/cli
creating /var/lib/shinken/cli/desc
copying cli/desc/cli.py -> /var/lib/shinken/cli/desc
creating /var/lib/shinken/cli/shinkenio
copying cli/shinkenio/cli.py -> /var/lib/shinken/cli/shinkenio
creating /var/lib/shinken/cli/doc
copying cli/doc/cli.py -> /var/lib/shinken/cli/doc
creating /var/lib/shinken/share
copying share/.gitempty -> /var/lib/shinken/share/
creating /var/lib/shinken/libexec
copying libexec/notify_by_email.py -> /var/lib/shinken/libexec/
copying libexec/notify_by_xmpp.py -> /var/lib/shinken/libexec/
copying libexec/service_dependency_mapping.py -> /var/lib/shinken/libexec/
copying libexec/link_vmware_host_vm.py -> /var/lib/shinken/libexec/
copying libexec/link_xen_host_vm.py -> /var/lib/shinken/libexec/
copying libexec/external_mapping.py -> /var/lib/shinken/libexec/
copying libexec/send_nsca.py -> /var/lib/shinken/libexec/
copying libexec/notify_by_xmpp.ini -> /var/lib/shinken/libexec/
copying libexec/link_libvirt_host_vm.py -> /var/lib/shinken/libexec/
copying libexec/dump_vmware_hosts.py -> /var/lib/shinken/libexec/
creating /var/lib/shinken/libexec/discovery
copying libexec/discovery/nmap_discovery_runner.py -> /var/lib/shinken/libexec/discovery
copying libexec/discovery/windows_shares_discovery_runner.py -> /var/lib/shinken/libexec/discovery
copying libexec/discovery/SAN_discover_runner.py -> /var/lib/shinken/libexec/discovery
copying libexec/discovery/fs_discovery_runner.py -> /var/lib/shinken/libexec/discovery
copying libexec/discovery/vmware_discovery_runner.py -> /var/lib/shinken/libexec/discovery
copying libexec/discovery/cluster_discovery_runner.py -> /var/lib/shinken/libexec/discovery
creating /var/run/shinken
creating /var/log/shinken
creating build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/PKG-INFO -> build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/SOURCES.txt -> build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/dependency_links.txt -> build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/not-zip-safe -> build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/requires.txt -> build/bdist.linux-x86_64/egg/EGG-INFO
copying Shinken.egg-info/top_level.txt -> build/bdist.linux-x86_64/egg/EGG-INFO
creating dist
creating 'dist/Shinken-2.4.3-py2.7.egg' and adding 'build/bdist.linux-x86_64/egg' to it
removing 'build/bdist.linux-x86_64/egg' (and everything under it)
Processing Shinken-2.4.3-py2.7.egg
creating /usr/lib/python2.7/site-packages/Shinken-2.4.3-py2.7.egg
Extracting Shinken-2.4.3-py2.7.egg to /usr/lib/python2.7/site-packages
Adding Shinken 2.4.3 to easy-install.pth file

Installed /usr/lib/python2.7/site-packages/Shinken-2.4.3-py2.7.egg
Processing dependencies for Shinken==2.4.3
Finished processing dependencies for Shinken==2.4.3
Changing owner of /etc/shinken to shinken:shinken
Changing owner of /var/run/shinken to shinken:shinken
Changing owner of /var/log/shinken to shinken:shinken
Changing owner of /var/lib/shinken/ to shinken:shinken
Changing owner of /var/lib/shinken/libexec to shinken:shinken
Changing owner of /usr/bin/shinken-receiver to shinken:shinken
Changing owner of /usr/bin/shinken-poller to shinken:shinken
Changing owner of /usr/bin/shinken-reactionner to shinken:shinken
Changing owner of /usr/bin/shinken-arbiter to shinken:shinken
Changing owner of /usr/bin/shinken-broker to shinken:shinken
Changing owner of /usr/bin/shinken to shinken:shinken
Changing owner of /usr/bin/shinken-scheduler to shinken:shinken
Changing owner of /usr/bin/shinken-discovery to shinken:shinken
Notice: for better performances for the daemons communication, you should install the python-cherrypy3 lib
Shinken setup done
```
## 进程
```
shinken   1586     1  0 21:33 ?        00:00:10 python2.7 /usr/bin/shinken-scheduler -d -c /etc/shinken/daemons/schedulerd.ini
shinken   1588  1586  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-scheduler -d -c /etc/shinken/daemons/schedulerd.ini
shinken   1606     1  0 21:33 ?        00:00:06 python2.7 /usr/bin/shinken-poller -d -c /etc/shinken/daemons/pollerd.ini
shinken   1609  1606  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-poller -d -c /etc/shinken/daemons/pollerd.ini
shinken   1629     1  0 21:33 ?        00:00:06 python2.7 /usr/bin/shinken-reactionner -d -c /etc/shinken/daemons/reactionnerd.ini
shinken   1631  1629  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-reactionner -d -c /etc/shinken/daemons/reactionnerd.ini
shinken   1656     1  0 21:33 ?        00:00:07 python2.7 /usr/bin/shinken-broker -d -c /etc/shinken/daemons/brokerd.ini
shinken   1659  1656  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-broker -d -c /etc/shinken/daemons/brokerd.ini
shinken   1680     1  0 21:33 ?        00:00:05 python2.7 /usr/bin/shinken-receiver -d -c /etc/shinken/daemons/receiverd.ini
shinken   1682  1680  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-receiver -d -c /etc/shinken/daemons/receiverd.ini
root      1700     1  0 21:33 ?        00:00:05 python2.7 /usr/bin/shinken-arbiter -d -c /etc/shinken/shinken.cfg
root      1701  1700  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-arbiter -d -c /etc/shinken/shinken.cfg
shinken   1783  1606  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-poller -d -c /etc/shinken/daemons/pollerd.ini
shinken   1799  1629  0 21:33 ?        00:00:00 python2.7 /usr/bin/shinken-reactionner -d -c /etc/shinken/daemons/reactionnerd.ini
```