# Linux 基础 - Linux Fundamentals

> **macOS 用户**：你日常用的是 **Darwin（类 Unix）**，不是 Linux；路径、`/etc` 细节、`systemd`、`apt` 等与 **Kali/Ubuntu 虚拟机**不同。以下命令请在 **Linux 虚拟机**里跟练；本机差异见 [`../01-introduction/macos-setup-for-learners.md`](../01-introduction/macos-setup-for-learners.md)。

## 一、为什么黑客都需要掌握 Linux？

```
┌────────────────────────────────────────────────────────────┐
│                    Linux 是黑客的首选系统                    │
├────────────────────────────────────────────────────────────┤
│ ✓ 开源免费 - 可以完全控制系统                               │
│ ✓ 工具丰富 - 90%的黑客工具原生支持Linux                     │
│ ✓ 命令行强大 - 自动化脚本、批量操作                         │
│ ✓ 服务器主流 - 渗透目标大多是Linux服务器                    │
│ ✓ 可定制性 - Kali Linux专为渗透测试设计                     │
└────────────────────────────────────────────────────────────┘
```

## 二、Linux 发行版选择

### 安全从业者常用发行版

| 发行版 | 特点 | 适用场景 |
|--------|------|----------|
| Kali Linux | 预装600+安全工具 | 渗透测试、CTF |
| Parrot OS | 轻量、匿名友好 | 渗透测试、隐私保护 |
| BlackArch | 工具最多(2000+) | 高级渗透测试 |
| Ubuntu | 稳定、社区大 | 学习、服务器 |
| CentOS/RHEL | 企业级稳定 | 服务器运维 |

### 推荐学习路径
```
初学者: Ubuntu → 熟悉后: Kali Linux
```

## 三、文件系统结构

```
/                    根目录，所有文件的起点
├── bin/             基本命令二进制文件（ls, cp, mv等）
├── sbin/            系统管理命令（reboot, fdisk等）
├── etc/             配置文件目录（非常重要！）
│   ├── passwd       用户信息
│   ├── shadow       用户密码哈希
│   ├── hosts        本地DNS解析
│   └── ssh/         SSH配置
├── home/            普通用户主目录
│   └── username/    用户个人文件
├── root/            root用户主目录
├── var/             可变数据
│   ├── log/         日志文件（重要！）
│   └── www/         Web服务器文件
├── tmp/             临时文件（所有人可写）
├── usr/             用户程序
│   └── bin/         用户安装的程序
├── proc/            进程信息（虚拟文件系统）
├── dev/             设备文件
└── mnt/             挂载点
```

### 安全关注点
```bash
/etc/passwd      # 查看系统用户
/etc/shadow      # 密码哈希（需要root）
/var/log/auth.log # 登录日志
/proc/self/environ # 当前进程环境变量
```

## 四、基本命令（必须熟练！）

### 文件操作

```bash
ls -la              # 列出所有文件（包括隐藏文件）
cd /path/to/dir     # 切换目录
pwd                 # 显示当前目录
mkdir -p a/b/c      # 创建多级目录
rm -rf directory    # 强制删除目录（危险！）
cp source dest      # 复制文件
mv source dest      # 移动/重命名
touch file          # 创建空文件
cat file            # 查看文件内容
less file           # 分页查看
head -n 20 file     # 查看前20行
tail -n 20 file     # 查看后20行
tail -f file        # 实时查看文件更新（看日志必备）
```

### 查找与搜索

```bash
find / -name "*.conf" 2>/dev/null    # 查找所有.conf文件
find / -perm -4000 2>/dev/null       # 查找SUID文件（提权关键！）
find / -size +100M 2>/dev/null       # 查找大于100M的文件

grep -r "password" /var/www/         # 递归搜索password关键字
grep -i "error" /var/log/syslog      # 忽略大小写搜索
grep -E "pattern1|pattern2" file     # 正则表达式搜索

which nmap                           # 查找命令位置
whereis python                       # 查找程序相关文件
locate file.txt                      # 快速定位文件（基于数据库）
```

### 权限管理

```bash
ls -la
# -rwxr-xr-- 1 root root 1234 Jan 1 12:00 file
# │└┬┘└┬┘└┬┘
# │ │  │  └── 其他用户权限 (r--)
# │ │  └───── 组权限 (r-x)
# │ └──────── 所有者权限 (rwx)
# └────────── 文件类型 (-普通文件, d目录, l链接)

chmod 755 file      # 数字方式设置权限
chmod +x file       # 添加执行权限
chmod u+s file      # 设置SUID（提权漏洞利用点！）

chown user:group file   # 改变所有者和组
chown root:root file    # 改为root所有
chgrp group file        # 只改变组
```

### SUID/SGID 权限（重要！）

