# ToDesk + Computer Use 一条龙 ChatGPT / Codex 安装与 Plus 订阅 Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

一套可直接用于 **Codex / Claude Code / Antigravity**（带 Computer Use 能力）的标准 Agent Skill：
拿到客户的 **ToDesk 连接码** 后，由 Agent 自动推进全流程 —— 检查老号 / 注册新号、安装并登录 Codex 客户端、在 [`yue.plus`](https://yue.plus) 现场拉起付款码、自动读订单页或邮箱提取卡密、完成手机接码（含 4 秒自动轮询与免费换号）以及抓取 Session 自动核对邮箱并兑换 ChatGPT Plus，**全程仅在 7 个明确需要人工确认/扫码的卡点暂停沟通**，目标 10 分钟内交付。

> 接码与低价 Plus 订阅卡密统一来自：**[https://yue.plus](https://yue.plus)**（卡密兑换页：`https://yue.plus/r` 或白标兑换页 `https://goodredeem.shop`）

---

## 核心特性

- **拿到连接码即可开跑**：自动识别客户浏览器是否已登录老号（有老号免注册、已绑手机免接码直接省成本）。
- **7 大精准人工卡点**：ToDesk 授权/Mac 权限、网络预检、邮箱验证码/人机验证、系统安装权限弹窗、接码扫码支付、Plus 扫码支付、最终试发验收 —— 其余全自动推进。
- **三级卡密自动提取**：扫码支付后，优先从 `yue.plus` 订单页直取 -> 其次自动读取操作员本机已登录邮箱中的发货邮件 -> 兜底引导操作员粘贴卡密（绝不索要邮箱密码）。
- **Session 防过期 & 防充错号**：强制付款后再现抓 `chatgpt.com/api/auth/session`（同浏览器/同 Profile），自动核对解析出的目标邮箱与客户邮箱 100% 一致后再提交兑换，收尾自动关闭敏感页并覆盖剪贴板。
- **异常强制汇报（不静默硬扛）**：任何步骤查出异常立刻暂停，按固定 4 项结构（卡住环节 / 原始报错 / 已排查项 / 操作员处理建议）清楚回报。
- **严格合规红线**：严禁代配、安装或推荐任何梯子/代理/VPN；客户需自行准备好可访问 `chatgpt.com` 的网络环境；绝不绕过人机验证或支付流程。

---

## 目录结构

```text
todesk-gpt-plus-concierge/
├── SKILL.md                         # 主技能文件（Agent 直接加载）
├── references/
│   ├── redeem-guide.md              # yue.plus 卡密读取 + 接码 & Plus 完整兑换教程
│   └── customer-scripts.md          # 各卡点发给客户的现成沟通话术
├── README.md
└── LICENSE                          # MIT License
```

---

## 快速安装

### 1. Codex（推荐）

```bash
git clone https://github.com/wwsb196-ai/todesk-gpt-plus-concierge.git ~/.codex/skills/todesk-gpt-plus-concierge
```

安装完成后，在 Codex 中直接输入：

```text
使用 $todesk-gpt-plus-concierge 帮客户处理订单：
ToDesk 设备代码：xxx xxx xxx，临时密码：xxxxxx
我的收卡邮箱：your@email.com
```

### 2. Antigravity / Claude Code（项目级或全局）

将本仓库放到项目的 `.agents/skills/todesk-gpt-plus-concierge/` 目录下即可自动识别并加载。

---

## 五步全流程速览

1. **连机 + 测网 + 查账号**：连上 ToDesk 后测 `chatgpt.com`（不通则立刻暂停让客户自调网络），自动判断已有老号或需注册新号。
2. **注册 ChatGPT**（无号时）：填邮箱 -> 客户给 6 位邮箱验证码 -> 完成注册。
3. **安装 Codex 客户端**：按 Win/Mac 自动下载安装并用 ChatGPT OAuth 登录，判断是否需要手机接码。
4. **`yue.plus` 接码**（需验证时）：在操作员本机打开 `yue.plus` 拉起接码付款码 -> 操作员扫码 -> Agent 自动取卡密、取号、轮询、未收码免费换号、填回验证。
5. **`yue.plus` 开通 Plus + 验收**：在操作员本机打开 `yue.plus` 拉起 Plus 付款码 -> 操作员扫码 -> Agent 自动取卡密、现抓 `session`、核对邮箱、提交兑换、清理敏感标签与剪贴板 -> 刷新网页与 Codex 确认 Plus 亮起。

---

## 免责与合规说明

- 本项目仅用于**经机主明确同意与授权的远程技术协助**。
- 严禁协助或提供任何绕过网络监管的工具或配置；严禁保存、留存或滥用客户账号密码与 Session 凭据。
- 本项目基于 [MIT License](./LICENSE) 开源。
