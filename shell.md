## 脚本用法说明
command: `{ install | start | status | upgrade | stop }`  
根据运行的command，会于当前目录输出logfile: tcp_nanqinlang_{install|start|status|upgrade|stop}.log
### 1.安装内核 bash install  
    此命令用于替换系统内核为最新版本，若您的当前内核已经是v4.9.3及以上 可略过此步骤并直接使用start命令  
  - 运行 install 过程中 会在当前目录下载三个deb: image / headers_all / headers_bit  
  - 运行 install 过程中 会在 /etc/sysctl.conf 中添加三项设置: fastopen/fq_codel/tcp_nanqinlang模块  
  - 若不是第一次运行install 将会再次安装headers(不会重复下载deb) 一般情况下不用在意此问题  
  - 注意运行完命令请一定检查内核更换是否成功(install完成后会列出当前已安装内核供用户核对)  
    确认后reboot 重启开机后bash start以开启算法
### 2.启用算法 bash start  
    此命令用于编译并启用算法  
  - 也可使用此命令在自己使用的内核版本上 于当前目录内 编译生成tcp_nanqinlang.ko文件并加载  
  - 若出现报错"{error} making mod failed, please check!"，请检查gcc-4.9是否已安装并被优先引用
### 3.运行状态 bash status  
    此命令用于检查tcp_nanqinlang是否已被加载(install)和启用(running)
### 4.更新内核 bash upgrade  
    此命令用于将系统内核版本升级至最新
### 5.停用算法 bash stop  
    此命令用于停止算法  
  - 运行 stop 过程后 并不会删除已安装的内核，仅移除sysctl.conf的tcp_nanqinlang，reboot后模块才会停止运行