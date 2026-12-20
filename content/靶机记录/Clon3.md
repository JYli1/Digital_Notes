# 信息收集
```bash
┌──(kali㉿JYlover)-[~]
└─$ nmap -p- 192.168.0.187
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-20 15:04 +0800
Nmap scan report for Clon3 (192.168.0.187)
Host is up (0.0017s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 7.27 seconds
```
存在80，所以去打web。
发现跳转了`http://clon3.dsz`但是没反应，所以添加一下host解析
![](file-20261220163638387.png)
![](file-20261220163701861.png)
# web渗透
首页就是一个`Photon`工具的帮助手册，介绍基本用法的。
扫一下目录：

