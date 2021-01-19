String ip = InetAddress.getLocalHost().getHostAddress();  --获取IP出现错误

解决方案：

对应机器上命令：hostname

-i    (hostname打印出的是-i)



修改hostname：vi /etc/hosts  （修改完要重启网络）
100.101.96.142 SZX1000526348
100.101.96.142 100.101.96.142 
IP               IP名

如果发现对应hostname不是-i ,而hostname命令打印的是-i

说明是没有重启网络

service network restart

