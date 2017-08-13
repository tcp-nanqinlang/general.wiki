## 脚本用法说明
command : `{ install | start | status | upgrade | uninstall }`  
根据运行的 `command` ，会输出 logfile: `/home/tcp_nanqinlang_{commmand}.log`
### 1. install 安装内核
    此命令用于替换系统内核为最新版本，若 您的当前内核 已是 `v4.9.3` 及以上，可略过此步骤，并直接 `start`
- 运行 `install` 过程中 会在当前目录下载三个deb: `image` / `headers_all` / `headers_bit`  
脚本运行过程中 `生成的文件` 除了日志输出位于 `/home` 外，其他全部均位于 `/home/tcp_nanqinlang` 目录
- 运行 `install` 过程中 会在 `/etc/sysctl.conf` 中添加三项设置: fastopen/fq_codel/tcp_nanqinlang
- 若选择安装内核版本`4.12.2` 则不需再运行 `start` command，install 完成后直接reboot就行，可用 `status` command进行验证
确认后 `reboot`  
重启开机后 `start`
### 2. start 启用算法
    此命令用于编译并启用算法
- 也可使用此命令 `在自己使用的内核版本上` 编译生成`tcp_nanqinlang.ko`文件并加载  
- 若出现报错 `{error} making mod failed, please check!` ，请检查 `gcc-4.9` 是否已安装并被优先引用
### 3. status 运行状态
    此命令用于检查 `tcp_nanqinlang` 是否已被 加载(install) 和 启用(running)
### 4. upgrade 检测更新
    此命令用于将 `系统内核版本` 升级至最新
### 5. uninstall 停止算法
    此命令用于 `卸载` 算法
- 运行 `uninstall` 过程后 并不会删除已安装的内核，仅 移除 `sysctl.conf`的tcp_nanqinlang，then  
`reboot` 后模块才会停止运行