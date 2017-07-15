## 脚本用法说明
usage: bash tcp_nanqinlang_1.2.0.sh `command`  
command: `{ install | start | status | upgrade | stop }`  
根据运行的`command`，会于当前目录输出logfile: `tcp_nanqinlang_{install|start|status|upgrade|stop}.log`
### 1.install 安装内核
    此命令用于替换系统内核为最新版本，若您的当前内核已是`v4.9.3`及以上 可略过此步骤 并直接 `start`
  - 运行 `install` 过程中 会在当前目录下载三个deb: `image` / `headers_all` / `headers_bit`  
  - 运行 `install` 过程中 会在 `/etc/sysctl.conf` 中添加三项设置: fastopen/fq_codel/tcp_nanqinlang  
  - 若不是第一次运行 `install` 将会再次安装headers(不会重复下载deb) 一般情况下不用在意此问题  
  - 注意运行完命令请一定检查内核更换是否成功  
(`install`完成后会列出当前已安装内核供用户核对)  
确认后`reboot`  
重启开机后`start`
### 2.start 启用算法
    此命令用于编译并启用算法  
  - 也可使用此命令在自己使用的内核版本上 于当前目录内 编译生成`tcp_nanqinlang.ko`文件并加载  
  - 若出现报错`{error} making mod failed, please check!`，请检查`gcc-4.9`是否已安装并被优先引用
### 3.status 运行状态
    此命令用于检查`tcp_nanqinlang`是否已被加载(install)和启用(running)
### 4.upgrade 检测更新
    此命令用于将系统内核版本升级至最新
### 5.stop 停止算法
    此命令用于停止算法
  - 运行 `stop` 过程后 并不会删除已安装的内核，仅移除`sysctl.conf`的tcp_nanqinlang，then  
`reboot`后模块才会停止运行