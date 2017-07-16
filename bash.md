## 脚本用法说明
command : `{ install | start | status | upgrade | stop }`  
根据运行的 `command` ，会输出 logfile: `/home/tcp_nanqinlang/{commmand}.log`
### 1. install 安装内核
    此命令用于替换系统内核为最新版本，若 您的当前内核 已是 `v4.9.3` 及以上，可略过此步骤，并直接 `start`
- 运行 `install` 过程中 会在当前目录下载三个deb: `image` / `headers_all` / `headers_bit`  
脚本运行过程中 `生成的文件` 除了日志输出位于 `/home` 外，其他全部均位于 `/home/tcp_nanqinlang` 目录
- 运行 `install` 过程中 会在 `/etc/sysctl.conf` 中添加三项设置: fastopen/fq_codel/tcp_nanqinlang
- 若不是第一次运行 `install` 将会再次安装 headers (不会重复下载deb) 一般情况下不用在意此问题
- 注意运行完命令后 请一定检查 内核更换是否成功 ( `install` 完成后会列出 `当前已安装内核列表` 供用户核对)  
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
### 5. stop 停止算法
    此命令用于 `卸载` 算法
- 运行 `stop` 过程后 并不会删除已安装的内核，仅 移除 `sysctl.conf`的tcp_nanqinlang，then  
`reboot` 后模块才会停止运行