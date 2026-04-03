# 🚀 Fortinet Deploy To FortiGate

一个用于 **自动部署证书到 FortiGate 防火墙** 的 Certd 插件，支持证书导入、SSL VPN 证书切换以及历史证书清理。

---

## ✨ 功能特性

- 🔐 自动导入证书（CRT + KEY）
- 🔄 自动切换 SSL VPN 使用的新证书
- 🧹 自动清理历史旧证书
- 🏷️ 自动生成带时间戳的证书名称
- 🌐 支持指定 VDOM
- ⚙️ 基于 FortiGate REST API

---

## 📦 插件信息

| 项目 | 内容 |
|------|------|
| 名称 | FortinetDeployToFortiGate |
| 类型 | deploy 插件 |
| 版本 | 1.0.0 |
| 作者 | ainuoyan |

---

## 🧩 使用方式

将插件导入 Certd 系统后，在页面中填写相关参数即可，无需手动编写配置文件。

---

## 🧩 输入参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| cert | ✅ | 前置任务输出的证书（包含 crt 和 key） |
| fortigateIp | ✅ | FortiGate 管理地址 |
| fortigatePort | ✅ | 管理端口（默认 443） |
| apiToken | ✅ | FortiGate API Token |
| vdom | ✅ | VDOM（默认 root） |
| certBaseName | ✅ | 证书基础名称，实际名称会自动拼接时间戳，建议不超过 25 个字符 |
| switchSslVpn | ❌ | 是否自动切换 SSL VPN 证书，默认开启 |
| cleanOldCerts | ❌ | 是否清理历史证书，默认开启 |

---

## ⚙️ 使用前准备

### 1. 创建 API 用户

在 FortiGate 上操作：

System → Administrators → REST API Admin

### 2. 权限要求

API 用户需要具备以下权限：

- 系统配置权限（必选）
- VPN 配置权限（可选，仅在启用 SSL VPN 切换时需要）

---

## 🚀 工作流程

### Step 1. 查询当前 SSL VPN 证书
获取当前正在使用的证书名称。

### Step 2. 清理历史证书（可选）
查找名称包含 certBaseName 的证书并删除未使用的旧证书。

### Step 3. 生成新证书名称
格式：{certBaseName}-YYYYMMDDHHMMSS

### Step 4. 导入新证书
通过 FortiGate REST API 导入证书与私钥。

### Step 5. 切换 SSL VPN 证书（可选）
切换 servercert 并尝试删除旧证书。

---

## ⚠️ 注意事项

- API 请求默认关闭服务端证书校验
- 请确保 FortiGate 管理接口可访问
- 删除证书操作不可恢复

---

## 📄 License

MIT License
