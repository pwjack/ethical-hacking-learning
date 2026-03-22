# 信息收集 - Information Gathering

## 一、信息收集概述

```
┌─────────────────────────────────────────────────────────────┐
│            信息收集是渗透测试的第一步，也是最关键的一步        │
├─────────────────────────────────────────────────────────────┤
│ 目标: 尽可能多地收集目标系统的信息                           │
│ 原则: 被动收集优先，主动收集谨慎                             │
│ 范围: 域名、IP、员工、技术栈、业务信息等                     │
└─────────────────────────────────────────────────────────────┘
```

### 信息收集分类

```
┌──────────────────┬───────────────────────────────────────────┐
│ 被动信息收集      │ 不直接接触目标系统，通过第三方获取信息     │
│                  │ 例: WHOIS、搜索引擎、社交媒体              │
├──────────────────┼───────────────────────────────────────────┤
│ 主动信息收集      │ 直接与目标系统交互                        │
│                  │ 例: 端口扫描、服务探测、目录枚举           │
└──────────────────┴───────────────────────────────────────────┘
```

## 二、被动信息收集

### 2.1 WHOIS 查询

```bash
whois example.com

whois 192.168.1.1

whois -h whois.apnic.net 192.168.1.1
```

**获取信息**:
- 注册人信息
- 联系邮箱
- 注册商
- DNS服务器
- 注册时间

### 2.2 DNS 信息收集

```bash
dig example.com

dig @8.8.8.8 example.com

dig example.com ANY

dig example.com MX

dig example.com TXT

dig -x 192.168.1.1

dig example.com +short

dig example.com AXFR @ns1.example.com
```

```bash
nslookup example.com

nslookup -type=mx example.com

nslookup -type=txt example.com
```

```bash
host example.com

host -t mx example.com

host -t ns example.com
```

### 2.3 子域名枚举

```bash
sublist3r -d example.com -o subdomains.txt

subfinder -d example.com -o subdomains.txt

amass enum -d example.com

assetfinder --subs-only example.com
```

**在线工具**:
- VirusTotal
- SecurityTrails
- Shodan
- Censys
- crt.sh (证书透明度日志)

### 2.4 搜索引擎技巧 (Google Dorks)

```
基础语法:
site:example.com              # 限制搜索范围
inurl:admin                   # URL中包含admin
intitle:"index of"            # 标题包含"index of"
filetype:pdf                  # 文件类型
ext:sql                       # 扩展名
cache:example.com             # 缓存页面

常用Dorks:
site:example.com intitle:"admin login"
site:example.com inurl:wp-admin
site:example.com filetype:env
site:example.com filetype:log
site:example.com "password"
site:example.com intitle:"index of" "parent directory"
inurl:".git" intitle:"Index of /"
filetype:sql "insert into" -site:github.com
intitle:"phpinfo()" + "PHP Version"
```

### 2.5 社交媒体情报 (OSINT)

```
LinkedIn: 员工信息、职位、技术栈
Twitter: 公司动态、技术讨论
GitHub: 代码泄露、敏感信息
Facebook/Instagram: 员工信息、办公环境
```

**工具**:
```bash
theHarvester -d example.com -b all

maltego

sherlock username

socialscan username
```

### 2.6 代码仓库搜索

```bash
# GitHub搜索
org:example password
org:example api_key
org:example AWS_SECRET
filename:credentials
extension:env DB_PASSWORD
```

**工具**:
```bash
gitrob -target example.com

gitleaks --repo-url=https://github.com/example/repo

trufflehog https://github.com/example/repo
```

### 2.7 Shodan 搜索

```
Shodan: 物联网设备搜索引擎

搜索语法:
hostname:example.com
ip:192.168.1.1
port:22
country:US
city:San Francisco
org:Amazon
product:Apache
version:2.4.49
vuln:CVE-2021-41773

示例:
hostname:example.com port:22
product:Apache country:CN
vuln:CVE-2021-44228
```

### 2.8 Censys 搜索

```
services.tls.certificate.parsed.names: example.com
services.ssh.version.version.raw: "OpenSSH 7.6"
services.http.response.html_title: "Admin"
```

### 2.9 Wayback Machine

```
查看历史网页快照
https://web.archive.org/web/*/example.com/*

发现已删除的页面和敏感信息
```

## 三、主动信息收集

### 3.1 主机发现

```bash
ping -c 4 192.168.1.1

ping -c 1 192.168.1.1 &>/dev/null && echo "Host is up"

for i in {1..254}; do ping -c 1 -W 1 192.168.1.$i &>/dev/null && echo "192.168.1.$i is up"; done
```

### 3.2 Nmap 主机发现

