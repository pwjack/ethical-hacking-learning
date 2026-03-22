# Web 安全学习路线图

现有笔记已覆盖**网络层侦察与扫描**及部分 Python Web 脚本思路；**Web 应用**是渗透测试与 SRC/Bug Bounty 的主战场，建议按下列顺序扩展（每步配合靶场练习）。

## 1. 必会概念：OWASP Top 10

当前版本见：<https://owasp.org/www-project-top-ten/>  

建议掌握（能口述原理 + 在靶场复现 Low/Medium 级别）：

- 失效的访问控制（IDOR、越权）  
- 加密与敏感数据（HTTPS、传输与存储）  
- 注入（SQL、命令、LDAP 等）  
- 不安全设计 / 安全配置错误  
- XSS（反射/存储/DOM）与 CSRF 基础  
- 失效的认证与会话管理  

## 2. 工具链（与现有笔记衔接）

- **代理**：Burp Suite Community（免费）或 OWASP ZAP — 与 [`reconnaissance/vulnerability-scanning.md`](../reconnaissance/vulnerability-scanning.md) 中 ZAP 章节一致。  
- **扫描**：Nuclei、Nikto — 已在漏洞扫描笔记中出现；注意**手工验证**扫描结果。  
- **SQL 注入**：sqlmap — 见扫描笔记；先手工理解语句再自动化。  
- **目录/参数 fuzz**：ffuf、feroxbuster — 见信息收集笔记。  

## 3. 推荐学习资源（外链）

- OWASP Web Security Testing Guide（WSTG）  
- PortSwigger Web Security Academy（免费实验室）  
- MDN / HTTP 规范 — 深入理解请求头、Cookie、SameSite 等  

## 4. 与本仓库其他章节的顺序建议

1. 完成 [`foundations/network-fundamentals.md`](../foundations/network-fundamentals.md) 中 HTTP 基础  
2. 完成 [`foundations/python-security.md`](../foundations/python-security.md) 中 `requests` 与目录扫描示例  
3. 在 [`practice/labs-and-checklist.md`](../practice/labs-and-checklist.md) 中选 Web 类靶场逐项勾选  

后续你可在此目录下自行新增笔记，例如：`owasp-injection-deep-dive.md`、`authentication-session.md`（文件名用主题即可，不必再加数字前缀）。
