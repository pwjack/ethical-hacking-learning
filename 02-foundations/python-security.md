# Python 安全编程 - Python for Security

## 一、为什么选择 Python？

```
┌─────────────────────────────────────────────────────────────┐
│              Python 是安全领域的首选编程语言                  │
├─────────────────────────────────────────────────────────────┤
│ ✓ 语法简洁 - 代码可读性强，开发效率高                        │
│ ✓ 库丰富 - 大量安全相关库（requests, scapy, pwntools等）     │
│ ✓ 跨平台 - Linux/Windows/macOS 都能运行                     │
│ ✓ 社区活跃 - 大量安全工具和脚本参考                          │
│ ✓ 快速原型 - 适合快速开发和测试渗透思路                      │
└─────────────────────────────────────────────────────────────┘
```

## 二、环境搭建

### 安装 Python

```bash
# Kali Linux / Ubuntu
sudo apt install python3 python3-pip

# 验证安装
python3 --version
pip3 --version

# 创建虚拟环境（推荐）
python3 -m venv security-env
source security-env/bin/activate
```

### 安装安全相关库

```bash
pip install requests          # HTTP请求
pip install beautifulsoup4    # HTML解析
pip install scapy             # 网络包处理
pip install pwntools          # CTF/漏洞利用
pip install paramiko          # SSH库
pip install pycryptodome      # 密码学
pip install impacket          # 网络协议
pip install python-nmap       # Nmap封装
```

## 三、Python 基础语法

### 变量与数据类型

```python
name = "hacker"               # 字符串
age = 25                      # 整数
score = 95.5                  # 浮点数
is_hacker = True              # 布尔值
skills = ["python", "linux"]  # 列表
tools = {"scan": "nmap"}      # 字典
ports = (22, 80, 443)         # 元组

print(f"Name: {name}, Age: {age}")
```

### 字符串操作

```python
text = "Hello, Hacker!"

text.lower()                  # 转小写
text.upper()                  # 转大写
text.strip()                  # 去除首尾空格
text.split(",")               # 分割
",".join(['a', 'b'])          # 连接
text.replace("Hacker", "Security")  # 替换
text.startswith("Hello")      # 判断开头
text.endswith("!")            # 判断结尾
"hack" in text                # 包含判断

text[0:5]                     # 切片: "Hello"
text[::-1]                    # 反转: "!rekcaH ,olleH"
```

### 列表操作

```python
ports = [22, 80, 443]

ports.append(3306)            # 添加元素
ports.extend([8080, 8443])    # 扩展列表
ports.insert(0, 21)           # 插入元素
ports.remove(80)              # 删除元素
ports.pop()                   # 弹出最后一个
ports.pop(0)                  # 弹出第一个
ports.index(443)              # 查找索引
ports.sort()                  # 排序
ports.reverse()               # 反转

[port for port in ports if port < 1000]  # 列表推导式
```

### 字典操作

```python
target = {
    "ip": "192.168.1.100",
    "ports": [22, 80, 443],
    "os": "Linux"
}

target["ip"]                  # 获取值
target.get("hostname", "unknown")  # 安全获取
target.keys()                 # 所有键
target.values()               # 所有值
target.items()                # 键值对
target.update({"status": "up"})    # 更新
del target["os"]              # 删除

for key, value in target.items():
    print(f"{key}: {value}")
```

### 条件与循环

```python
if 22 in ports:
    print("SSH is open")
elif 80 in ports:
    print("HTTP is open")
else:
    print("No known ports open")

for port in ports:
    print(f"Scanning port {port}")

for i in range(1, 256):
    print(f"192.168.1.{i}")

while True:
    result = scan()
    if result:
        break
```

### 函数定义

```python
def scan_port(ip, port, timeout=5):
    import socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    result = sock.connect_ex((ip, port))
    sock.close()
    return result == 0

def scan_ports(ip, ports):
    open_ports = []
    for port in ports:
        if scan_port(ip, port):
            open_ports.append(port)
    return open_ports

open_ports = scan_ports("192.168.1.1", [22, 80, 443])
print(f"Open ports: {open_ports}")
```

### 异常处理

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
except Exception as e:
    print(f"Error: {e}")
finally:
    print("Cleanup")