```bash
nmap -sn 192.168.1.0/24

nmap -sn 192.168.1.1-254

nmap -sn -PS 192.168.1.0/24

nmap -sn -PA 192.168.1.0/24

nmap -sn -PU 192.168.1.0/24

nmap -sn -PE 192.168.1.0/24

nmap -sn -PP 192.168.1.0/24

nmap -sn --disable-arp-ping 192.168.1.0/24

nmap -sn -R 192.168.1.0/24
```

### 3.3 端口扫描

#### Nmap 基础扫描

```bash
nmap 192.168.1.1

nmap -F 192.168.1.1

nmap -p- 192.168.1.1

nmap -p 22,80,443 192.168.1.1

nmap -p 1-1000 192.168.1.1

nmap -p U:53,111,137,T:21-25,80,139,8080 192.168.1.1

nmap --top-ports 100 192.168.1.1

nmap -r 192.168.1.1
```

#### 扫描技术

```bash
nmap -sS 192.168.1.1

nmap -sT 192.168.1.1

nmap -sU 192.168.1.1

nmap -sA 192.168.1.1

nmap -sN 192.168.1.1

nmap -sF 192.168.1.1

nmap -sX 192.168.1.1

nmap -sM 192.168.1.1

nmap -sI zombie_host 192.168.1.1
```

#### SYN 扫描原理

```
客户端                          服务器
   │                              │
   │──── SYN ────────────────────>│ 端口开放
   │<─── SYN/ACK ─────────────────│
   │──── RST ────────────────────>│ (不完成连接)
   
   │──── SYN ────────────────────>│ 端口关闭
   │<─── RST ─────────────────────│
```

#### 服务版本探测

```bash
nmap -sV 192.168.1.1

nmap -sV --version-intensity 5 192.168.1.1

nmap -sV --version-light 192.168.1.1

nmap -sV --version-all 192.168.1.1
```

#### 操作系统探测

```bash
nmap -O 192.168.1.1

nmap -O --osscan-guess 192.168.1.1

nmap -A 192.168.1.1
```

#### 脚本扫描

```bash
nmap --script=default 192.168.1.1

nmap --script=vuln 192.168.1.1

nmap --script=auth 192.168.1.1

nmap --script=brute 192.168.1.1

nmap --script=http-* -p 80 192.168.1.1

nmap --script=smb-vuln* -p 445 192.168.1.1

nmap --script=ssl-* -p 443 192.168.1.1

nmap --script "safe and default" 192.168.1.1
```

#### 输出格式

```bash
nmap -oN output.txt 192.168.1.1

nmap -oX output.xml 192.168.1.1

nmap -oG output.gnmap 192.168.1.1

nmap -oA output 192.168.1.1

nmap -v 192.168.1.1

nmap -d 192.168.1.1

nmap --open 192.168.1.1
```

#### 性能优化

```bash
nmap -T0 192.168.1.1
nmap -T1 192.168.1.1
nmap -T2 192.168.1.1
nmap -T3 192.168.1.1
nmap -T4 192.168.1.1
nmap -T5 192.168.1.1

nmap --min-rate 1000 192.168.1.1

nmap --max-rate 100 192.168.1.1

nmap --min-hostgroup 50 192.168.1.0/24

nmap --max-retries 2 192.168.1.1

nmap --host-timeout 30m 192.168.1.1
```

#### 规避技术

```bash
nmap -f 192.168.1.1

nmap -D RND:10 192.168.1.1

nmap -D decoy1,decoy2,ME 192.168.1.1

nmap -S spoofed_ip 192.168.1.1

nmap -e eth0 192.168.1.1

nmap --source-port 53 192.168.1.1

nmap --data-length 50 192.168.1.1

nmap --badsum 192.168.1.1

nmap -sT -Pn --source-port 53 -f 192.168.1.1
```

### 3.4 Masscan 快速扫描

```bash
masscan -p1-65535 192.168.1.0/24 --rate=10000

masscan -p80,443,22 192.168.1.0/24

masscan -p1-65535 192.168.1.0/24 -oL output.txt

masscan -p1-65535 192.168.1.0/24 --banners
```

### 3.5 服务指纹识别

```bash
nmap -sV --version-intensity 5 192.168.1.1

banner grab:
nc -v 192.168.1.1 80
telnet 192.168.1.1 80

openssl s_client -connect 192.168.1.1:443
```

### 3.6 Web 信息收集

#### 目录枚举

```bash
dirb http://example.com /usr/share/wordlists/dirb/common.txt

dirb http://example.com -X .php,.txt,.bak

gobuster dir -u http://example.com -w /usr/share/wordlists/dirb/common.txt

gobuster dir -u http://example.com -w wordlist.txt -x php,txt,html

gobuster dir -u http://example.com -w wordlist.txt -t 50

feroxbuster -u http://example.com -w wordlist.txt

ffuf -u http://example.com/FUZZ -w wordlist.txt

ffuf -u http://example.com/FUZZ -w wordlist.txt -mc 200,301,302

ffuf -u http://example.com -H "Host: FUZZ.example.com" -w subdomains.txt
```

