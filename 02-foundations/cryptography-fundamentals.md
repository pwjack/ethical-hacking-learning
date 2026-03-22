# 密码学基础 - Cryptography Fundamentals

## 一、密码学概述

```
┌─────────────────────────────────────────────────────────────┐
│                    密码学的核心目标                          │
├─────────────────────────────────────────────────────────────┤
│ ✓ 机密性 (Confidentiality) - 只有授权者能读取信息            │
│ ✓ 完整性 (Integrity) - 信息未被篡改                         │
│ ✓ 认证性 (Authentication) - 验证身份                        │
│ ✓ 不可否认性 (Non-repudiation) - 无法否认行为               │
└─────────────────────────────────────────────────────────────┘
```

## 二、编码 vs 加密 vs 哈希

```
┌──────────────┬───────────────────────────────────────────────┐
│ 类型         │ 特点                                          │
├──────────────┼───────────────────────────────────────────────┤
│ 编码(Encoding)│ 可逆、无密钥、目的是数据表示                   │
│              │ 例: Base64, URL编码, Hex                      │
├──────────────┼───────────────────────────────────────────────┤
│ 加密(Encryption)│ 可逆、需要密钥、目的是保密                    │
│              │ 例: AES, RSA, DES                            │
├──────────────┼───────────────────────────────────────────────┤
│ 哈希(Hashing)│ 不可逆、无密钥、目的是完整性验证               │
│              │ 例: MD5, SHA-256, bcrypt                     │
└──────────────┴───────────────────────────────────────────────┘
```

## 三、常见编码

### Base64 编码

```
原理: 将二进制数据转换为64个可打印字符
字符集: A-Z, a-z, 0-9, +, /
填充符: =

示例:
"Hello" → "SGVsbG8="
"Hello World" → "SGVsbG8gV29ybGQ="

识别特征:
- 长度是4的倍数
- 结尾可能有 = 或 ==
- 只包含 Base64 字符集
```

```python
import base64

text = "Hello, Hacker!"
encoded = base64.b64encode(text.encode()).decode()
print(encoded)

decoded = base64.b64decode(encoded).decode()
print(decoded)

encoded_url = base64.urlsafe_b64encode(text.encode()).decode()
```

### 十六进制编码 (Hex)

```
原理: 每个字节用两个十六进制字符表示

示例:
"AB" → "4142"
"\x00\xFF" → "00ff"

识别特征:
- 只包含 0-9, a-f/A-F
- 长度是偶数
```

```python
text = "Hello"
hex_encoded = text.encode().hex()
print(hex_encoded)

decoded = bytes.fromhex(hex_encoded).decode()
print(decoded)
```

### URL 编码

```
原理: 将特殊字符转换为 %XX 格式

示例:
"Hello World" → "Hello%20World"
"a=b&c=d" → "a%3Db%26c%3Dd"

保留字符: ! # $ & ' ( ) * + , / : ; = ? @ [ ]
```

```python
from urllib.parse import quote, unquote

encoded = quote("Hello World!")
print(encoded)

decoded = unquote("Hello%20World%21")
print(decoded)
```

### 其他编码

```
Base32: A-Z, 2-7 (用于DNS、OTP)
Base58: Bitcoin地址编码
ASCII: 字符编码
Unicode: UTF-8, UTF-16
Morse电码: .- 组合
```

## 四、哈希函数

### 哈希函数特性

```
┌─────────────────────────────────────────────────────────────┐
│                      哈希函数特性                            │
├─────────────────────────────────────────────────────────────┤
│ 1. 确定性 - 相同输入产生相同输出                            │
│ 2. 快速计算 - 能够快速生成哈希值                            │
│ 3. 雪崩效应 - 输入微小变化导致输出巨大变化                  │
│ 4. 抗碰撞性 - 难以找到两个不同输入产生相同输出              │
│ 5. 单向性 - 无法从哈希值反推原始数据                        │
└─────────────────────────────────────────────────────────────┘
```

### 常见哈希算法