with open("file.txt", "r") as f:
    content = f.read()
```

### 文件操作

```python
with open("targets.txt", "r") as f:
    targets = f.read().splitlines()

with open("results.txt", "w") as f:
    f.write("Scan results\n")

with open("data.txt", "a") as f:
    f.write("Append this line\n")

import os
os.path.exists("/etc/passwd")
os.path.isfile("/etc/passwd")
os.path.isdir("/etc")
os.listdir("/tmp")
```

## 四、网络编程

### Socket 编程

```python
import socket

def port_scan(ip, port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((ip, port))
        sock.close()
        return result == 0
    except:
        return False

def banner_grab(ip, port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(2)
        sock.connect((ip, port))
        sock.send(b"HEAD / HTTP/1.0\r\n\r\n")
        banner = sock.recv(1024)
        sock.close()
        return banner.decode().strip()
    except:
        return None

if port_scan("192.168.1.1", 80):
    print("Port 80 is open")
    banner = banner_grab("192.168.1.1", 80)
    print(f"Banner: {banner}")
```

### 简单端口扫描器

```python
import socket
import threading
from queue import Queue

def scan_port(ip, port, results):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((ip, port))
        if result == 0:
            try:
                service = socket.getservbyport(port)
            except:
                service = "unknown"
            results.append((port, service))
        sock.close()
    except:
        pass

def port_scanner(ip, start_port=1, end_port=1024):
    results = []
    threads = []
    
    for port in range(start_port, end_port + 1):
        t = threading.Thread(target=scan_port, args=(ip, port, results))
        threads.append(t)
        t.start()
    
    for t in threads:
        t.join()
    
    results.sort()
    return results

open_ports = port_scanner("192.168.1.1", 1, 100)
for port, service in open_ports:
    print(f"Port {port}: {service}")
```

### HTTP 请求

```python
import requests

response = requests.get("http://example.com")
print(f"Status: {response.status_code}")
print(f"Headers: {response.headers}")
print(f"Content: {response.text[:200]}")

response = requests.post(
    "http://example.com/login",
    data={"username": "admin", "password": "admin"},
    headers={"User-Agent": "SecurityScanner"}
)

session = requests.Session()
session.cookies.set("session", "abc123")
response = session.get("http://example.com/dashboard")

proxies = {
    "http": "http://127.0.0.1:8080",
    "https": "http://127.0.0.1:8080"
}
response = requests.get("http://example.com", proxies=proxies, verify=False)
```

## 五、密码学应用

### 哈希计算

```python
import hashlib

def md5_hash(text):
    return hashlib.md5(text.encode()).hexdigest()

def sha256_hash(text):
    return hashlib.sha256(text.encode()).hexdigest()

def hash_file(filepath):
    with open(filepath, "rb") as f:
        return hashlib.sha256(f.read()).hexdigest()

print(md5_hash("password"))
print(sha256_hash("password"))
```

### Base64 编解码

```python
import base64

text = "Hello, Hacker!"
encoded = base64.b64encode(text.encode()).decode()
decoded = base64.b64decode(encoded).decode()

print(f"Encoded: {encoded}")
print(f"Decoded: {decoded}")
```

### XOR 加密

```python
def xor_encrypt(data, key):
    return bytes([d ^ key for d in data])

def xor_encrypt_string(text, key):
    return ''.join([chr(ord(c) ^ key) for c in text])

encrypted = xor_encrypt_string("secret", 0x55)
decrypted = xor_encrypt_string(encrypted, 0x55)
```

### 密码破解

```python
import hashlib

def crack_md5(hash_value, wordlist):
    with open(wordlist, "r") as f:
        for word in f:
            word = word.strip()
            if hashlib.md5(word.encode()).hexdigest() == hash_value:
                return word
    return None

hash_to_crack = "5f4dcc3b5aa765d61d8327deb882cf99"
result = crack_md5(hash_to_crack, "/usr/share/wordlists/rockyou.txt")
if result:
    print(f"Password found: {result}")
```

## 六、Web 安全脚本

### 目录扫描器

```python
import requests
import threading

def scan_directory(base_url, directory, results):
    url = f"{base_url}/{directory}"
    try:
        response = requests.get(url, timeout=3)
        if response.status_code != 404:
            results.append((url, response.status_code))
    except:
        pass

def directory_scanner(base_url, wordlist_file, threads=10):
    results = []
    
    with open(wordlist_file, "r") as f:
        directories = [line.strip() for line in f if line.strip()]
    
    for i in range(0, len(directories), threads):
        batch = directories[i:i+threads]
        thread_list = []
        for directory in batch:
            t = threading.Thread(target=scan_directory, args=(base_url, directory, results))
            thread_list.append(t)
            t.start()
        for t in thread_list:
            t.join()
    
    return sorted(results, key=lambda x: x[1])

found = directory_scanner("http://example.com", "common.txt")
for url, status in found:
    print(f"[{status}] {url}")
```

### SQL注入检测

```python
import requests

def test_sqli(url, param):
    payloads = [
        "' OR '1'='1",
        "' OR '1'='1'--",
        "' OR '1'='1'/*",
        "1' AND '1'='1",
        "1' AND '1'='2",
        "1 OR 1=1",
        "1 AND 1=1",
    ]
    
    vulnerabilities = []
    
    for payload in payloads:
        test_url = f"{url}?{param}={payload}"
        try:
            response = requests.get(test_url, timeout=5)
            if "error" in response.text.lower() or "sql" in response.text.lower():
                vulnerabilities.append(payload)
        except:
            pass
    
    return vulnerabilities

vulns = test_sqli("http://example.com/page.php", "id")
if vulns:
    print(f"Potential SQL injection found with payloads: {vulns}")
```

### XSS 检测

```python
import requests

def test_xss(url, param):
    payloads = [
        "<script>alert('XSS')</script>",
        "<img src=x onerror=alert('XSS')>",
        "<svg onload=alert('XSS')>",
        "javascript:alert('XSS')",
        "<body onload=alert('XSS')>",
    ]
    
    vulnerabilities = []
    
    for payload in payloads:
        test_url = f"{url}?{param}={payload}"
        try:
            response = requests.get(test_url, timeout=5)
            if payload in response.text:
                vulnerabilities.append(payload)
        except:
            pass
    
    return vulnerabilities
```

## 七、系统交互

### 执行系统命令

```python
import subprocess
import os

result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)

result = subprocess.run("nmap -sS 192.168.1.1", shell=True, capture_output=True, text=True)
print(result.stdout)

output = os.popen("whoami").read()
print(output.strip())
```

### 进程管理

```python
import psutil

for proc in psutil.process_iter(['pid', 'name', 'username']):
    print(f"PID: {proc.info['pid']}, Name: {proc.info['name']}, User: {proc.info['username']}")

proc = psutil.Process(1234)
print(proc.name())
print(proc.cmdline())
print(proc.connections())
```

### 文件监控

```python
import time
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

class FileChangeHandler(FileSystemEventHandler):
    def on_modified(self, event):
        print(f"Modified: {event.src_path}")
    
    def on_created(self, event):
        print(f"Created: {event.src_path}")
    
    def on_deleted(self, event):
        print(f"Deleted: {event.src_path}")

observer = Observer()
observer.schedule(FileChangeHandler(), path="/tmp", recursive=True)
observer.start()

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    observer.stop()
observer.join()
```

## 八、漏洞利用框架

### 简单的缓冲区溢出

```python
import socket

def exploit(target_ip, target_port):
    buffer = b"A" * 2000
    buffer += b"\x41" * 4
    
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.connect((target_ip, target_port))
        sock.recv(1024)
        sock.send(buffer + b"\r\n")
        sock.close()
        print("Exploit sent!")
    except Exception as e:
        print(f"Error: {e}")
```

### Pwntools 使用

```python
from pwn import *

context.arch = 'amd64'
context.os = 'linux'

p = process('./vulnerable')
p = remote('target.com', 1337)

p.sendline(b"Hello")
p.send(b"A" * 64)
p.recvuntil(b"prompt:")
p.recvline()

payload = b"A" * 72
payload += p64(0xdeadbeef)
p.sendline(payload)

p.interactive()
```

## 九、自动化脚本示例

### 自动化信息收集

```python
import subprocess
import socket
import requests

def recon(target):
    results = {}
    
    try:
        ip = socket.gethostbyname(target)
        results["ip"] = ip
    except:
        results["ip"] = "Unknown"
    
    try:
        hostname = socket.gethostbyaddr(target)[0]
        results["hostname"] = hostname
    except:
        pass
    
    try:
        result = subprocess.run(
            ["nmap", "-sS", "-sV", "-T4", target],
            capture_output=True, text=True, timeout=300
        )
        results["nmap"] = result.stdout
    except:
        results["nmap"] = "Scan failed"
    
    try:
        response = requests.get(f"http://{target}", timeout=10)
        results["http_headers"] = dict(response.headers)
    except:
        pass
    
    return results

results = recon("example.com")
for key, value in results.items():
    print(f"\n=== {key.upper()} ===")
    print(value)
```

### 批量扫描脚本

```python
import concurrent.futures
import socket

def check_port(target, port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((target, port))
        sock.close()
        return port if result == 0 else None
    except:
        return None

def scan_target(target, ports):
    open_ports = []
    with concurrent.futures.ThreadPoolExecutor(max_workers=100) as executor:
        futures = {executor.submit(check_port, target, port): port for port in ports}
        for future in concurrent.futures.as_completed(futures):
            result = future.result()
            if result:
                open_ports.append(result)
    return sorted(open_ports)

targets = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]
common_ports = [21, 22, 23, 25, 53, 80, 110, 143, 443, 445, 993, 995, 3306, 3389, 5432, 8080]

for target in targets:
    print(f"\nScanning {target}...")
    open_ports = scan_target(target, common_ports)
    print(f"Open ports: {open_ports}")
```

## 十、实践练习

### 练习1：编写端口扫描器

```python
import socket
import argparse

def scan_ports(host, start_port, end_port):
    print(f"Scanning {host}...")
    for port in range(start_port, end_port + 1):
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            sock.settimeout(0.5)
            result = sock.connect_ex((host, port))
            if result == 0:
                try:
                    service = socket.getservbyport(port)
                except:
                    service = "unknown"
                print(f"Port {port}: {service} - OPEN")
            sock.close()
        except:
            pass

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("host", help="Target host")
    parser.add_argument("-p", "--ports", default="1-100", help="Port range (e.g., 1-100)")
    args = parser.parse_args()
    
    start, end = map(int, args.ports.split("-"))
    scan_ports(args.host, start, end)
```

### 练习2：编写密码爆破脚本

```python
import requests
import argparse

def brute_force(url, username, wordlist):
    with open(wordlist, "r") as f:
        passwords = [line.strip() for line in f]
    
    for password in passwords:
        data = {"username": username, "password": password}
        try:
            response = requests.post(url, data=data, timeout=5)
            if "success" in response.text.lower() or response.status_code == 200:
                print(f"[+] Found: {username}:{password}")
                return
            else:
                print(f"[-] Failed: {password}")
        except Exception as e:
            print(f"Error: {e}")

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("-u", "--url", required=True)
    parser.add_argument("-U", "--username", required=True)
    parser.add_argument("-w", "--wordlist", required=True)
    args = parser.parse_args()
    
    brute_force(args.url, args.username, args.wordlist)
```

### 练习3：编写日志分析脚本

```python
import re
from collections import Counter

def analyze_auth_log(logfile):
    failed_attempts = []
    successful_logins = []
    
    with open(logfile, "r") as f:
        for line in f:
            if "Failed password" in line:
                match = re.search(r"from (\d+\.\d+\.\d+\.\d+)", line)
                if match:
                    failed_attempts.append(match.group(1))
            elif "Accepted password" in line:
                match = re.search(r"from (\d+\.\d+\.\d+\.\d+)", line)
                if match:
                    successful_logins.append(match.group(1))
    
    print("=== Failed Login Attempts by IP ===")
    for ip, count in Counter(failed_attempts).most_common(10):
        print(f"{ip}: {count} attempts")
    
    print("\n=== Successful Logins by IP ===")
    for ip, count in Counter(successful_logins).most_common(10):
        print(f"{ip}: {count} logins")

analyze_auth_log("/var/log/auth.log")
```

## 下一步学习

1. 深入学习 `pwntools` 进行漏洞利用开发
2. 学习 `scapy` 进行网络包构造和分析
3. 学习 `impacket` 进行协议攻击
4. 编写自己的渗透测试框架
