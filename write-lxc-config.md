# busyboxのテンプレートをベースに作ったconfig

lxc.net.0.type = empty  
lxc.rootfs.path = dir:/lxc/guest  
#lxc.signal.halt = SIGUSR1  
lxc.signal.halt = SIGRTMIN+3  
lxc.signal.reboot = SIGTERM  
lxc.uts.name = "busybox"  
lxc.tty.max = 1  
lxc.pty.max = 1  
lxc.cap.drop = sys_module mac_admin mac_override sys_time  

#When using LXC with apparmor, uncomment the next line to run unconfined:  
#lxc.apparmor.profile = unconfined  

lxc.mount.auto = cgroup:mixed proc:mixed sys:mixed  
lxc.mount.entry = shm /dev/shm tmpfs defaults 0 0  
#lxc.mount.entry = /lib lib none ro,bind 0 0  
#lxc.mount.entry = /usr/lib usr/lib none ro,bind 0 0  
lxc.mount.entry = /sys/kernel/security sys/kernel/security none ro,bind,optional 0 0  


## 各行の意味
lxc.net.0.type = empty  
まだきちんと設定していなくてテンプレートのまま。host-guestでネットワークを開通させるときに直さないといけないはず。  

lxc.rootfs.path = dir:/lxc/guest  
ゲスト用のrootfsのパス。  

lxc.signal.halt = SIGRTMIN+3 
ゲストを終了させるときに配信するシグナル。rockoのsystemdはSIGRTMIN+3、sysvinitは不明。  

lxc.signal.reboot = SIGTERM  
ゲストを終了させるときに配信するシグナル。たぶんこれも修正必要。  

lxc.uts.name = "busybox"  
コンテナのホスト名(ネットワークの?)。直し忘れたままなのでbusyoxのまま。ゲストでhostnameコマンドをたたいてもホストの名前が取れてしまっているので、まだ使えていない。

lxc.tty.max = 1  
lxc.pty.max = 1  
lxc.cap.drop = sys_module mac_admin mac_override sys_time 

