# OpenFlux SparkLink Keyboard Extension

> **OpenFlux Hub** 设备扩展包（Extension SDK v1）— 星闪悦动（SparkLink）方案磁轴键盘 WebHID 驱动

## 扩展元信息

| 字段 | 值 |
| :--- | :--- |
| 仓库 | `OpenFlux-Hub/ext-sparklink-keyboard` |
| Extension ID | `sparklink-keyboard` |
| 类型 | `device` |
| SDK API Version | `1` |
| 权限 | `webhid`, `storage`, `notify` |
| 提供能力 | `cap:rgb.live-frame@1`, `cap:profile.slot@1` |

## 架构说明

- 独立自包含扩展仓库，无跨父目录依赖；共享宿主依赖（`react`、`lucide-react`、`@openflux/ui-kit`）由运行时统一注入。
- 与主程序底座完全解耦，打包为 `.afext` 后经由 6 项 `verify-ext` 安全门禁校验与 Ed25519 签名分发，按需安装、独立启停、卸载零残留。

## 当前状态

> 仓库已完成初始化，待扩展源码与签名包验收后正式推送发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 官方扩展索引：[OpenFlux-Hub/extension-registry](https://github.com/OpenFlux-Hub/extension-registry)
- 开源协议：MIT License