```
┌────────────┬──────────────┬─────────────────────────────────┐
│ 算法       │ 输出长度     │ 安全状态                        │
├────────────┼──────────────┼─────────────────────────────────┤
│ MD5        │ 128位(32字符)│ 已破解，不推荐用于安全场景      │
│ SHA-1      │ 160位(40字符)│ 已破解，不推荐用于安全场景      │
│ SHA-256    │ 256位(64字符)│ 安全，广泛使用                  │
│ SHA-512    │ 512位(128字符)│ 安全                           │
│ SHA-3      │ 可变         │ 安全，新一代标准                │
│ bcrypt     │ 184位        │ 安全，用于密码存储              │
│ Argon2     │ 可变         │ 安全，密码哈希竞赛冠军          │
└────────────┴──────────────┴─────────────────────────────────┘
```

### MD5 哈希

```
特点:
- 128位输出
- 已被证明存在碰撞
- 仍用于文件校验、非安全场景

示例:
MD5("hello") = 5d41402abc4b2a76b9719d911017c592
MD5("Hello") = 8b1a9953c4611296a827abf8c47804d7

识别特征:
- 32个十六进制字符
- 常见格式: $1$ 或直接32字符
```

```python
import hashlib

def md5_hash(text):
    return hashlib.md5(text.encode()).hexdigest()

print(md5_hash("password"))
```

### SHA 系列

```python
import hashlib

def sha256_hash(text):
    return hashlib.sha256(text.encode()).hexdigest()

def sha512_hash(text):
    return hashlib.sha512(text.encode()).hexdigest()

print(sha256_hash("password"))
print(sha512_hash("password"))
```

### 密码哈希（加盐）

```
为什么要加盐？
- 防止彩虹表攻击
- 防止相同密码产生相同哈希
- 增加暴力破解难度

盐(Salt): 随机生成的字符串，与密码组合后哈希
```

```python
import hashlib
import os
import bcrypt

def hash_password_bcrypt(password):
    salt = bcrypt.gensalt()
    hashed = bcrypt.hashpw(password.encode(), salt)
    return hashed

def verify_password_bcrypt(password, hashed):
    return bcrypt.checkpw(password.encode(), hashed)

hashed = hash_password_bcrypt("mypassword")
print(hashed)
print(verify_password_bcrypt("mypassword", hashed))
```

### Linux 密码哈希格式

```
/etc/shadow 格式:
$algorithm$salt$hash

$1$   - MD5
$2a$  - bcrypt
$5$   - SHA-256
$6$   - SHA-512

示例:
$6$xyz123$abcdefghijklmnopqrstuv...  (SHA-512)
$1$xyz$abcdefghijklmnopqrstuv...     (MD5)
```

### 哈希识别

```
常见哈希长度识别:
32字符  → MD5, NTLM, MD4
40字符  → SHA-1
64字符  → SHA-256, SHA-3(256)
128字符 → SHA-512, SHA-3(512)

工具:
- hash-identifier
- hashid
- name-that-hash
```

```bash
hashid "5f4dcc3b5aa765d61d8327deb882cf99"
```

### 哈希破解

```bash
echo -n "password" | md5sum

hashcat -m 0 -a 0 hash.txt wordlist.txt
john --format=raw-md5 hash.txt
```

## 五、对称加密

### 对称加密原理

```
┌─────────────────────────────────────────────────────────────┐
│                      对称加密                                │
├─────────────────────────────────────────────────────────────┤
│  加密: 明文 + 密钥 → 加密算法 → 密文                        │
│  解密: 密文 + 密钥 → 解密算法 → 明文                        │
│                                                             │
│  特点:                                                      │
│  - 加密解密使用相同密钥                                      │
│  - 速度快，适合大量数据                                      │
│  - 密钥分发是主要安全问题                                    │
└─────────────────────────────────────────────────────────────┘
```

### 常见对称加密算法

