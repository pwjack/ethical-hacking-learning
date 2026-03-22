# 网络基础 - Network Fundamentals

> **macOS 读者**：本机终端与 Kali/Linux 有差异（网卡名多为 `en0` 而非 `eth0`，`ss`/`ip` 可能不可用）。请先阅读 [`../01-introduction/macos-setup-for-learners.md`](../01-introduction/macos-setup-for-learners.md)；**Nmap 扫描、与教材一致的练习**建议在 **Kali 虚拟机**里做。

## 一、OSI 七层模型

```
┌─────────────────────────────────────────────────────┐
│ 第7层 │ 应用层 (Application)    │ HTTP, FTP, DNS   │
├─────────────────────────────────────────────────────┤
│ 第6层 │ 表示层 (Presentation)   │ SSL/TLS, JPEG    │
├─────────────────────────────────────────────────────┤
│ 第5层 │ 会话层 (Session)        │ NetBIOS, RPC     │
├─────────────────────────────────────────────────────┤
│ 第4层 │ 传输层 (Transport)      │ TCP, UDP         │
├─────────────────────────────────────────────────────┤
│ 第3层 │ 网络层 (Network)        │ IP, ICMP, ARP    │
├─────────────────────────────────────────────────────┤
│ 第2层 │ 数据链路层 (Data Link)  │ Ethernet, MAC    │
├─────────────────────────────────────────────────────┤
│ 第1层 │ 物理层 (Physical)       │ 网线, 光纤, WiFi │
└─────────────────────────────────────────────────────┘
```

## 二、TCP/IP 协议栈（四层模型）

```
┌────────────────────────────────────┐
│ 应用层    │ HTTP, HTTPS, SSH, DNS │
├────────────────────────────────────┤
│ 传输层    │ TCP (可靠), UDP (快速)│
├────────────────────────────────────┤
│ 网络层    │ IP, ICMP, ARP         │
├────────────────────────────────────┤
│ 网络接口层│ Ethernet, WiFi        │
└────────────────────────────────────┘
```

## 三、TCP 三次握手（重要！）

```
客户端                              服务器
   │                                  │
   │────── SYN ──────────────────────>│  第1次：请求建立连接
   │        (seq=x)                   │
   │                                  │
   │<───── SYN+ACK ───────────────────│  第2次：确认并请求
   │        (seq=y, ack=x+1)          │
   │                                  │
   │────── ACK ──────────────────────>│  第3次：确认建立
   │        (seq=x+1, ack=y+1)        │
   │                                  │
   │====== 连接建立成功 ==============│
```

**安全意义**：SYN Flood 攻击就是利用三次握手漏洞，只发送 SYN 不发送最后的 ACK

## 四、TCP 四次挥手

```
客户端                              服务器
   │                                  │
   │────── FIN ──────────────────────>│  第1次：请求关闭
   │                                  │
   │<───── ACK ───────────────────────│  第2次：确认请求
   │                                  │
   │<───── FIN ───────────────────────│  第3次：服务器请求关闭
   │                                  │
   │────── ACK ──────────────────────>│  第4次：确认关闭
   │                                  │
   │====== 连接关闭 ==================│
```

## 五、常见端口（必须记住！）

| 端口 | 协议 | 说明 | 安全关注 |
|------|------|------|----------|
| 20/21 | FTP | 文件传输 | 明文传输，易被嗅探 |
| 22 | SSH | 安全远程登录 | 暴力破解目标 |
| 23 | Telnet | 远程登录 | 明文传输，极不安全 |
| 25 | SMTP | 邮件发送 | 垃圾邮件、伪造邮件 |
| 53 | DNS | 域名解析 | DNS劫持、DNS隧道 |
| 80 | HTTP | 网页浏览 | 中间人攻击 |
| 110 | POP3 | 邮件接收 | 明文传输 |
| 143 | IMAP | 邮件接收 | 明文传输 |
| 443 | HTTPS | 安全网页 | SSL/TLS安全 |
| 445 | SMB | Windows文件共享 | 勒索病毒传播端口 |
| 3389 | RDP | Windows远程桌面 | 暴力破解目标 |
| 3306 | MySQL | 数据库 | SQL注入、弱密码 |
| 5432 | PostgreSQL | 数据库 | SQL注入、弱密码 |
| 6379 | Redis | 缓存数据库 | 未授权访问 |
| 8080 | HTTP代理 | Web代理/应用 | Web漏洞 |
| 27017 | MongoDB | NoSQL数据库 | 未授权访问 |

## 六、IP地址基础

### IPv4 地址格式
```
示例: 192.168.1.100
格式: 4个字节，每个字节0-255

私有IP地址范围（不能在公网路由）：
- A类: 10.0.0.0 - 10.255.255.255
- B类: 172.16.0.0 - 172.31.255.255
- C类: 192.168.0.0 - 192.168.255.255

特殊IP地址：
- 127.0.0.1    本地回环地址
- 0.0.0.0      所有网络接口
- 255.255.255.255 广播地址
```

