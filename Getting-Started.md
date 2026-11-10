# 安装与登录

1. 在 Minecraft 1.21.1 的 NeoForge 专用服务器 `mods/` 中放入 RabbitAuth JAR。玩家客户端无需安装 RabbitAuth。
2. 在 `server.properties` 中设置 `online-mode=false`，启动服务器以生成 `config/rabbitauth/`。
3. 玩家首次进服用 `/r <密码> <确认密码>`，以后用 `/l <密码>`。

| 指令 | 用途 |
| --- | --- |
| `/r` 或 `/register` | 注册，需要输入密码和确认密码 |
| `/l` 或 `/login` | 登录，需要输入密码 |
| `/changepassword <旧密码> <新密码>` | 已认证玩家修改密码 |
| `/rabbitauth resetpassword <玩家> <新密码>` | 控制台或已认证的等级 4 管理员重置密码 |

默认密码长度为 8–120 个 UTF-16 代码单元，参数中不能含空格。认证后恢复玩家位置和背包同步。
