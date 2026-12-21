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
```bash
  D:\webtool    python .\Dirsearch\dirsearch.py -u http://clon3.dsz/
D:\webtool\Dirsearch\lib\core\installation.py:24: UserWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html. The pkg_resources package is slated for removal as early as 2025-11-30. Refrain from using this package or pin to Setuptools<81.
  import pkg_resources

  _|. _ _  _  _  _ _|_    v0.4.3
 (_||| _) (/_(_|| (_| )

Extensions: php, asp, aspx, jsp, html, htm | HTTP method: GET | Threads: 25 | Wordlist size: 12289

Target: http://clon3.dsz/

[16:42:26] Scanning:
[16:42:46] 200 -    3KB - /index.html
[16:42:56] 200 -    32B - /robots.txt
[16:42:58] 200 -   363B - /sitemap.xml

Task Completed
```

![](file-20261220164500401.png)
![](file-20261220164521094.png)
我们看一下`notes/submini/r376mqHIAsVky5EFl06w`。
![](file-20261220164627997.png)
发现服务器账号密码。`submini/r376mqHIAsVky5EFl06w`

# 提权
```bash
submini@Clon3:~$ id
uid=1000(submini) gid=1000(submini) groups=1000(submini)

submini@Clon3:~$ ls -la
total 24
drwx------ 2 submini submini 4096 Dec 19 01:27 .
drwxr-xr-x 3 root    root    4096 Dec 19 01:20 ..
-rw-r--r-- 1 submini submini  220 Mar  8  2026 .bash_logout
-rw-r--r-- 1 submini submini 3526 Mar  8  2026 .bashrc
-rw-r--r-- 1 submini submini  807 Mar  8  2026 .profile
-rw-r--r-- 1 submini submini   44 Dec 19 01:20 user.txt

submini@Clon3:~$ sudo -l
Matching Defaults entries for submini on Clon3:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin, use_pty

User submini may run the following commands on Clon3:
    (root) NOPASSWD: /usr/local/bin/photon
```
发现我们可以无密码root执行/usr/local/bin/photon。
结合web上也是放这个工具的介绍，这里应该就是提权点了,看一下大致实现：
```bash
submini@Clon3:/usr/local/bin$ cat photon
#!/bin/sh
exec /usr/bin/python3 /opt/photon/photon.py "$@"
```
看一下，就是直接调用`/opt/photon/photon.py`
*  **`"$@"`**：把当前脚本接收到的所有参数原样传递过去，每个参数保持独立，不会因空格被拆分。

我们尝试一下工具：
```bash

```