```
┌────────────┬──────────────┬─────────────────────────────────┐
│ 算法       │ 密钥长度     │ 说明                            │
├────────────┼──────────────┼─────────────────────────────────┤
│ DES        │ 56位         │ 已不安全，已被破解              │
│ 3DES       │ 168位        │ DES三次加密，逐渐淘汰           │
│ AES        │ 128/192/256位│ 当前标准，安全                  │
│ RC4        │ 可变         │ 流密码，已不安全                │
│ ChaCha20   │ 256位        │ 流密码，安全，移动设备友好      │
└────────────┴──────────────┴─────────────────────────────────┘
```

### AES 加密

```
AES (Advanced Encryption Standard):
- 分组密码，块大小128位
- 密钥长度: 128/192/256位
- 工作模式: ECB, CBC, CTR, GCM等

工作模式:
┌─────┬─────────────────────────────────────────────────────┐
│ ECB │ 每块独立加密，相同明文产生相同密文，不安全           │
│ CBC │ 需要IV，每块与前一块密文异或后加密，安全            │
│ CTR │ 将块密码转换为流密码，可并行处理                    │
│ GCM │ 认证加密，提供加密和完整性验证                      │
└─────┴─────────────────────────────────────────────────────┘
```

```python
from Crypto.Cipher import AES
from Crypto.Random import get_random_bytes
from Crypto.Util.Padding import pad, unpad

def aes_encrypt(plaintext, key):
    iv = get_random_bytes(16)
    cipher = AES.new(key, AES.MODE_CBC, iv)
    ciphertext = cipher.encrypt(pad(plaintext.encode(), AES.block_size))
    return iv + ciphertext

def aes_decrypt(ciphertext, key):
    iv = ciphertext[:16]
    cipher = AES.new(key, AES.MODE_CBC, iv)
    plaintext = unpad(cipher.decrypt(ciphertext[16:]), AES.block_size)
    return plaintext.decode()

key = get_random_bytes(32)
encrypted = aes_encrypt("Secret message", key)
decrypted = aes_decrypt(encrypted, key)
print(decrypted)
```

### ECB 模式的安全问题

```
ECB模式特点:
- 相同明文块 → 相同密文块
- 无法隐藏数据模式
- 著名的"企鹅图"示例

攻击方式:
- 重放攻击
- 块交换攻击
- 模式分析
```

## 六、非对称加密

### 非对称加密原理

```
┌─────────────────────────────────────────────────────────────┐
│                     非对称加密                               │
├─────────────────────────────────────────────────────────────┤
│  公钥加密: 明文 + 公钥 → 密文                               │
│  私钥解密: 密文 + 私钥 → 明文                               │
│                                                             │
│  数字签名: 消息 + 私钥 → 签名                               │
│  签名验证: 消息 + 签名 + 公钥 → 验证结果                    │
│                                                             │
│  特点:                                                      │
│  - 公钥可以公开，私钥必须保密                                │
│  - 解决了密钥分发问题                                        │
│  - 速度慢，通常用于加密对称密钥                              │
└─────────────────────────────────────────────────────────────┘
```

### 常见非对称加密算法

```
┌─────────────┬───────────────────────────────────────────────┐
│ 算法        │ 说明                                          │
├─────────────┼───────────────────────────────────────────────┤
│ RSA         │ 最广泛使用，基于大数分解难题                   │
│ DSA         │ 数字签名算法，只能签名不能加密                 │
│ ECC         │ 椭圆曲线，相同安全级别密钥更短                 │
│ ElGamal     │ 基于离散对数问题                              │
└─────────────┴───────────────────────────────────────────────┘
```

### RSA 算法

```
RSA 原理:
1. 选择两个大质数 p 和 q
2. 计算 n = p × q
3. 计算 φ(n) = (p-1) × (q-1)
4. 选择公钥 e，满足 1 < e < φ(n)，且 gcd(e, φ(n)) = 1
5. 计算私钥 d，满足 e × d ≡ 1 (mod φ(n))

公钥: (n, e)
私钥: (n, d)

加密: c = m^e mod n
解密: m = c^d mod n

常见密钥长度: 1024位(不安全), 2048位, 4096位
```

