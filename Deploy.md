# Ayakaleaf 文档站部署

本站使用 Mintlify，内容与导航由本仓库的 MDX 和 `docs.json` 管理。要部署编辑器，请阅读 [独立版](https://github.com/adm-cube-infra/Ayakaleaf/blob/server-pro/Deploy.md) 或 [Cube 集成版](https://github.com/adm-cube-infra/Ayakaleaf/blob/cube-server-pro/Deploy.md)。无需安装 MongoDB、Redis、TeX Live 或统一认证即可预览文档。

## 本地预览

准备 Git、Node.js LTS 与 npm，以普通用户执行。

```bash
git clone https://github.com/adm-cube-infra/Ayakaleaf-docs.git
cd Ayakaleaf-docs
npx --yes mint validate
npx --yes mint broken-links
npx --yes mint dev --port 3200
```

打开 `http://localhost:3200`，逐项检查多语言切换、中文私有部署章节、图片、字体和仓库链接。端口冲突时换用空闲端口。校验失败时核对 docs.json 的页面路径和文件大小写。按 Ctrl+C 结束预览。

## 发布

使用已授权的 Mintlify 项目连接 GitHub 仓库 `adm-cube-infra/Ayakaleaf-docs`，选择 `main` 和包含 `docs.json` 的仓库根目录。先查看构建日志和平台预览域名。使用自有域名时按托管平台为该项目给出的目标配置 DNS，等待域名验证和 HTTPS 生效。打开首页及中文子页面，直接刷新深层链接并确认资源正常加载。若站点仅供内部使用，发布前先核对可见性和访问策略。

后续更新先在本地验证再发布。出现故障时恢复上次可用提交并重新部署。`mint dev` 仅用于预览。当前仓库未提供离线生产静态导出和自托管服务包，使用上述托管路径需要另有相应的项目权限。
