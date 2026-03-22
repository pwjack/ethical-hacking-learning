# 靶场、平台与练习清单

## 合法练习平台（节选）

| 平台 | 特点 | 备注 |
|------|------|------|
| [TryHackMe](https://tryhackme.com/) | 引导式房间，适合入门 | 遵守免费/付费条款 |
| [Hack The Box](https://www.hackthebox.com/) | 机器与 Pro Lab | 仅攻击平台内目标 |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Web 漏洞实验室 | 免费、高质量 |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | 现代 Web 靶场 | 可 Docker 本地部署 |
| [DVWA](https://github.com/digininja/DVWA) | 经典 PHP 漏洞集 | 配合 Burp/ZAP |
| [VulnHub](https://www.vulnhub.com/) | 虚拟机镜像 | 下载后仅在内网 VM 使用 |
| [Metasploitable](https://information.rapid7.com/metasploitable-download.html) | 故意脆弱 Linux | 隔离网络 |

## 本地快速组合（示例）

- 攻击机：Kali / Parrot  
- 靶机：Metasploitable 3 或 VulnHub 某镜像 + Juice Shop（Docker）  
- 网络：Host-Only，**不要**端口转发到公网  

## 练习勾选清单

### 基础（对应 `02-foundations/`）

- [ ] 用 `nmap -sn` 发现实验网段内存活主机  
- [ ] 列出本机监听端口并解释用途（**Linux VM**：`ss -tuln`；**Mac 本机**：`lsof -nP -iTCP -sTCP:LISTEN`）  
- [ ] `find` 查找 SUID 程序并阅读 `man` 了解其中一个  
- [ ] Python：`socket` 探测本机某端口是否开放  

### 侦察与扫描（对应 `03-reconnaissance/`）

- [ ] 对**授权目标**完成 WHOIS + `dig A/MX/TXT`  
- [ ] Nmap：`-sV` 版本扫描并记录 3 个开放服务的版本号  
- [ ] 在靶机上跑 `nmap --script=vuln`（理解误报可能）  
- [ ] Nikto 或 Nuclei 对本地 Web 靶场出一份简短结果  

### 网络利用与防御（对应 `04-exploitation/`，**仅隔离 lab**）

- [ ] tcpdump 抓取并保存一个 `.pcap`，用 Wireshark 打开  
- [ ] 画出 ARP 欺骗流量走向示意图（纸上或笔记即可）  
- [ ] 整理 SYN Flood 的**防御**配置要点（不写攻击脚本用于外网）  

### Web（对应 `05-web-security/`）

- [ ] Juice Shop 或 DVWA：完成至少 1 个 SQL 注入挑战（Low）  
- [ ] 完成至少 1 个 XSS 挑战（理解上下文编码）  
- [ ] 用 Burp 或 ZAP 修改一次请求参数并重放  

### 综合复盘

- [ ] 阅读 [`classic-vulnerability-cases.md`](classic-vulnerability-cases.md) 中 2 个案例并写 5 行摘要  
- [ ] 写 1 页实验报告：环境说明、步骤、结果、修复建议  

## TryHackMe 入门房间（名称可能随平台更新）

在平台内搜索：**OpenVPN**、**Linux Fundamentals**、**Nmap**、**Web Fundamentals** 等系列，按官方顺序完成即可。

---

完成某项后把 `[ ]` 改为 `[x]`，并建议在日期旁记录所用靶场名称与版本，便于半年后复习。