```python
from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP
from Crypto.Signature import pkcs1_15
from Crypto.Hash import SHA256

key = RSA.generate(2048)
private_key = key.export_key()
public_key = key.publickey().export_key()

cipher = PKCS1_OAEP.new(RSA.import_key(public_key))
encrypted = cipher.encrypt(b"Secret message")

cipher = PKCS1_OAEP.new(RSA.import_key(private_key))
decrypted = cipher.decrypt(encrypted)
print(decrypted.decode())

message = b"Message to sign"
h = SHA256.new(message)
signature = pkcs1_15.new(RSA.import_key(private_key)).sign(h)

try:
    pkcs1_15.new(RSA.import_key(public_key)).verify(h, signature)
    print("Signature valid")
except:
    print("Signature invalid")
```

### RSA 常见攻击

```
1. 小指数攻击
   - e=3 且消息过小时可能被开方破解
   
2. 共模攻击
   - 相同消息用不同公钥加密，可能被破解
   
3. Wiener攻击
   - 私钥d过小时可被攻击
   
4. 因式分解攻击
   - 弱随机数生成器导致p,q可被分解
   
5. Padding Oracle攻击
   - 利用padding错误信息泄露
```

## 七、数字签名与证书

### 数字签名流程

```
签名过程:
消息 → 哈希 → 用私钥加密哈希 → 签名

验证过程:
消息 → 哈希 → 用公钥解密签名 → 比较两个哈希

作用:
- 验证消息来源
- 验证消息完整性
- 不可否认性
```

### 数字证书

```
┌─────────────────────────────────────────────────────────────┐
│                      X.509 证书结构                          │
├─────────────────────────────────────────────────────────────┤
│ 版本 (Version)                                              │
│ 序列号 (Serial Number)                                      │
│ 签名算法 (Signature Algorithm)                              │
│ 颁发者 (Issuer)                                             │
│ 有效期 (Validity Period)                                    │
│ 主体 (Subject)                                              │
│ 公钥信息 (Subject Public Key Info)                          │
│ 扩展 (Extensions)                                           │
│ 签名 (Signature)                                            │
└─────────────────────────────────────────────────────────────┘
```

### SSL/TLS 握手过程

```
客户端                                    服务器
   │                                        │
   │──── Client Hello ─────────────────────>│
   │     (支持的加密套件、随机数)            │
   │                                        │
   │<─── Server Hello ──────────────────────│
   │     (选择的加密套件、随机数)            │
   │                                        │
   │<─── Certificate ───────────────────────│
   │     (服务器证书)                        │
   │                                        │
   │──── Client Key Exchange ──────────────>│
   │     (加密的预主密钥)                    │
   │                                        │
   │──── Change Cipher Spec ───────────────>│
   │                                        │
   │──── Finished ─────────────────────────>│
   │                                        │
   │<─── Change Cipher Spec ────────────────│
   │                                        │
   │<─── Finished ──────────────────────────│
   │                                        │
   │====== 加密通信开始 =====================│
```

## 八、密钥交换协议

### Diffie-Hellman 密钥交换

```
公开参数: p (大质数), g (生成元)

Alice:                          Bob:
选择私钥 a                       选择私钥 b
计算 A = g^a mod p              计算 B = g^b mod p
        │                              │
        │─────── A ─────────────────>│
        │<─────── B ─────────────────│
        │                              │
计算共享密钥:                    计算共享密钥:
K = B^a mod p                   K = A^b mod p
= (g^b)^a mod p                 = (g^a)^b mod p
= g^(ab) mod p                  = g^(ab) mod p

安全基础: 离散对数问题难以求解
```

```python
from Crypto.Random import get_random_bytes
from Crypto.Protocol.DiffieHellman import DH

alice = DH()
bob = DH()

alice_public = alice.public_key
bob_public = bob.public_key

alice_shared = alice.compute_shared_key(bob_public)
bob_shared = bob.compute_shared_key(alice_public)

print(alice_shared == bob_shared)
```

