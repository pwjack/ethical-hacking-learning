# macOS 学习环境（本机 + 虚拟机）

面向在 **Mac** 上使用本仓库的学习者：先搭好工具与虚拟机，再对照 `02-foundations` 等章节练习。**本机 macOS 不是 Linux**，许多渗透工具、路径与权限和 Kali 不同；复杂实验建议在 **Linux 虚拟机**里完成。

## 1. 推荐整体方案

| 方式 | 说明 |
|------|------|
| **主方案** | 虚拟机里装 **Kali Linux**（或 Parrot），笔记里的命令、路径、`/usr/share/wordlists` 等与教材一致。 |
| **辅助** | Mac 本机用 **Homebrew** 装 `nmap`、`wireshark`、Python 等，做 ping、`curl`、阅读型实验。 |

### 虚拟机软件（按芯片选择）

- **Apple Silicon (M 系列)**：[UTM](https://mac.getutm.app/)（免费）、VMware Fusion、Parallels；优先选提供 **ARM64/aarch64** 的 Kali 镜像。  
- **Intel Mac**：VirtualBox、VMware Fusion、UTM 均可；Kali **amd64** 镜像通用。  

网络建议：虚拟机使用 **NAT** 起步；要与本机互通或隔离靶场时改用 **Host-Only / 自定义网段**，避免误扫公司或邻居网络。

## 2. 本机必备：Xcode 命令行工具与 Homebrew

```bash
# 命令行工具（git、clang 等，许多工具依赖）
xcode-select --install

# Homebrew（包管理）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

按安装结束时终端提示，把 `brew` 加入 `PATH`（Apple Silicon 常见为 `/opt/homebrew/bin`）。

### 常用安全相关包

```bash
brew install nmap wireshark
brew install python@3
# 可选：masscan（部分环境需自测是否可用）
```

- **Wireshark**：安装后可在「应用程序」中打开；抓本机流量时通常要配合 `tcpdump` 或对虚拟机网卡抓包。  
- **字典**：Kali 自带的 `rockyou` 等在 macOS 上**没有**；可在虚拟机里用，或自行下载 [SecLists](https://github.com/danielmiessler/SecLists) 到例如 `~/wordlists/`。

## 3. 终端与 Linux 笔记的差异速查

| 场景 | Linux / Kali | macOS 本机 |
|------|----------------|------------|
| 网卡名 | 常为 `eth0` | Wi‑Fi 多为 **`en0`**，有线可能 `en1` 等 |
| 查看 IP | `ip addr`（常见） | `ifconfig` 或 **系统设置 → 网络** |
| 监听端口 | `ss -tuln` | `lsof -nP -iTCP -sTCP:LISTEN` 或 `netstat -an -p tcp` |
| 抓包 | `tcpdump -i eth0` | `sudo tcpdump -i en0`（接口名按 `ifconfig` 为准） |
| Nmap SYN 扫描 | `sudo nmap -sS ...` | 同样需要 **sudo**；限制多时可只在 **Kali VM** 里扫 |
| 路由 | `ip route` | `netstat -rn` 或 `route -n get default` |
| 文件搜索 | `locate`（需 updatedb） | 可用 `mdfind -name 'filename'` 或装 `fd` |

默认 Shell 多为 **zsh**（与 bash 大部分通用）；编辑 `~/.zshrc` 配置 `PATH` 即可。

## 4. Python（与 `python-security.md` 衔接）

```bash
python3 --version
python3 -m venv ~/venvs/security-env
source ~/venvs/security-env/bin/activate
pip install requests beautifulsoup4
```

涉及 **scapy、impacket、pwntools** 等时，建议在 **Linux 虚拟机**内安装，减少 macOS 上的编译与权限问题。

## 5. 权限与隐私

- 抓包、原始套接字、对部分端口的访问需要 **管理员密码**（`sudo`）。  
- **系统设置 → 隐私与安全性** 中，若某工具无法读文件，再考虑是否授予「完全磁盘访问」（仅对你信任的软件）。  
- 仅对**自己拥有或已授权**的网络与系统做扫描与测试。

## 6. 与仓库章节的对应关系

| 章节 | Mac 本机 | 建议 |
|------|----------|------|
| `network-fundamentals.md` | 可用 `ping`、`dig`、`curl`、本机 `nmap`（注意 sudo） | 大段扫描、与笔记一致的 Nmap 选项 → **VM** |
| `linux-fundamentals.md` | 仅概念预习 | **实操必须在 Linux VM** |
| `03-reconnaissance` 及以后 | 部分工具可 brew | **Hydra、metasploit、enum4linux** 等以 **Kali** 为主 |

---

上一篇：[道德、法律与实验环境](./ethics-legal-and-environment.md)  
下一篇：从 [`../02-foundations/network-fundamentals.md`](../02-foundations/network-fundamentals.md) 开始（文中含 macOS 补充说明）。
