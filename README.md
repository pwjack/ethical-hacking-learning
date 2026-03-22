# 白帽黑客 / 渗透测试学习仓库

本仓库按**由浅入深**分为 6 步。**序号只用在顶层文件夹**：`01`～`06` 各出现一次，不重复；子目录与 `.md` 文件名不再加数字前缀。

## 开始学习前必读

1. **法律与道德**：先阅读 [`01-introduction/ethics-legal-and-environment.md`](01-introduction/ethics-legal-and-environment.md)。未经授权扫描、入侵他人系统可能违法。  
2. **实验环境**：在虚拟机 + 隔离网络中练习；公网目标仅使用**明确允许测试**的平台（见 `06-practice/`）。  
3. **使用 Mac**：先看 [`01-introduction/macos-setup-for-learners.md`](01-introduction/macos-setup-for-learners.md)（Homebrew、UTM/VM、本机终端与 Kali 的差异），再跟练 `02-foundations`。

## 学习顺序（序号 = 由浅入深）

| 序号 | 目录 | 内容概要 |
|------|------|----------|
| 01 | [`01-introduction/`](01-introduction/) | 道德、授权、实验环境、**macOS 学习说明** |
| 02 | [`02-foundations/`](02-foundations/) | 网络、Linux、密码学、Python（见下方阅读顺序） |
| 03 | [`03-reconnaissance/`](03-reconnaissance/) | 信息收集、漏洞扫描 |
| 04 | [`04-exploitation/`](04-exploitation/) | 网络层攻击与防护思路 |
| 05 | [`05-web-security/`](05-web-security/) | Web 安全路线图与扩展 |
| 06 | [`06-practice/`](06-practice/) | 经典案例 + 靶场与练习清单 |

### `01-introduction/` 内文档

- [`ethics-legal-and-environment.md`](01-introduction/ethics-legal-and-environment.md) — 原则与实验环境  
- [`macos-setup-for-learners.md`](01-introduction/macos-setup-for-learners.md) — **Mac 用户**：Homebrew、虚拟机、本机与 Kali 差异  

### `02-foundations/` 内建议阅读顺序（同一阶段内的先后）

1. [`network-fundamentals.md`](02-foundations/network-fundamentals.md)  
2. [`linux-fundamentals.md`](02-foundations/linux-fundamentals.md)  
3. [`cryptography-fundamentals.md`](02-foundations/cryptography-fundamentals.md)  
4. [`python-security.md`](02-foundations/python-security.md)  

### 阶段 03～06 文档

- [信息收集](03-reconnaissance/information-gathering.md)  
- [漏洞扫描](03-reconnaissance/vulnerability-scanning.md)  
- [网络攻击技术](04-exploitation/network-attacks.md)  
- [Web 安全学习路线图](05-web-security/web-security-roadmap.md)  
- [经典漏洞案例（学习向）](06-practice/classic-vulnerability-cases.md)  
- [靶场与动手练习](06-practice/labs-and-checklist.md)  

## 详细周计划

见 [`LEARNING-PATH.md`](LEARNING-PATH.md)。

## 外部权威参考（节选）

- [OWASP](https://owasp.org/) — Web 安全与 Top 10  
- [MITRE ATT&CK](https://attack.mitre.org/) — 攻击技术知识库  
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — 安全治理与防护框架  
- [CVE / NVD](https://nvd.nist.gov/) — 漏洞编号与说明  

---

维护建议：每学完一章，在 [`06-practice/labs-and-checklist.md`](06-practice/labs-and-checklist.md) 勾选对应项，并在笔记末尾记录实验环境、版本与结论。