```bash
ls -la /usr/bin/passwd
# -rwsr-xr-x 1 root root ... /usr/bin/passwd
#   ↑ SUID位，执行时获得文件所有者(root)权限

find / -perm -4000 -type f 2>/dev/null   # 查找SUID文件
find / -perm -2000 -type f 2>/dev/null   # 查找SGID文件
```

**安全意义**：SUID程序是提权的重要目标！

## 五、用户与组管理

### 用户管理

```bash
whoami              # 当前用户名
id                  # 用户ID和组信息
who                 # 当前登录用户
w                   # 详细登录信息
last                # 登录历史
lastlog             # 所有用户最后登录时间

useradd -m -s /bin/bash username   # 创建用户
userdel -r username                 # 删除用户
usermod -aG sudo username           # 添加到sudo组
passwd username                     # 设置密码
```

### /etc/passwd 文件格式

```bash
cat /etc/passwd
# root:x:0:0:root:/root:/bin/bash
# │    │ │ │    │      │
# │    │ │ │    │      └── 默认shell
# │    │ │ │    └───────── 家目录
# │    │ │ └────────────── 描述信息
# │    │ └───────────────── GID（组ID）
# │    └──────────────────── UID（用户ID）
# └───────────────────────── 用户名
#      └──────────────────── 密码占位符（实际密码在/etc/shadow）
```

### /etc/shadow 文件格式

```bash
sudo cat /etc/shadow
# root:$6$hash...:18000:0:99999:7:::
#      │          │      │      │
#      │          │      │      └── 密码过期后宽限天数
#      │          │      └───────── 密码过期前警告天数
#      │          └──────────────── 密码最大有效期
#      └─────────────────────────── 密码哈希值
```

## 六、进程管理

```bash
ps aux              # 显示所有进程
ps aux | grep python    # 查找特定进程
ps -ef              # 完整格式显示

top                 # 动态显示进程
htop                # 更友好的top（需安装）

kill PID            # 终止进程
kill -9 PID         # 强制终止
kill -l             # 列出所有信号

pkill process_name  # 按名称终止进程
killall process_name # 终止所有同名进程

nice -n 10 command  # 以指定优先级运行
renice -n 5 -p PID  # 修改运行中进程优先级

bg                  # 后台运行暂停的作业
fg                  # 前台运行后台作业
jobs                # 列出当前作业
```

### 后台运行

```bash
command &           # 后台运行
nohup command &     # 退出终端后继续运行
screen              # 终端复用器
tmux                # 更强大的终端复用器

disown -h %1        # 使作业忽略SIGHUP
```

## 七、网络命令

```bash
ip addr             # 查看IP地址
ip link             # 查看网络接口
ip route            # 查看路由表

ifconfig            # 传统命令（已废弃但仍常用）

netstat -tuln       # 监听端口
netstat -an         # 所有连接
ss -tuln            # 现代版netstat

ping -c 4 google.com
traceroute google.com
dig google.com
nslookup google.com

curl -I http://example.com     # 获取HTTP头
wget http://example.com/file   # 下载文件

ssh user@host       # SSH连接
ssh -L 8080:localhost:80 user@host   # 本地端口转发
ssh -R 8080:localhost:80 user@host   # 远程端口转发

scp file user@host:/path    # 复制文件到远程
scp user@host:/path/file .  # 从远程复制文件
```

## 八、服务管理 (systemd)

```bash
systemctl start service      # 启动服务
systemctl stop service       # 停止服务
systemctl restart service    # 重启服务
systemctl status service     # 查看状态
systemctl enable service     # 开机自启
systemctl disable service    # 禁用自启

systemctl list-units --type=service    # 列出所有服务
systemctl list-unit-files --type=service # 列出服务状态

journalctl -u service        # 查看服务日志
journalctl -f                # 实时查看日志
```

## 九、磁盘管理

```bash
df -h               # 查看磁盘使用情况
du -sh *            # 查看目录大小
du -h --max-depth=1 # 查看一级目录大小

mount /dev/sdb1 /mnt    # 挂载分区
umount /mnt             # 卸载

fdisk -l                # 查看分区
lsblk                   # 列出块设备
blkid                   # 查看UUID
```

## 十、压缩与解压

```bash
tar -czvf archive.tar.gz directory/   # 压缩
tar -xzvf archive.tar.gz              # 解压

zip -r archive.zip directory/         # ZIP压缩
unzip archive.zip                     # ZIP解压

gzip file                             # GZIP压缩
gunzip file.gz                        # GZIP解压
```

## 十一、文本处理（黑客必备！）

### grep - 文本搜索

```bash
grep "password" file.txt              # 搜索关键字
grep -i "password" file.txt           # 忽略大小写
grep -r "password" /var/www/          # 递归搜索
grep -n "password" file.txt           # 显示行号
grep -v "comment" file.txt            # 反向匹配
grep -E "^root" /etc/passwd           # 正则表达式
grep -A 5 -B 5 "error" log.txt        # 显示匹配行前后5行
```