### 子网掩码
```
IP:     192.168.1.100
掩码:   255.255.255.0   (/24)
网络ID: 192.168.1.0
主机ID: 0.0.0.100
可用主机: 192.168.1.1 - 192.168.1.254 (254个)

CIDR表示法:
/24 = 255.255.255.0   (256个地址)
/16 = 255.255.0.0     (65536个地址)
/8  = 255.0.0.0       (16777216个地址)
```

## 七、常用网络命令

### ping - 测试连通性
```bash
ping 8.8.8.8           # 测试与Google DNS的连通性
ping -c 4 google.com   # 发送4个包后停止（Linux / macOS 通用）
```

### traceroute - 追踪路由
```bash
traceroute google.com  # 显示数据包经过的路由（macOS / Linux 一般均有）
```

### netstat - 网络状态
```bash
netstat -an           # 显示所有连接
netstat -tuln         # 显示监听的TCP/UDP端口
netstat -p            # 显示进程信息
```

### ss - 现代版 netstat（Linux 常见；macOS 通常无此命令）
```bash
ss -tuln              # 显示监听端口
ss -s                 # 显示统计摘要
```

**macOS 本机替代**：查看监听端口可用 `lsof -nP -iTCP -sTCP:LISTEN`，或 `netstat -an -p tcp | grep LISTEN`。

### nmap - 端口扫描（黑客必备！）
```bash
nmap -sn 192.168.1.0/24          # Ping 扫描，发现存活主机（旧写法 -sP 已弃用）
nmap -sS 192.168.1.100         # SYN 半开扫描（通常需 root：sudo nmap -sS …）
nmap -sV 192.168.1.100         # 探测服务版本
nmap -O 192.168.1.100          # 探测操作系统
nmap -A 192.168.1.100          # 全面扫描
nmap -p 22,80,443 192.168.1.100 # 扫描指定端口
```

**macOS**：可用 `brew install nmap`；`-sS`、部分扫描类型需 `sudo`。与笔记完全一致的选项建议在 **Kali 虚拟机**中练习。

### tcpdump - 抓包分析
```bash
# Linux / Kali：网卡常为 eth0
tcpdump -i eth0 port 80
tcpdump -i eth0 host 192.168.1.100
tcpdump -w capture.pcap

# macOS：先 ifconfig 看接口名（Wi‑Fi 多为 en0），抓包一般需 sudo
sudo tcpdump -i en0 port 80 -w http.pcap
```

### curl - HTTP请求
```bash
curl http://example.com          # GET请求
curl -X POST http://example.com  # POST请求
curl -H "Content-Type: application/json" http://example.com  # 自定义头
curl -v http://example.com       # 显示详细信息
```

## 八、DNS 解析过程

```
浏览器输入 www.example.com
         │
         ▼
┌─────────────────┐
│ 本地DNS缓存检查  │ ← 浏览器缓存、系统缓存、hosts文件
└────────┬────────┘
         │ 未找到
         ▼
┌─────────────────┐
│ 递归DNS服务器    │ ← 通常是ISP提供的DNS（如8.8.8.8）
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 根DNS服务器      │ ← 返回 .com 的顶级域名服务器地址
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ .com顶级域名服务器│ ← 返回 example.com 的权威DNS地址
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 权威DNS服务器    │ ← 返回 www.example.com 的IP地址
└────────┬────────┘
         │
         ▼
    返回IP给客户端
```

## 九、HTTP 协议基础

### HTTP 请求结构
```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```

### HTTP 响应结构
```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
Set-Cookie: session=xyz789

<!DOCTYPE html>
<html>...</html>
```

### 常见HTTP状态码
```
2xx 成功
  200 OK - 请求成功
  201 Created - 资源创建成功

3xx 重定向
  301 Moved Permanently - 永久重定向
  302 Found - 临时重定向
  304 Not Modified - 缓存有效

4xx 客户端错误
  400 Bad Request - 请求格式错误
  401 Unauthorized - 未认证
  403 Forbidden - 禁止访问
  404 Not Found - 资源不存在
  405 Method Not Allowed - 方法不允许

5xx 服务器错误
  500 Internal Server Error - 服务器内部错误
  502 Bad Gateway - 网关错误
  503 Service Unavailable - 服务不可用
```

## 十、实践练习

### 练习1：发现局域网设备
```bash
# 1. 查看本机IP
ifconfig  # macOS/Linux
ipconfig  # Windows

# 2. 扫描局域网
nmap -sn 192.168.1.0/24

# 3. 找到目标后扫描端口
nmap -sV <目标IP>
```

### 练习2：分析HTTP流量
```bash
# 使用tcpdump抓包
sudo tcpdump -i any port 80 -w http.pcap

# 然后用浏览器访问网站，停止后用Wireshark分析
```

### 练习3：DNS查询
```bash
# 使用dig查询
dig google.com
dig @8.8.8.8 google.com  # 指定DNS服务器

# 使用nslookup
nslookup google.com
```

## 下一步学习

1. 安装 Wireshark 进行图形化抓包分析
2. 学习 HTTP/HTTPS 协议深入
3. 了解常见网络攻击（ARP欺骗、DNS劫持等）
