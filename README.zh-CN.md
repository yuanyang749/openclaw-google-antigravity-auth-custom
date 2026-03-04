# OpenClaw Google Antigravity Auth（自定义版）

[![语言](https://img.shields.io/badge/语言-中文-red)](./README.zh-CN.md)
[![Language](https://img.shields.io/badge/Language-English-blue)](./README.md)
[![最近提交](https://img.shields.io/github/last-commit/yuanyang749/openclaw-google-antigravity-auth-custom)](https://github.com/yuanyang749/openclaw-google-antigravity-auth-custom/commits/main)

一个用于 `google-antigravity` OAuth 的 OpenClaw 自定义插件，使用你自己的 Google OAuth 客户端凭据。

> English version: [README.md](./README.md)

## 为什么需要它
上游版本移除了原始 `google-antigravity-auth` 路径。本插件提供一个**可选、自主维护**的方案，使用你自己的 `clientId` 和 `clientSecret`。

## 仓库结构与文件用途
- `index.ts` - 插件运行时实现（注册 provider、OAuth 流程、token 交换、回调处理）。
- `openclaw.plugin.json` - 插件清单与配置 schema（`clientId`、`clientSecret`）。
- `README.md` - 英文使用说明。
- `README.zh-CN.md` - 中文使用说明。

## 快速开始（完整流程）
1. 将本插件目录放到你的 workspace 插件路径下。
2. 在 `~/.openclaw/openclaw.json` 中增加插件加载路径和插件 entry。
3. 填入你自己的 `clientId` 和 `clientSecret`。
4. 重启网关：
   ```bash
   openclaw gateway restart
   ```
5. 执行授权命令（不是测试命令）：
   ```bash
   openclaw models auth login --provider google-antigravity
   ```

## 在 `openclaw.json` 中配置

```json
{
  "plugins": {
    "load": {
      "paths": [
        "/root/.openclaw/workspace/plugins/google-antigravity-auth"
      ]
    },
    "entries": {
      "google-antigravity-auth": {
        "enabled": true,
        "config": {
          "clientId": "YOUR_CLIENT_ID",
          "clientSecret": "YOUR_CLIENT_SECRET"
        }
      }
    }
  }
}
```

## 如何获取 `clientId` / `clientSecret`

1. 打开 Google Cloud Console：https://console.cloud.google.com/
2. 创建或选择一个项目。
3. 启用所需 API（至少 OAuth 相关及你的业务需要的 API）。
4. 进入 **APIs 与服务 → OAuth 同意屏幕**，完成必填项。
5. 进入 **APIs 与服务 → 凭据 → 创建凭据 → OAuth 客户端 ID**。
6. 选择应用类型：
   - Desktop app（推荐本地/CLI 场景），或
   - Web application（需要显式管理回调 URI 的场景）。
7. 创建并复制：
   - `clientId`（形如 `xxxx.apps.googleusercontent.com`）
   - `clientSecret`
8. 回填到 `openclaw.json`：

```json
"config": {
  "clientId": "YOUR_CLIENT_ID",
  "clientSecret": "YOUR_CLIENT_SECRET"
}
```

## 安全建议
- 不要将真实 OAuth 密钥提交到公共仓库。
- 生产环境请使用环境级密钥注入。
- 若发生泄露，请立即轮换密钥。

## 免责声明 / 风险说明
- 本插件由社区维护，**不是** Google/OpenClaw 官方组件。
- 使用本插件可能触发第三方风控或导致账号限制/封禁。
- 你需要自行承担合规、访问控制、账单和账号安全责任。
- 作者/维护者按“现状”提供，不对账号损失、服务中断或间接损害承担责任。

## 授权命令
```bash
openclaw models auth login --provider google-antigravity
```
