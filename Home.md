# 2FA 项目 Wiki（Apple Design 重构版）

> **English:** See the [English README](https://github.com/mazongYY/2fa/blob/main/README.md) for deployment and usage instructions. The full Wiki is maintained in Simplified Chinese.

2FA 是部署在 Cloudflare Workers 上的自托管两步验证密钥管理工具。本仓库（[`mazongYY/2fa`](https://github.com/mazongYY/2fa)）基于开源项目 [`wuzf/2fa`](https://github.com/wuzf/2fa) 进行界面与工程规范重构：Web 端与浏览器扩展默认采用全新设计的 **Apple Design** 主题（Apple HIG 令牌、Liquid Glass 毛玻璃层次、流畅弹簧物理动效与 WCAG AA 对比度），并内置扩充版网站 Logo 词典与站点 HTML 图标自动发现能力。

项目采用 [MIT 许可证](https://github.com/mazongYY/2fa/blob/main/LICENSE)（Copyright (c) 2024 wuzf, Copyright (c) 2026 mazongYY）。

## 从这里开始

| 你想做什么           | 阅读顺序                                                                         |
| -------------------- | -------------------------------------------------------------------------------- |
| 第一次使用           | [快速开始](Quick-Start) → [日常使用](User-Guide)                                 |
| 部署自己的实例       | [部署指南](Deployment) → [配置参考](Configuration) → [安全与隐私](Security)      |
| 从其他验证器迁移     | [导入与导出](Import-and-Export) → [备份与恢复](Backup-and-Restore)               |
| 在手机或浏览器里取码 | [PWA 与离线使用](PWA) / [浏览器扩展](Browser-Extension)                          |
| 更换或制作界面主题   | [主题与自定义代码](Themes) → [自定义代码示例](Custom-Code-Examples)              |
| 配置异地备份         | [备份与恢复](Backup-and-Restore) → [远程存储配置](Cloud-Storage)                 |
| 更新已部署的实例     | [升级与回滚](Upgrade-and-Rollback)                                               |
| 排查问题             | [常见问题与故障排查](FAQ)                                                        |
| 接入 API 或参与开发  | [API 参考](API-Reference) → [系统架构](Architecture) → [开发与贡献](Development) |

## 本分支核心特性

- **Apple Design 默认主题**：亮/暗双色板对齐 Apple HIG 令牌（`#f2f2f7` / `#000000` 背景、`#0071ec` / `#0974df` 强调色、`16px` 圆角、WCAG AA ≥ 4.5:1 对比度），扩展与主站视觉统一。
- **网站 Logo 自动识别与抓取**：内置高频品牌、国内云（阿里云/腾讯云/华为云）、自托管面板（1Panel/宝塔/青龙/哪吒/Portainer/Proxmox 等）词典，支持中文连写前缀匹配；服务名包含任意公网域名或 URL 时，自动通过 `/api/favicon/:domain` 安全解析目标站点 HTML `<link rel="icon">` / `apple-touch-icon`（严格拦截内网地址与 SVG 以防 SSRF/XSS）。
- **验证码与账户管理**：支持 TOTP、HOTP 与 Steam Guard（5 位字符，支持 Watt Toolkit `.mpo` / `.mafile` 导入）；扫码、粘贴截图、拖拽图片快速录入，多维度搜索排序与服务聚合。
- **多端离线与自动备份**：支持手机 PWA 离线使用、浏览器扩展自动填码，以及 WebDAV / S3 / OneDrive / Google Drive 定时自动备份（配置 `ENCRYPTION_KEY` 启用 AES-256-GCM 加密）。
- **可控上游维护与协作规范**：已禁用自动跟随上游定时同步（移除 `fork-sync.yml`），人工审查跟进上游更新；开放 Issues 与 PR，提供 YAML 表单、双语 PR 模板，并执行英文 Conventional Commits + Emoji 提交规范（[`.github/COMMIT_CONVENTION.md`](https://github.com/mazongYY/2fa/blob/main/.github/COMMIT_CONVENTION.md)）。

## 使用前了解这几件事

1. **单管理员密码模型**：当前没有多用户隔离注册系统，持有管理权限的人可以访问实例中的验证密钥。
2. **数据加密需要 `ENCRYPTION_KEY`**：配置后由 Worker 执行 AES-256-GCM 加解密；请将原值单独保存至密码管理器，丢失后无法恢复已有加密数据与备份。
3. **离线缓存位于可信设备**：网页与扩展离线缓存未附加额外密码保护，请在受信任设备上启用。HOTP 计数器推进需要联网。
4. **恢复备份会覆盖现有账户**：操作前请先导出备份；需合并账户时请使用批量导入。
5. **原地升级**：下游一键部署仓库通过 **Sync Upstream** 手动更新，保留原 Worker、KV 与 `ENCRYPTION_KEY`，详见[升级与回滚](Upgrade-and-Rollback)。
6. **主题与自定义代码安全**：完整（v2）主题与自定义代码同源运行，仅安装可信来源。页面异常时访问 `/?safeMode=1` 进入安全模式。

## 界面预览

![桌面端账户管理界面](https://raw.githubusercontent.com/mazongYY/2fa/main/docs/images/screenshot-desktop.png)

[查看手机界面](https://raw.githubusercontent.com/mazongYY/2fa/main/docs/images/screenshot-mobile.png) · [查看平板界面](https://raw.githubusercontent.com/mazongYY/2fa/main/docs/images/screenshot-tablet.png)

## 项目入口

[源代码](https://github.com/mazongYY/2fa) · [一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/mazongYY/2fa) · [社区主题目录](https://github.com/wuzf/2fa-theme-mytheme) · [报告问题](https://github.com/mazongYY/2fa/issues) · [开发与贡献](Development) · [私密报告安全漏洞](https://github.com/mazongYY/2fa/security/advisories/new)
