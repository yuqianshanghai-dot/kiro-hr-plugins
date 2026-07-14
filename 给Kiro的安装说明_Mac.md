# 给 Kiro 的安装说明（Kiro 请逐步执行）

> 目标系统：**macOS**（终端为 zsh / bash）。命令分隔可用 `&&` 或分行。

本文件是安装说明。请按顺序为当前用户安装 3 个能力：
1. markitdown（MCP 插件，读 PPT/PDF/Word/Excel）
2. netease-email（MCP 插件，读网易企业邮箱）
3. dws 钉钉（CLI 工具 + Kiro 技能）

执行原则：
- 每一步执行后做验证，失败时先诊断环境（是否有 python3/pip3、Node/npm、Homebrew、网络），再重试或告知用户具体缺什么。
- 涉及写配置文件时，如目标文件已存在内容，必须**合并**，不要整体覆盖。
- macOS 上 Python 请用 `python3` / `pip3`；若系统未装，建议用 Homebrew：`brew install python`。

---

## 步骤 1：安装 markitdown MCP 插件

作用：把 PPT / PDF / Word / Excel 转成 Markdown 文本。

安装方式（优先 A，失败退 B）：
- **A（推荐）**：确认已安装 uv。若已装，MCP 直接用 `uvx markitdown-mcp` 运行，无需预装包。
  - 检查：`uv --version`
  - 没装 uv 可安装：`curl -LsSf https://astral.sh/uv/install.sh | sh`（或 `brew install uv`）
- **B（备选）**：用 pip 安装：`pip3 install markitdown-mcp`，之后用 `python3 -m markitdown_mcp` 或生成的 `markitdown-mcp` 可执行文件运行。

写入 MCP 配置（见步骤 4 的合并后配置）。

---

## 步骤 2：安装 netease-email MCP 插件

作用：读取 / 搜索 / 发送网易企业邮箱邮件。

安装：`pip3 install mcp-email-server`，运行参数为 `stdio`。
（若 `mcp-email-server` 命令不在 PATH，用 `python3 -m mcp_email_server stdio`，或用 `uvx mcp-email-server stdio`。）

**重要：邮箱账号密码必须由用户本人填写**，不要使用任何示例值。请向用户询问以下 3 项并填入配置：
- 用户的企业邮箱地址（如 `xxx@yourcompany.com`）
- 邮箱登录名（通常同邮箱地址）
- 邮箱密码或客户端授权码（建议用授权码）

其余为固定值：
- IMAP 服务器：`imap.qiye.163.com`
- 端口：`993`
- SSL：`true`

---

## 步骤 3：安装 dws 钉钉（CLI + 技能）

dws 由两部分组成，都要装：

### 3.1 安装 dws CLI（命令行工具）
在终端执行官方安装脚本（macOS）：
```bash
curl -fsSL https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/scripts/install.sh | sh
```
若因 GitHub 网络失败，改用 Gitee 国内镜像：
```bash
DWS_GITEE_REPO=DingTalk-Real-AI/dingtalk-workspace-cli curl -fsSL https://gitee.com/DingTalk-Real-AI/dingtalk-workspace-cli/raw/main/scripts/install.sh | sh
```
或用 npm 镜像（需 Node.js）：
```bash
npm install -g dingtalk-workspace-cli --registry=https://registry.npmmirror.com
```
安装后验证：`dws --version`
（若提示 command not found，可能是 PATH 未刷新，重开终端或 `source ~/.zshrc` 后重试。）

### 3.2 安装 dws 的 Kiro 技能（本安装包已自带）
官方安装脚本不会把技能装到 Kiro 目录，需手动放置。
把本安装包内的 `dws钉钉技能` 文件夹，整体复制到用户目录：
```
目标：~/.kiro/skills/dws
```
即最终应存在 `~/.kiro/skills/dws/SKILL.md`。
参考命令（把 <本包路径> 换成实际路径）：
```bash
mkdir -p ~/.kiro/skills
cp -R "<本包路径>/dws钉钉技能" ~/.kiro/skills/dws
```

### 3.3 授权登录钉钉
提示用户执行（会唤起浏览器，用钉钉扫码授权本人账号）：
```bash
dws auth login
```
无浏览器环境用：`dws auth login --device`
验证登录：`dws auth status`（看到 Refresh Token 有效即可）

> 说明：若组织未开启 CLI 访问权限，登录时会引导向管理员申请，审批通过后重新 `dws auth login`。授权绑定用户本人钉钉账号，权限范围即本人权限。

---

## 步骤 4：写入 MCP 配置文件

目标文件：`~/.kiro/settings/mcp.json`
如文件已存在，把下面两个 server 合并进 `mcpServers`；如不存在则新建。
**注意把 netease-email 的邮箱三项换成用户本人填写的值。**

```jsonc
{
  "mcpServers": {
    "markitdown": {
      "command": "uvx",
      "args": ["markitdown-mcp"],
      "env": { "FASTMCP_LOG_LEVEL": "ERROR" },
      "disabled": false,
      "autoApprove": ["convert_to_markdown"]
    },
    "netease-email": {
      "command": "mcp-email-server",
      "args": ["stdio"],
      "env": {
        "MCP_EMAIL_SERVER_ACCOUNT_NAME": "yourcompany",
        "MCP_EMAIL_SERVER_EMAIL_ADDRESS": "【用户本人企业邮箱】",
        "MCP_EMAIL_SERVER_USER_NAME": "【用户本人企业邮箱】",
        "MCP_EMAIL_SERVER_PASSWORD": "【用户本人邮箱密码/授权码】",
        "MCP_EMAIL_SERVER_IMAP_HOST": "imap.qiye.163.com",
        "MCP_EMAIL_SERVER_IMAP_PORT": "993",
        "MCP_EMAIL_SERVER_IMAP_SSL": "true"
      },
      "disabled": false,
      "autoApprove": ["list_available_accounts", "list_emails_metadata", "get_emails_content", "list_mailboxes"]
    }
  }
}
```

> 若步骤 1 采用了 pip 安装（方式 B），把 markitdown 的 `command`/`args` 换成对应的运行命令（如 `python3` + `["-m","markitdown_mcp"]`，或 pip 生成的可执行文件绝对路径）。同理 netease-email 若用 module 方式运行，改成 `python3` + `["-m","mcp_email_server","stdio"]`。命令请用可执行文件的**绝对路径**（macOS 下 GUI 应用可能读不到 shell 的 PATH），可用 `which uvx` / `which mcp-email-server` 获取。

写完后请让 Kiro 重新加载 MCP 服务器。

---

## 步骤 5：验证

- markitdown：找一个 PDF/PPT/Word/Excel，调用 convert_to_markdown 看是否返回文本。
- netease-email：调用 list_mailboxes / list_emails_metadata 看是否连接成功。
- dws：执行 `dws contact user search --query "<任意同事名>" --format json` 看是否返回结果。

三项都通过即安装完成。任一失败，给出具体报错和缺失依赖的解决办法。
