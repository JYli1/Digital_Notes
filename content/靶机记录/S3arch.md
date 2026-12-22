# 信息收集
```bash
┌──(kali㉿JYlover)-[~]
└─$ nmap -p- 10.141.30.42
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-22 17:02 +0800
Nmap scan report for bogon (10.141.30.42)
Host is up (0.0091s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 26.92 seconds
```
去看web

# web渗透
访问：
![](file-20261222170926691.png)
一个搜索服务，但是搜什么都没有，SQL，XSS，SSTI都没有且秒级响应看不出问题。

尝试目录扫描：
```bash
  D:\webtool\Dirsearch    python .\dirsearch.py -u http://10.141.30.42/
D:\webtool\Dirsearch\lib\core\installation.py:24: UserWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html. The pkg_resources package is slated for removal as early as 2025-11-30. Refrain from using this package or pin to Setuptools<81.
  import pkg_resources

  _|. _ _  _  _  _ _|_    v0.4.3
 (_||| _) (/_(_|| (_| )

Extensions: php, asp, aspx, jsp, html, htm | HTTP method: GET | Threads: 25 | Wordlist size: 12289

Target: http://10.141.30.42/

[17:19:41] Scanning:
```
一直卡死。
浏览器尝试任意目录也是卡死状态。
我们尝试wireshark抓包，追踪http流：
![](file-20261222200107042.png)
AI分析。
![](file-20261222200303728.png)
看到是连接一直每断，应该是一个陷阱，会一直保持http连接并且持续发送流量。
但是注意到他是会放回响应头的，只是body一直在吐，所以我们可以只探测请求头就立马主动断开连接
叫AI写个脚本跑吧：
发现居然有一个shell.php后门。我们尝试访问：
![](file-20261222205824590.png)成功拿到shell权限，我们反弹一下shell，发现用kali来做很方便，不用记命令了：
![](file-20261222210233128.png)
记得最好嵌套一层`bash -c`再编码一下，不然容易出一些小问题。

