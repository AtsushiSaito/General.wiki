# Linuxの初期設定メモ

## 固定IPアドレスの設定

`sudo vi /etc/network/interfaces`

```	
# The primary network interface  
auto enp0s25  
iface enp0s25 inet static  
address 192.168.3.99  
netmask 255.255.255.0  
gateway 192.168.3.1  
dns-nameservers 192.168.3.1  
```