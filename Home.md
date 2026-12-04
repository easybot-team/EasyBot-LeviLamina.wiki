<p align="center">
  <img src="https://raw.githubusercontent.com/easybot-team/EasyBot-LeviLamina/main/docs/logo.png" alt="EasyBot-LeviLamina" width="140" height="140">
</p>

<h1 align="center">EasyBot-LeviLamina</h1>

<p align="center">EasyBot 的基岩版桥接模组：把 BDS + LeviLamina 服务器接入 QQ 群</p>

---

EasyBot-LeviLamina 运行在 Minecraft 基岩版服务端（BDS + LeviLamina）里，负责把服务器和 EasyBot 主程序连起来。装好之后，游戏聊天会同步到 QQ 群，群消息会进游戏，玩家进出和死亡有播报，游戏账号可以和 QQ 账号绑定，主程序还能远程执行命令、查询在线列表。

和 Bukkit 版最大的区别是：这里不需要 Geyser，也不需要 Floodgate。服务器本身就是基岩版，玩家名和 UUID 直接取自服务端，插件在服务端进程内工作，没有 Java 层，也没有代理层。基岩版皮肤不是 URL 形式，插件上报空的 `skin_url`，由主程序回退到默认头像。

## 功能一览

| 功能 | 状态 | 说明 |
| --- | --- | --- |
| 游戏消息同步到 QQ | 支持 | 转发玩家聊天；`/esay` 可主动发一条 |
| QQ 消息同步到游戏 | 支持 | 文本、@、图片、文件、表情、回复 |
| 玩家加入 / 退出播报 | 支持 | 可设冷却，避免刷屏 |
| 玩家死亡播报 | 支持 | 带死因；击杀者优先取实体名 |
| 群聊登录校验 | 支持 | 进服时向主程序校验，可由主程序踢出 |
| 账号绑定 | 支持 | 游戏内取验证码，群里输入完成绑定 |
| 跨平台绑定确认 | 支持 | 已绑定其它平台时走二次确认 |
| 绑定成功 / 解绑通知 | 支持 | 绑定后可在控制台执行命令 |
| 群内 @ 提醒 | 支持 | 标题、副标题、提示音 |
| 远程执行命令 | 支持 | 回调返回命令输出 |
| 服务器信息 / 玩家列表 | 支持 | 供主程序面板展示 |
| 聊天过滤 | 支持 | 长度、关键词、玩家名 / UUID |
| 假人过滤 | 支持 | 跳过 `isSimulated()` 实体 |

## 三步接入

1. 在 EasyBot 主程序里添加服务器，拿到这台服务器专属的 `ws://` 地址和 token
2. 把 Release 里的 `EasyBot-LeviLamina-server-windows-x64.zip` 解压到服务端的 `plugins/`（部分整合包是 `mods/`）
3. 启动服务器，把地址和 token 填进 `plugins/EasyBot-LeviLamina/config/config.json`，然后 `/easybot reload` 或重启

控制台出现下面这行，说明已经接通：

```
身份验证成功, 服务器名: 你的服务器名
```

完整的操作步骤、每一步的预期输出，见 [[快速开始]]。

## 运行环境

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows x64 |
| 服务端 | BDS + LeviLamina，默认按 `26.20.3` 编译 |
| EasyBot 主程序 | 提供 Bridge 地址与 token，Bridge 端口默认 `26990` |
| 网络 | 插件到主程序可达；只支持 `ws://`，不支持 `wss://` |

## 文档目录

- [[快速开始]] — 从零跑通整条链路，含绑定演示与检查清单
- [[安装]] — 版本选择、安装方式、升级、卸载、安全注意事项
- [[配置]] — 全部配置项逐条说明，附默认配置与推荐组合
- [[功能]] — 每项功能的工作方式、触发条件和边界
- [[命令]] — 游戏内命令、管理命令、群内交互
- [[常见问题]] — 连接、绑定、消息、事件、构建的排查手册
- [[开发与构建]] — 本地编译、目录结构、线程模型、Bridge 协议
- [[平台差异]] — 与 Bukkit 版的功能对照，哪些能力在基岩版不适用

## 相关项目

| 项目 | 说明 |
| --- | --- |
| [easybot-bridge](https://github.com/easybot-team/easybot-bridge) | 主程序与服务器之间的通信协议 |
| [easybot-bukkit](https://github.com/easybot-team/easybot-bukkit) | Bukkit / Paper 版本，功能最全 |
| [Easybot-Velocity](https://github.com/easybot-team/Easybot-Velocity) | Velocity 代理端版本 |
| [easybot-mod](https://github.com/easybot-team/easybot-mod) | Forge / NeoForge / Fabric 版本 |
| [easybot-mcdr](https://github.com/easybot-team/easybot-mcdr) | MCDReforged 版本 |
| [EzbotSup](https://github.com/easybot-team/EzbotSup) | 面板一键部署 |
| [easybot-issues](https://github.com/easybot-team/easybot-issues) | 各端问题统一收集 |

遇到问题请到 [easybot-issues](https://github.com/easybot-team/easybot-issues/issues/new/choose) 反馈，附上服务端 LeviLamina 版本、模组版本，把 `debug` 打开复现一次并附日志。EasyBot 主程序的使用文档在 <https://docs.inectar.cn/>。

## 许可

MIT © 2026 阿清