#### Web 指纹识别

```bash
whatweb http://example.com

whatweb -v http://example.com

wappalyzer

builtwith http://example.com

nikto -h http://example.com

wpscan --url http://example.com

joomscan -u http://example.com
```

#### CMS 识别

```bash
wpscan --url http://example.com --enumerate u

wpscan --url http://example.com --enumerate p

wpscan --url http://example.com --enumerate t

wpscan --url http://example.com --password-attack wp-login -U admin -P passwords.txt

droopescan scan drupal -u http://example.com

joomscan -u http://example.com
```

### 3.7 SMB 枚举

```bash
nmap --script=smb-enum-shares -p445 192.168.1.1

nmap --script=smb-enum-users -p445 192.168.1.1

nmap --script=smb-os-discovery -p445 192.168.1.1

enum4linux -a 192.168.1.1

enum4linux -U 192.168.1.1

enum4linux -S 192.168.1.1

smbclient -L //192.168.1.1 -N

smbclient //192.168.1.1/share -U username

crackmapexec smb 192.168.1.0/24

crackmapexec smb 192.168.1.1 -u users.txt -p passwords.txt
```

### 3.8 SNMP 枚举

```bash
snmpwalk -v2c -c public 192.168.1.1

snmpwalk -v2c -c public 192.168.1.1 1.3.6.1.2.1.1

snmpwalk -v2c -c public 192.168.1.1 1.3.6.1.4.1.77.1.2.25

snmp-check 192.168.1.1

onesixtyone -c community.txt 192.168.1.1

nmap -sU -p161 --script=snmp-info 192.168.1.1

nmap -sU -p161 --script=snmp-brute 192.168.1.1
```

### 3.9 LDAP 枚举

```bash
nmap -p389 --script ldap-search 192.168.1.1

ldapsearch -x -H ldap://192.168.1.1 -b "dc=example,dc=com"

ldapsearch -x -H ldap://192.168.1.1 -b "dc=example,dc=com" "(objectClass=person)"

windapsearch -d example.com -U
```

### 3.10 邮件服务器枚举

```bash
nmap --script smtp-enum-users -p25 192.168.1.1

smtp-user-enum -M VRFY -U users.txt -t 192.168.1.1

smtp-user-enum -M EXPN -U users.txt -t 192.168.1.1

smtp-user-enum -M RCPT -U users.txt -t 192.168.1.1
```

## 四、信息整理与分析

### 4.1 信息收集清单

```
[ ] 域名信息
    [ ] 主域名
    [ ] 子域名
    [ ] DNS记录
    [ ] WHOIS信息

[ ] IP信息
    [ ] IP段
    [ ] CDN/WAF
    [ ] 托管商

[ ] 端口与服务
    [ ] 开放端口
    [ ] 服务版本
    [ ] 操作系统

[ ] Web信息
    [ ] Web服务器
    [ ] CMS类型
    [ ] 技术栈
    [ ] 目录结构

[ ] 人员信息
    [ ] 员工姓名
    [ ] 邮箱格式
    [ ] 职位信息

[ ] 其他
    [ ] 历史漏洞
    [ ] 代码泄露
    [ ] 敏感文件
```

### 4.2 常用工具汇总

```
被动收集:
- whois, dig, nslookup
- theHarvester
- sublist3r, subfinder, amass
- Shodan, Censys
- Google Dorks
- Wayback Machine

主动收集:
- nmap
- masscan
- dirb, gobuster, feroxbuster, ffuf
- nikto
- whatweb
- wpscan
- enum4linux
- crackmapexec
```

## 五、实践练习

### 练习1：完整信息收集流程

```bash
#!/bin/bash
TARGET="example.com"

echo "[*] WHOIS Information"
whois $TARGET > whois.txt

echo "[*] DNS Information"
dig $TARGET ANY > dns.txt

echo "[*] Subdomain Enumeration"
subfinder -d $TARGET -o subdomains.txt
amass enum -d $TARGET >> subdomains.txt
sort -u subdomains.txt -o subdomains.txt

echo "[*] Port Scanning"
nmap -iL subdomains.txt -sS -sV -O -oA nmap_scan

echo "[*] Web Enumeration"
cat subdomains.txt | while read subdomain; do
    whatweb http://$subdomain >> web_info.txt
done
```

### 练习2：快速端口扫描

```bash
nmap -sS -sV -O -T4 -p- --open -oA full_scan target_ip
```

### 练习3：子域名接管检测

```bash
subfinder -d example.com -silent | httpx -silent | nuclei -t takeovers/
```

## 下一步学习

1. 学习漏洞扫描工具 (Nessus, OpenVAS)
2. 深入学习 Nmap 脚本编写
3. 学习自动化信息收集框架
4. 了解威胁情报收集
