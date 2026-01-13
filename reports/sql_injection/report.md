# SQL注入漏洞报告
## 漏洞描述
- **漏洞类型**：SQL注入（OWASP Top 10 #1）
- **风险等级**：高危（CVSS 9.1）
- **影响范围**：可导致数据库泄露、服务器沦陷

## 复现步骤
1. 使用Burp Suite拦截登录请求  
   ![Burp拦截示例](https://i.imgur.com/8cGfF7P.png)
2. 修改用户名参数为：`' OR 1=1-- `
3. 成功绕过登录验证

## 修复方案
```python
# 参数化查询（Python示例）
cursor.execute("SELECT * FROM users WHERE name=%s", (name,))
