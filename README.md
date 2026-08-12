# GMIPSec for OpenWrt

基于 OpenWrt 的国密 IPsec VPN 实现，支持 SM2 / SM3 / SM4。
目前源码暂不开放，有需要提供编译器进行编译期限版本进行验证
---

# 项目简介

本项目是在 OpenWrt 平台上实现的国密 IPsec VPN 方案，支持：

- SM2
- SM3
- SM4
- GM/T 0024-2014
- GM/T 0024-2023
- IKEv1
- 国密双证书
- SDF 硬件密码接口
- LuCI Web 配置界面

主要面向：

- OpenWrt 路由器
- 工业网关
- 4G VPN 网关
- 嵌入式 Linux 设备

目前已在以下平台测试：

- MT7628
- MT7621
- X86/64
---

# 功能特性

## 国密算法支持

| 类型 | 算法 |
|---|---|
| 加密 | SM4-CBC |
| 完整性校验 | SM3 |
| 签名 | SM2 |
| PRF | SM3 |
| DH组 | MODP2048 |

---

# 支持功能

- 国密 IPsec VPN
- 国密双证书
- NAT-T
- DPD
- Tunnel Mode
- LuCI WebUI
- 软件密码
- SDF 硬件密码接口

---

# 已验证互通

目前已完成与以下设备互通：

| 厂商 | 状态 |
|---|---|
| Hillstone | 已验证 |
| Fisec | 已验证 |
| H3C | 已验证 |
| 阿里云国密VPN | 已验证 |
欢迎更多设备互通测试。

---

# Web 管理界面

支持 LuCI 配置页面：

- 启用/关闭
- 本地/对端子网
- 算法选择
- DPD 配置

---

# 开发过程中遇到的问题

开发过程中主要解决了：

- Transform ID 兼容
- Vendor ID
- SM2 双证书处理
- DN/ID 解析
- NAT-T
- DPD
- Proposal 协商
- OpenWrt 平台适配

---

# 当前硬件平台

当前硬件原型基于：

- MT7628
- OpenWrt
- 4G LTE 模块
- 工业网关方案

---

# 项目路线图

- IKEv2 支持
- 更多厂商互通
- 更完善 WebUI
- 自动重连
- 更多硬件平台支持

---

# 欢迎互通测试

如果你有：

- 国密 VPN 网关
- IPsec 设备
- OpenWrt 平台
- SM2/SM3/SM4 环境

欢迎一起测试互通。

---

# 免责声明

本项目目前主要用于：

- 技术研究
- 互通验证
- OpenWrt/嵌入式开发交流


请根据实际需求自行评估使用风险。
