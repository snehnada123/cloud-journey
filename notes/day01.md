## $ whoami
```
ubuntu
```
## $ uname -a
```
Linux ubuntu-vnic 7.0.0-1016-oracle #18~24.04.1-Ubuntu SMP PREEMPT Thu Oct 29 18:52:11 UTC 2026 aarch64 aarch64 aarch64 GNU/Linux
```
## $ lsb_release -a
```
Distributor ID:	Ubuntu
Description:	Ubuntu 24.04.5 LTS
Release:	24.04
Codename:	noble
```
## $ df -h
```
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           591M  1.5M  589M   1% /run
efivarfs        256K  4.1K  252K   2% /sys/firmware/efi/efivars
/dev/sda1        48G   18G   31G  37% /
tmpfs           2.9G     0  2.9G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/sda16      891M  185M  644M  23% /boot
/dev/sda15       98M  6.4M   92M   7% /boot/efi
tmpfs           591M   60K  591M   1% /run/user/1001
```
## $ free -h
```
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       2.2Gi       585Mi       4.8Mi       3.2Gi       3.6Gi
Swap:          2.0Gi       474Mi       1.5Gi
```
## $ ip a
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:00:17:40:b4:a5 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.60/24 metric 100 brd 10.0.0.255 scope global dynamic enp0s6
       valid_lft 54499sec preferred_lft 54499sec
    inet6 fe80::17ff:fe40:b4a5/64 scope link 
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 22:d1:90:d2:0d:52 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
5: tailscale0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1280 qdisc fq_codel state UNKNOWN group default qlen 500
    link/none 
    inet 100.122.116.20/32 scope global tailscale0
       valid_lft forever preferred_lft forever
    inet6 fd7a:115c:a1e0::e232:7415/128 scope global 
       valid_lft forever preferred_lft forever
    inet6 fe80::d16e:6a6a:d3ad:5fe9/64 scope link stable-privacy 
       valid_lft forever preferred_lft forever
```
