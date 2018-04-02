# 环境配置
ubuntu 16.04 阿里云
# Supervisor 安装
ubuntu
> `sudo apt-get install supervisor`

安装完成之后，在 /ect/supervisor/conf.d/ 目录下新建一个配置文件（touch Butterfly.conf），取名为 Butterfly.conf
> `
> [program:Butterfly]
> command=dotnet Butterfly.Web.dll --EnableHttpCollector=true #要执行的命令
> directory=/var/butterfly-web-preview-0.0.7 #命令执行的目录
> environment=ASPNETCORE__ENVIRONMENT=Production  #环境变量
> user=www-data #进程执行的用户身份
> stopsignal=INT
> autostart=true #是否自动启动
> autorestart=true #是否自动重启
> startsecs=1 #自动重启间隔
> stderr_logfile=/var/log/Butterfly/butterfly-web.err.log #标准错误日志
> stdout_logfile=/var/log/Butterfly/butterfly-web.out.log #标准输出日志
> `
接着配置 /etc/supervisor/supervisord.conf
> `
> ; supervisor config file
> [unix_http_server]
> ;file=/var/run/supervisor.sock   ; (the path to the socket file)
> file=/tmp/supervisor.sock   ; UNIX socket 文件，supervisorctl 会使用
> chmod=0700                       ; sockef file mode (default 0700)

> [inet_http_server]
> port = 127.0.0.1:9001
> username=admin              ; 登录管理后台的用户名
> password=admin               ; 登录管理后台的密码

> [supervisord]
> ;logfile=/var/log/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
> ;pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
> ;childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)
> logfile=/tmp/supervisord.log ; 日志文件，默认是 $CWD/supervisord.log
> logfile_maxbytes=50MB        ; 日志文件大小，超出会 rotate，默认 50MB
> logfile_backups=10           ; 日志文件保留备份数量默认 10
> loglevel=info                ; 日志级别，默认 info，其它: debug,warn,trace
> pidfile=/tmp/supervisord.pid ; pid 文件
> nodaemon=false               ; 是否在前台启动，默认是 false，即以 daemon 的方式启动
> minfds=1024                  ; 可以打开的文件描述符的最小值，默认 1024
> minprocs=200                 ; 可以打开的进程数的最小值，默认 200

> ; the below section must remain in the config file for RPC
> ; (supervisorctl/web interface) to work, additional interfaces may be
> ; added by defining them in separate rpcinterface: sections
> [rpcinterface:supervisor]
> supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

> [supervisorctl]
> serverurl=unix:///tmp/supervisor.sock ; 通过 UNIX socket 连接 supervisord，路径与 unix_http_server 部分的 file 一致
> ;serverurl=unix:///var/run/supervisor.sock ; use a unix:// URL  for a unix socket
> serverurl=http://127.0.0.1:9001 ; use an http:// url to specify an inet socket
> username=admin              ; should be same as http_username if set
> password=Admin~1234                ; should be same as http_password if set


> ; The [include] section can just contain the "files" setting.  This
> ; setting can list multiple files (separated by whitespace or
> ; newlines).  It can also contain wildcards.  The filenames are
> ; interpreted as relative to this file.  Included files *cannot*
> ; include files themselves.

> [include]
> files = /etc/supervisor/conf.d/*.conf
> `
# 配置完成后 启动遇到 下面这2个错误
error: <class 'socket.error'>, [Errno 2] No such file or directory: file: /usr/lib/python2.7/socket.py line: 228
Error: Cannot open an HTTP server: socket.error reported errno.EADDRNOTAVAIL (99)
等各类错误 网上查询了一下 
第一个错误是 supervisor启动用户没有相关目录写权限
> `sudo chmod 777 /run`
配置里面相关目录权限都要检查一遍
第二个错误是 开启web ui 是绑定了公网ip 后出现的。网上查了一下 不知道啥原因。
解决方案是 nginx 反向代理解决 web UI 设定在 本机 127.0.0.1:9001 上解决了。

# 记录一些配置详细
> `sudo supervisord -c /etc/supervisor/supervisord.conf
> sudo supervisorctl -c /etc/supervisor/supervisord.conf`

[https://www.cnblogs.com/savorboard/p/dotnetcore-supervisor.html](https://www.cnblogs.com/savorboard/p/dotnetcore-supervisor.html)

[http://wangshengzhuang.com/2017/05/26/运维相关/Supervisor/Supervisor简介/](http://wangshengzhuang.com/2017/05/26/%E8%BF%90%E7%BB%B4%E7%9B%B8%E5%85%B3/Supervisor/Supervisor%E7%AE%80%E4%BB%8B/)

[http://ju.outofmemory.cn/entry/208687](http://ju.outofmemory.cn/entry/208687)

[http://www.cnblogs.com/restran/p/4854623.html](http://www.cnblogs.com/restran/p/4854623.html)