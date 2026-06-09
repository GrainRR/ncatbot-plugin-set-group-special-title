# set_group_special_title

群成员专属头衔插件。

## 安装方式

将 `/path/to/your/ncatbot` 替换为你的 NcatBot 项目目录。

```bash
cd /path/to/your/ncatbot/plugins
git clone https://github.com/GrainRR/ncatbot-plugin-set-group-special-title.git set_group_special_title
```

安装完成后，重启机器人即可加载插件。

## 功能

- 群成员申请自己的专属头衔
- 群主或管理员为其他成员发放专属头衔
- 限制头衔长度：最多 6 个汉字或 12 个半角字符

## 命令

```text
#申请头衔 头衔
#发放头衔 @成员 头衔
```

## 权限

- `#申请头衔`：群成员均可使用。
- `#发放头衔`：仅群主和管理员可使用。
