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