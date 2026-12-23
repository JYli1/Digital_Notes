# 信息收集
```bash
┌──(kali㉿JYlover)-[~]
└─$ nmap -p- 10.141.30.254
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-23 09:37 +0800
Nmap scan report for bogon (10.141.30.254)
Host is up (0.0014s latency).
Not shown: 65532 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 1 IP address (1 host up) scanned in 7.50 seconds
```

# web
![](file-20261223094204741.png)
直接给出了密码，打上了模糊直接查看源码
![](file-20261223094302903.png)
按照提示下载工具即可登录
```bash
┌──(kali㉿JYlover)-[~/tmp]
└─$ wget http://10.141.30.254/Onlin3Client
--2026-12-23 09:39:23--  http://10.141.30.254/Onlin3Client
Connecting to 172.26.224.1:7890... connected.
Proxy request sent, awaiting response... 200 OK
Length: 915208 (894K) [application/octet-stream]
Saving to: ‘Onlin3Client’

Onlin3Client                                   100%[====================================================================================================>] 893.76K  --.-KB/s    in 0.01s

2026-12-23 09:39:23 (70.5 MB/s) - ‘Onlin3Client’ saved [915208/915208]

┌──(kali㉿JYlover)-[~/tmp]
└─$ ls
exp.py  Onlin3Client
┌──(kali㉿JYlover)-[~/tmp]
└─$ chmod +x Onlin3Client
┌──(kali㉿JYlover)-[~/tmp]
└─$ sudo nano /etc/hosts
┌──(kali㉿JYlover)-[~/tmp]
└─$ ./Onlin3Client
接入密码:
Onlin3 接入客户端 v1.0.3
[*] 连接 onlin3.dsz:8443 ...
[*] 认证成功 · 主机 #1 已上线

[Onlin3] 已上线 · 主机 #1 · 会话身份 fsight
fsight@Onlin3:~$ ls
README.txt  user.txt
fsight@Onlin3:~$ cat user.txt
flag{user-ae096382fa21c14af9bd9c9895cba693}
```
`flag{user-ae096382fa21c14af9bd9c9895cba693}`
# 