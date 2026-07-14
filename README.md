# HR 提效 · Kiro 插件工具包

面向 HR / 职能同学的 [Kiro](https://kiro.dev) 开箱即用工具包。一个文件夹 + 一段提示词，让 Kiro 自动装好三个高频能力，Windows / Mac 通用。

## 包含能力

| 能力 | 作用 |
|------|------|
| **markitdown** | 读 PPT / PDF / Word / Excel，扔文件进去就能提取、总结、对比 |
| **netease-email** | 连网易企业邮箱，收 / 查 / 发邮件让 Kiro 代劳 |
| **dws 钉钉** | 钉钉全家桶：找人、通讯录、群聊、待办、审批、考勤、日志、文档、云盘、听记、邮箱等 |

## 怎么用（3 步）

1. 把整个仓库文件夹放到 Kiro 打开的工作区；
2. 打开 `安装提示词.txt`，整段复制粘贴给 Kiro；Kiro 会自动判断系统、逐步安装并验证；
3. 配合 Kiro：填你自己的企业邮箱（建议用授权码）、执行 `dws auth login` 用本人钉钉扫码授权。

详见 [`README_先看这个.md`](./README_先看这个.md)。

## 目录结构

```
.
├── README_先看这个.md          面向使用者的说明
├── 安装提示词.txt              复制给 Kiro 的提示词（Win/Mac 通用）
├── 给Kiro的安装说明_Windows.md  Windows 安装步骤（Kiro 读）
├── 给Kiro的安装说明_Mac.md      macOS 安装步骤（Kiro 读）
└── dws钉钉技能/                钉钉官方开源 Agent Skill（见下方致谢）
```

## 关于 `dws钉钉技能/` 目录（第三方开源）

本仓库内的 `dws钉钉技能/` 目录来自钉钉官方开源项目 **DingTalk Workspace CLI (dws)**，遵循其 **Apache-2.0** 许可证，随包附带以便开箱即用。相关 `LICENSE`、`NOTICE` 已原样保留在该目录中。

- 官方仓库：https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli
- 版权与许可归原项目所有；本仓库仅做整合分发，未修改其内容。

> `dws` 命令行工具本身需按官方文档单独安装并用钉钉扫码授权，本目录仅为供 Kiro 读取的技能说明。

## 安全说明

- 邮箱账号密码只写在你**本机**的 Kiro 配置里，仓库内均为占位符，无任何真实凭证。
- dws 授权走钉钉官方 OAuth 扫码，仅能访问你本人权限范围内的数据。

## License

本仓库中**除 `dws钉钉技能/` 目录外**的原创内容采用 [MIT](./LICENSE) 许可证；`dws钉钉技能/` 目录沿用其原始的 Apache-2.0 许可证。