## 九、常见密码学攻击

### 1. 暴力破解

```bash
hashcat -m 0 -a 3 hash.txt ?a?a?a?a?a?a
```

### 2. 字典攻击

```bash
hashcat -m 0 -a 0 hash.txt rockyou.txt
```

### 3. 彩虹表攻击

```bash
rainbowcrack rtgen md5 loweralpha-numeric 1 7 0 3800 4000 0
rtsort .
rcrack . -h 5f4dcc3b5aa765d61d8327deb882cf99
```

### 4. 中间人攻击

```
攻击者在通信双方之间:
Alice ←→ 攻击者 ←→ Bob

攻击者分别与Alice和Bob建立加密连接
```

### 5. Padding Oracle 攻击

```python
def padding_oracle_attack(encrypted_block, oracle_func):
    intermediate = bytearray(16)
    
    for byte_pos in range(15, -1, -1):
        padding_value = 16 - byte_pos
        
        test_block = bytearray(16)
        for i in range(byte_pos + 1, 16):
            test_block[i] = intermediate[i] ^ padding_value
        
        for guess in range(256):
            test_block[byte_pos] = guess
            if oracle_func(bytes(test_block), encrypted_block):
                intermediate[byte_pos] = guess ^ padding_value
                break
    
    return intermediate
```

### 6. 长度扩展攻击

```
针对 MD5, SHA-1, SHA-256 等基于 Merkle-Damgård 结构的哈希

攻击原理:
- 知道 H(secret || message) 和 message 长度
- 可以计算 H(secret || message || padding || extension)
- 不需要知道 secret

防御: 使用 HMAC
```

## 十、实践练习

### 练习1：识别哈希类型

```python
def identify_hash(hash_string):
    length = len(hash_string)
    
    if length == 32:
        return "可能是 MD5, NTLM, MD4"
    elif length == 40:
        return "可能是 SHA-1"
    elif length == 64:
        return "可能是 SHA-256, SHA-3(256)"
    elif length == 128:
        return "可能是 SHA-512, SHA-3(512)"
    elif hash_string.startswith("$2a$") or hash_string.startswith("$2b$"):
        return "bcrypt"
    elif hash_string.startswith("$6$"):
        return "SHA-512 (Linux shadow)"
    elif hash_string.startswith("$1$"):
        return "MD5 (Linux shadow)"
    else:
        return "未知格式"

print(identify_hash("5f4dcc3b5aa765d61d8327deb882cf99"))
```

### 练习2：Base64 解码

```python
import base64

def decode_base64_recursive(encoded):
    try:
        decoded = base64.b64decode(encoded).decode()
        print(f"Decoded: {decoded}")
        if decoded.endswith("=") or all(c in "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=" for c in decoded):
            return decode_base64_recursive(decoded)
        return decoded
    except:
        return encoded
```

### 练习3：简单加密解密

```python
from Crypto.Cipher import AES
from Crypto.Random import get_random_bytes

def aes_gcm_encrypt(plaintext, key):
    cipher = AES.new(key, AES.MODE_GCM)
    ciphertext, tag = cipher.encrypt_and_digest(plaintext.encode())
    return cipher.nonce, ciphertext, tag

def aes_gcm_decrypt(nonce, ciphertext, tag, key):
    cipher = AES.new(key, AES.MODE_GCM, nonce=nonce)
    plaintext = cipher.decrypt_and_verify(ciphertext, tag)
    return plaintext.decode()

key = get_random_bytes(32)
nonce, ciphertext, tag = aes_gcm_encrypt("Secret message", key)
decrypted = aes_gcm_decrypt(nonce, ciphertext, tag, key)
print(decrypted)
```

## 下一步学习

1. 深入学习 TLS/SSL 协议
2. 学习 PKI 公钥基础设施
3. 了解区块链密码学
4. 学习密码分析技术
