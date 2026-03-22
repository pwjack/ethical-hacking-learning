# 道德、法律与实验环境

## 白帽与安全研究的边界

- **白帽（Ethical Hacking）**指在**明确书面授权**范围内，以发现与修复风险为目的的安全测试。  
- 未经授权访问计算机系统、干扰服务、窃取数据，在多数司法辖区可能构成刑事犯罪；**「只是学习」不是免责理由**。  
- 公开漏洞信息（CVE、PoC）用于**理解原理与加固**；将 PoC 用于未授权目标属于滥用。

## 你可以安全练习的场景

1. **本机虚拟机**：Mac 可用 UTM / VMware Fusion / Parallels / VirtualBox（Intel）运行 Kali、Metasploitable、DVWA 等；**Apple Silicon** 优先选 ARM 版 Kali 或文档完善的虚拟化方案。  
2. **厂商提供的漏洞靶场**：TryHackMe、HackTheBox（遵守各平台 ToS）、VulnHub 镜像等。  
3. **Bug Bounty**：仅在项目规则允许的范围内测试指定域名与范围。  
4. **企业/学校内网**：必须有书面授权与范围说明（Scope）。

## 实验环境建议

| 项目 | 建议 |
|------|------|
| 网络 | 靶机与攻击机放在 **Host-Only 或内部 NAT**，避免误扫公网或公司网 |
| 快照 | 靶机、攻击机在「干净状态」各存一份快照，实验后还原 |
| 数据 | 不在实验机存放真实个人敏感信息；密码用专用测试账号 |
| 日志 | 练习写简短记录：日期、环境、命令、结果、是否可复现 |

## 使用 Mac 学习？

macOS 与教材中的 **Linux/Kali** 在网卡名、路径、工具包上不一致。请先阅读 **[macOS 学习环境说明](./macos-setup-for-learners.md)**（Homebrew、虚拟机选择、本机与 VM 分工），再进入 `02-foundations`。

## 渗透测试常见流程（与仓库目录对应）

1. **规划与授权** — 范围、时间窗、紧急联系人、禁止项（如 DoS）。  
2. **侦察** — 对应 `03-reconnaissance/`（被动优先）。  
3. **漏洞识别** — 扫描与手工验证，对应 `03-reconnaissance/vulnerability-scanning.md` 与 `05-web-security/`。  
4. **利用与后渗透** — 仅在授权范围内；本仓库以 `04-exploitation/`、`06-practice/` 等为主。  
5. **报告与修复建议** — 可复现步骤、影响、CVSS、修复优先级。

## 推荐阅读（官方/非营利）

- OWASP 测试指南与 Top 10：<https://owasp.org/>  
- MITRE ATT&CK：<https://attack.mitre.org/>  

下一章请从 [`../02-foundations/network-fundamentals.md`](../02-foundations/network-fundamentals.md) 开始系统学习。