### sed - 流编辑器

```bash
sed 's/old/new/g' file.txt            # 替换所有匹配
sed -i 's/old/new/g' file.txt         # 直接修改文件
sed '5d' file.txt                     # 删除第5行
sed '/pattern/d' file.txt             # 删除匹配行
sed -n '10,20p' file.txt              # 打印10-20行
```

### awk - 文本处理

```bash
awk '{print $1}' file.txt             # 打印第一列
awk -F: '{print $1}' /etc/passwd      # 以:分隔，打印第一列
awk '{sum+=$1} END{print sum}' file   # 计算总和
awk 'length>80' file.txt              # 打印超过80字符的行
awk '/pattern/ {print}' file.txt      # 打印匹配行
```

### cut - 列提取

```bash
cut -d: -f1 /etc/passwd               # 以:分隔，提取第1列
cut -c1-10 file.txt                   # 提取第1-10个字符
```

### sort/uniq - 排序去重

```bash
sort file.txt                         # 排序
sort -n file.txt                      # 数字排序
sort -k2 file.txt                     # 按第2列排序
sort file.txt | uniq                  # 排序并去重
sort file.txt | uniq -c               # 统计出现次数
sort file.txt | uniq -d               # 只显示重复行
```

## 十二、Shell 脚本基础

### 基本结构

```bash
#!/bin/bash

# 变量
name="hacker"
echo "Hello, $name"

# 条件判断
if [ -f /etc/passwd ]; then
    echo "File exists"
fi

# 循环
for i in {1..10}; do
    echo $i
done

# 函数
scan_port() {
    nmap -sS $1
}
scan_port 192.168.1.1
```

### 实用脚本示例

```bash
#!/bin/bash

for ip in $(seq 1 254); do
    ping -c 1 192.168.1.$ip > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "192.168.1.$ip is up"
    fi
done
```

## 十三、环境变量

```bash
echo $PATH                    # 可执行文件搜索路径
echo $HOME                    # 用户主目录
echo $USER                    # 当前用户
echo $SHELL                   # 当前shell
env                           # 显示所有环境变量
export VAR="value"            # 设置环境变量
unset VAR                     # 删除环境变量

# 永久设置（写入~/.bashrc或~/.zshrc）
echo 'export PATH=$PATH:/new/path' >> ~/.bashrc
source ~/.bashrc
```

## 十四、包管理

### Debian/Ubuntu (apt)

```bash
apt update                    # 更新软件源
apt upgrade                   # 升级所有软件
apt install package           # 安装软件
apt remove package            # 卸载软件
apt search keyword            # 搜索软件
apt show package              # 显示软件信息
```

### CentOS/RHEL (yum/dnf)

```bash
yum update                    # 更新
yum install package           # 安装
yum remove package            # 卸载
yum search keyword            # 搜索
```

### 从源码编译

```bash
tar -xzvf source.tar.gz
cd source
./configure
make
make install
```

## 十五、安全相关命令

```bash
sudo -l                       # 查看可执行的sudo命令
cat /etc/sudoers              # sudo配置文件

find / -perm -4000 2>/dev/null          # 查找SUID文件
find / -perm -2000 2>/dev/null          # 查找SGID文件
find / -writable -type d 2>/dev/null    # 查找可写目录

lsattr file                   # 查看文件属性
chattr +i file                # 设置不可修改属性

crontab -l                    # 查看定时任务
cat /etc/crontab              # 系统定时任务

history                       # 命令历史
cat ~/.bash_history           # 历史文件
```

## 十六、实践练习

### 练习1：系统信息收集

```bash
uname -a                      # 内核版本
cat /etc/os-release           # 系统版本
lsb_release -a                # 发行版信息
hostname                      # 主机名
ip addr                       # IP地址
cat /proc/cpuinfo             # CPU信息
free -h                       # 内存信息
df -h                         # 磁盘信息
```

### 练习2：用户信息收集

```bash
cat /etc/passwd               # 用户列表
cat /etc/shadow               # 密码哈希（需要root）
last                          # 登录历史
who                           # 当前用户
w                             # 用户活动
```

### 练习3：查找敏感文件

```bash
find / -name "*.conf" 2>/dev/null | head -20
find / -name "password*" 2>/dev/null
find / -name "*.key" 2>/dev/null
grep -r "password" /var/www/ 2>/dev/null
```

### 练习4：权限提升检查

```bash
sudo -l
find / -perm -4000 -type f 2>/dev/null
find / -writable -type f 2>/dev/null
cat /etc/crontab
```

## 下一步学习

1. 安装 Kali Linux 虚拟机
2. 学习 Bash 脚本编程
3. 了解 Linux 内核安全机制
4. 学习权限提升技术
