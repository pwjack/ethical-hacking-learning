# 学习路径（建议 10～12 周，可按节奏压缩或拉长）

以下假设你每周能投入 **6～10 小时**。**Mac 用户**：先按 [`01-introduction/macos-setup-for-learners.md`](01-introduction/macos-setup-for-learners.md) 装好 Homebrew 与 **Kali/Parrot 虚拟机**；大量命令与工具以虚拟机内为准。

顺序与顶层目录序号一致：`01-introduction` → `02-foundations` → … → `06-practice`（**01～06 不重复**）。

## 第 0 周：原则与环境（01）

- 阅读 [`01-introduction/ethics-legal-and-environment.md`](01-introduction/ethics-legal-and-environment.md)  
- **Mac**：阅读并完成 [`01-introduction/macos-setup-for-learners.md`](01-introduction/macos-setup-for-learners.md) 中的安装与网络检查（`ifconfig` 确认 `en0` 等）  
- 完成：虚拟机网络（NAT / 隔离 Host-Only）、快照习惯、笔记模板（目标、步骤、证据、结论）  
- 注册 1～2 个合法靶场账号（见 [`06-practice/labs-and-checklist.md`](06-practice/labs-and-checklist.md)）  

## 第 1～2 周：网络 + Linux（02 · 前两门）

- 精读 [`02-foundations/network-fundamentals.md`](02-foundations/network-fundamentals.md)  
- 精读 [`02-foundations/linux-fundamentals.md`](02-foundations/linux-fundamentals.md)  
- 动手：对本机或实验网段做 `ping`、监听端口检查（Linux VM：`ss -tuln`；**Mac 本机**：`lsof -nP -iTCP -sTCP:LISTEN`）、`nmap -sn`（建议在 **Kali 虚拟机**内执行）；完成文中「实践练习」至少 2 项  
- 扩展：安装 Wireshark，过滤 HTTP/DNS 各观察 10 分钟  

## 第 3 周：密码学 + Python（02 · 后两门）

- 精读 [`02-foundations/cryptography-fundamentals.md`](02-foundations/cryptography-fundamentals.md)  
- 浏览 [`02-foundations/python-security.md`](02-foundations/python-security.md) 中 Socket、`requests`、简单扫描示例  
- 动手：用 Python 或命令行完成 Base64/Hex 转换；用 `hashlib` 计算并对比 MD5/SHA256  
- 扩展：本地安装 `hashid`，对样例哈希做类型识别（勿对真实泄露数据大规模破解）  

## 第 4～5 周：信息收集（03）

- 精读 [`03-reconnaissance/information-gathering.md`](03-reconnaissance/information-gathering.md)  
- 动手：对**允许测试的域名或靶场**做 WHOIS/DIG（勿对未授权目标批量扫描）  
- 在实验环境内：Nmap 主机发现、版本扫描、挑选 2～3 个 NSE 脚本阅读其描述  
- 扩展：了解子域枚举工具思路（subfinder/amass），在靶场环境练习  

## 第 6 周：漏洞扫描与报告思维（03）

- 精读 [`03-reconnaissance/vulnerability-scanning.md`](03-reconnaissance/vulnerability-scanning.md)  
- 动手：对**本地靶机**跑 Nikto、Nuclei（或 ZAP 被动浏览），导出一份简短「发现列表」  
- 学习：CVSS 等级含义，区分「扫描器报毒」与「可验证漏洞」  
- 扩展：阅读 1 份公开渗透测试报告结构（搜索 “penetration test report sample” 选正规来源）  

## 第 7～8 周：网络攻击与防御（04 · 仅实验室内）

- 精读 [`04-exploitation/network-attacks.md`](04-exploitation/network-attacks.md)  
- **仅在隔离实验网络**中理解 ARP/DNS 欺骗、嗅探原理；同步记录对应**检测与缓解**措施  
- 动手：tcpdump 抓包 + Wireshark 分析一次完整 TCP 三次握手  
- 扩展：整理「蓝队视角」清单：日志位置、异常连接、ARP 监控思路  

## 第 9～10 周：Web 安全入门（05）

- 阅读 [`05-web-security/web-security-roadmap.md`](05-web-security/web-security-roadmap.md)  
- 在 DVWA / Juice Shop 等靶场完成：Low 难度 SQLi、XSS、访问控制各至少 1 题  
- 用 Burp Community 或 ZAP 完成一次手动改包重放  

## 第 11～12 周：综合与复盘（06）

- 阅读 [`06-practice/classic-vulnerability-cases.md`](06-practice/classic-vulnerability-cases.md)，选 2 个案例做「原理 + 补丁/缓解」笔记  
- 完成 [`06-practice/labs-and-checklist.md`](06-practice/labs-and-checklist.md) 中的期末勾选项  
- 输出：一篇 1～2 页的「模拟渗透测试」实验报告（靶场 IP、步骤、截图、修复建议）  

## 学完后可继续的方向

- 免杀与恶意软件分析（需专门环境与法律边界）  
- 云安全（AWS/Azure 配置审计）  
- 二进制与逆向（PWN、逆向工程）  
- 红队演练与紫队（与防守方协同）  

新增笔记请放入对应序号目录（如 `03-reconnaissance/`），文件名用英文主题即可（如 `dns-enumeration.md`）。可在本文件末尾追加「第 13 周起」自选模块。
