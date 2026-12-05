# VM Orchestrator

基于 Windows 与 VMware Workstation Pro 的多客户虚拟机运营管理系统。

[下载正式版本](https://github.com/popowk/VM-Orchestrator/releases/latest) · [版本记录](https://github.com/popowk/VM-Orchestrator/releases)

## 功能

- **虚拟机管理**：黄金模板完整克隆、开关机、快照、重装、资源与客户实例管理。
- **黄金模板**：从 Windows ISO 或现有模板制作，预装 Guest Agent V2，支持 OOBE 独立注册和 Sysprep 封装。
- **软件更新**：审核便携 ZIP，识别版本，支持公开 GitHub Release、HTTPS 镜像及代理，按软件独立检查、单台或批量下发；新建或重装的客户机可自动接收已启用推送的软件，首次安装默认不启动。
- **远程运维**：Guest Agent V2 心跳、WSS、CMD / PowerShell、文件传输、只读截图、应用状态与远程 Agent 升级。
- **客户门户与思博**：自助开关机、快照、重装、预设操作、公告、额度、订单开通、续费与到期管理。
- **系统维护**：正式 Release 一键升级、SHA-256 校验、静态资源热更新、代码备份与失败回滚；可预览和人工清理符合条件的历史文件。

## 安装与升级

环境：Windows 宿主机、VMware Workstation Pro、64 位系统级 Python 3.11+、Windows PowerShell。

1. 下载正式 ZIP，解压到独立目录，双击 `Install-All.cmd`。默认安装到 `D:\VMware\VM-Orchestrator`。
2. 双击 `Start-VM-Orchestrator.cmd` 启动，访问 <http://127.0.0.1:8765>。Guest HTTPS 网关使用 8766 端口。
3. 后续从后台「系统更新」升级；手动升级前停止 Host，备份数据并从独立目录运行安装程序。`Manage.cmd` 提供日常运维入口，`Repair-Stuck-Update.cmd` 用于更新故障恢复。
4. 思博插件位于 `integrations/sibhosting/public/plugins/host/vmo_vmware`，需部署到思博服务器，Host 更新不会自动更新远端 PHP 插件。

## 黄金模板

宿主机双击 `template_build/00-Export-GuestToolkit.cmd`，将导出的完整工具包复制到未封装的 BUILD 虚拟机。

在虚拟机内安装 Windows、VMware Tools 和系统级 Python 3.11+ 后，执行 `01-Prepare-And-Verify.cmd` → `03-Check-Status.cmd` → 人工检查账户及凭据 → `02-Verify-And-Seal.cmd`，确认 `SEAL` 后自动封装关机。封存后不要再次启动源模板。详见 [黄金模板制作指南](template_build/README.md)。

## 软件自动更新

后台上传单顶层目录的便携 ZIP，登记软件名称及 EXE/BAT/CMD 启动文件。可绑定公开 HTTPS Release 源；唯一 ZIP 时文件名留空，多 ZIP 可指定文件名或 `{version}` / `{tag}` 模板。自动检查与客户自动推送分别启用；可手动立即检查。校验成功才激活新版本，不自动降级或重复发布。Guest Agent 需要 v2.0.27+。

## 安全

- 不将管理端直接暴露到公网，保留客户与管理员权限隔离。
- 更新不应覆盖数据库、密钥、客户身份、黄金模板或 BUILD 磁盘；升级前备份并在测试环境验收。
- 黄金模板不得预置客户凭据；空间清理须按后台预览和确认流程执行。
- GitHub CI 不替代真实 Windows、VMware 与思博环境的部署验证。
