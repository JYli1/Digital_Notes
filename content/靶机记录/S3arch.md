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
我们尝试wireshark抓包，追踪http流（模拟，这里由于虚拟机是桥接的网络直接抓包抓不到，所以使用了VitraulBox自带的命令行工具`VBoxManage`来抓包，具体使用方法可以问一下AI）：
![](file-20261222200107042.png)
AI分析。
![](file-20261222200303728.png)
看到是连接一直没断，应该是一个陷阱，会一直保持http连接并且持续发送流量。
但是注意到他是会返回响应头的，只是body一直在吐，所以我们可以只探测请求头就立马主动断开连接
叫AI写个脚本跑吧：
![](file-20261223120033714.png)
好像是由于apache的限制，一个进程就算直接断开也需要休眠几秒，所以速度太快会把线程池打满，不得不限速。
发现居然有一个shell.php后门。我们尝试访问：
![](file-20261222205824590.png)成功拿到shell权限，我们反弹一下shell，发现用Yakit来做很方便，不用记命令了：
![](file-20261222210233128.png)
记得最好嵌套一层`bash -c`再编码一下，不然容易出一些小问题。

# 横向hyj
看一眼web文件：
```bash
www-data@S3arch:/var/www/html$ cat config.php 
<?php
// S3arch index service — runtime configuration
// Managed by ops; do not commit changes to this file.

define('S3ARCH_VERSION', '0.4.2');

$S3ARCH_DB = [
    'dsn'  => 'mysql:host=127.0.0.1;dbname=s3arch',
    'user' => 'hyj',
    'pass' => '7reFHgz7j0mZ5dC4uEav',
];

$S3ARCH_CACHE = '/var/cache/s3arch';
```
发现一个新用户的登录凭证，ssh上去：
![](file-20261222210806619.png)
`flag{user-ec81f540d6beb1ee639dc5cc853d977d}`
# 提权
```bash
hyj@S3arch:~$ cat notes.txt
S3arch box notes
----------------
- index snapshot script: /opt/s3arch/bin/snapshot.sh (ops runs it, don't touch)
- s3arch-helper: sudo -l says I can run it, but it only reports a license error
- root password was rotated by ops; I saved a copy in /var/backups/s3arch/root_credential.bak
- web config: /var/www/html/config.php
```
* `/opt/s3arch/bin/snapshot.sh`以root执行
* root密码在： `/var/backups/s3arch/root_credential.bak`
那就看看备份密码：
![](file-20261222211200759.png)
是假密码，那还是看sudo -l吧
```bash
hyj@S3arch:~$ sudo -l
Matching Defaults entries for hyj on S3arch:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin, use_pty

User hyj may run the following commands on S3arch:
    (root) NOPASSWD: /usr/local/bin/s3arch-helper
    
hyj@S3arch:/usr/local/bin$ ./s3arch-helper
S3arch index helper 1.2.3
Checking license...
License check failed: /etc/s3arch/license.key not found
Contact ops@S3arch.local for a valid license.
```
确实像上面说的报证书错误。
最后是爆破出来了root密码1234567890
![](file-20261222213224869.png)
`flag{root-c6f872d1b72896e4cab49e4f07c9eeaf}`
# 复盘
看了群主的wp，果然是有陷阱，但是还不止是会保持连接
看到 `_missing.php`：
```php
<?php
// S3arch edge routing (soft 404 handling)
$path = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/';
$method = $_SERVER['REDIRECT_REQUEST_METHOD'] ?? ($_SERVER['REQUEST_METHOD'] ?? 'GET');

// Cheap responses for probing and browser bookkeeping
if ($method === 'HEAD' || $path === '/favicon.ico') {
    header('Content-Type: text/html; charset=utf-8');
    exit;
}

// Randomized calibration-style lookups (<word><sep><word>): compressed edge page.
if (preg_match('/[_-]/', $path)) {
    header('Content-Type: text/html; charset=utf-8');
    header('Content-Encoding: gzip');
    readfile('/opt/s3arch/soft404.gz');
    exit;
}

// Everything else: hold the connection open.
@set_time_limit(0);
while (ob_get_level() > 0) { ob_end_clean(); }
header('Content-Type: text/plain; charset=utf-8');
echo ' ';
flush();
while (!connection_aborted()) {
    sleep(4);
    echo ' ';
    flush();
}
```
会匹配url中的路径，如果是包含 `_`/`-` 的话会返回一个gz压缩包。
除此之外任何路径都会休眠4秒输出一个空格。一直循环，所以才保持一直连接，就是为了反制dirsearch这类扫描器。

另外如果HTTP方法是HEAD的话就可以立马退出，也就是说如果我们用HEAD方法去扫还是可以扫的。
所以说最快速的方法就是用dirsearch指定HEAD方法去扫

我这里选择了GET方法，请求之后获取http响应头立马断开也是可以的，但是由于：
这里会有一个prefork worker 池的限制，导致即使我们断开连接他每个进程也需要休眠4s，所以理论上如果设定是超长时间sleep，那就算是这种方法也不行了，只能用HEAD方法爆破了。
## HEAD方法扫描
![](file-20261223205414900.png)
这就比较轻松的扫出来了。

## 思路反推
这里我一直很好奇，这怎么能够想到会去用HEAD方法的呢？所以去了解了一下HEAD方法是什么。
HEAD方法其实和GET是几乎一样的，唯一不同的就是HEAD只返回http请求头，而不返回请求体。
这里应该是为了模拟实战中遇到类似超大请求体拖慢扫描时间，可以选择HEAD方法

这其实就是我上面那个思路，获取到请求头之后就断开连接
那我们会想如果去掉：
```bash
if ($method === 'HEAD' || $path === '/favicon.ico') {
    header('Content-Type: text/html; charset=utf-8');
    exit;
}
```
的话，是不是也可以用HEAD扫呢，毕竟她获取到头就会自己断开了。

实践证明不行：
1. 还是上面我这个方法的问题，就算HEAD会直接获取到响应头就断开，apache也会持续执行直到脚本执行结束，也就是休眠4s以后，否则连接池会被打满
2. 在这个题目中，如果不主动断开连接根本都收不到响应头：
* 对于GET，由于响应体可以用 chunked 流式发出，所以就算body一直发它也可以先获取响应头之后再慢慢接收响应体
* 对于HEAD，它本身就只需要响应头，没有chunked的概念，所以如果一直在发响应体，没有`exit`，那就会一直缓存在服务器中
	所以会发现直接用GET反而会得到响应头，而HEAD不会有。因此HEAD还是需要手动断开连接。


