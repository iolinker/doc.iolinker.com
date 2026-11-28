---
title: 安装与部署
description: 下载二进制文件，用命令行启动 IOLinker Web 服务，以及命令行参数、数据目录、后台运行、HTTPS 与 Docker 部署。
---

# 安装与部署

IOLinker 发布为一个独立的二进制文件。下载后无需安装数据库、中间件或运行环境，在命令行运行它就启动了一个 Web 服务：浏览器访问管理界面，HTTP 接口用于调用工作流。

## 支持平台

| 系统 | 架构 | 安装包 |
| --- | --- | --- |
| macOS | Apple Silicon | `darwin-arm64` |
| macOS | Intel | `darwin-amd64` |
| Linux | x86_64 | `linux-amd64` |
| Linux | ARM64 | `linux-arm64` |
| Linux | ARMv7（树莓派、NAS 等） | `linux-armv7` |
| Windows | x86_64 | `windows-amd64` |

NAS 等设备先用 `uname -m` 确认 CPU 架构，再选安装包。安装包从[官网下载区](https://iolinker.com/#cta)获取。

## 启动

### 1. 解压

```sh
tar -xvf iolinker-standalone-linux-amd64-v2.5.5.tar.gz
```

解压后只有一个可执行文件 `iolinker`（Windows 是 `iolinker.exe`），前端页面和内置技能都在这个文件里。

### 2. 运行

```sh
./iolinker -p 8080
```

看到下面这行就表示服务已启动：

```
visit address: http://localhost:8080
```

- 端口默认是 80。Linux 上监听 80 需要管理员权限，所以示例使用 `-p 8080`。
- 端口被占用时，服务自动改用 9981 起的可用端口，实际地址以 `visit address` 为准。
- macOS 上首次运行如果提示“无法打开”，执行 `sudo xattr -rd com.apple.quarantine ./iolinker` 后重试。
- Windows 上在 PowerShell 中运行 `.\iolinker.exe -p 8080`，保持窗口打开。

macOS 和 Windows 启动后会自动打开浏览器，其他情况手动访问日志中的地址。

### 3. 登录

账号是 `iolinker`，初始密码是 `iolinker.com`。登录后立即通过账户菜单修改密码。

## 命令行参数

| 参数 | 说明 |
| --- | --- |
| `-p, --port` | 监听端口，默认 80 |
| `-d, --domain` | 访问域名，默认 `localhost`；公网部署时填你的域名 |
| `-e, --enable-https` | 启用 HTTPS，默认关闭 |
| `-c, --https-cert` | HTTPS 证书文件路径 |
| `-k, --https-key` | HTTPS 私钥文件路径 |
| `-h, --help` | 显示帮助 |

```sh
./iolinker -p 8080 -d example.com
./iolinker -e -c ./server.crt -k ./server.key -d example.com
```

## 通过 HTTP 接口调用

服务启动后，工作流可以暴露为 HTTP 接口，供其他系统直接调用。在流程中添加[同步 API 触发器](../trigger_sync)或[异步 API 触发器](../trigger_async)，接口地址由流程生成。

## 数据目录

数据保存在可执行文件所在的目录，启动时自动创建：

| 路径 | 内容 |
| --- | --- |
| `iolinker.db` | 数据库 |
| `session/` | 登录会话 |
| `logs/` | 运行日志 |
| `skills/` | 首次启动释放的内置技能 |

- **备份：** 停止服务，复制整个目录。
- **升级：** 停止服务，用新版本的二进制文件替换旧文件，保留其余文件，重新启动。

## 后台运行

Linux 上用 systemd 管理。新建 `/etc/systemd/system/iolinker.service`：

```ini
[Unit]
Description=IOLinker
After=network.target

[Service]
ExecStart=/opt/iolinker/iolinker -p 8080
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now iolinker
```

`ExecStart` 改成实际路径。macOS 上可以用 `nohup ./iolinker -p 8080 &`；Windows 上保持窗口打开，或登记为计划任务。

## 公网访问与 HTTPS

- `-d` 填公网域名，服务用它生成回调和接口地址：`./iolinker -p 8080 -d iolinker.example.com`。
- 由 IOLinker 直接提供 HTTPS：`./iolinker -e -c ./server.crt -k ./server.key -d iolinker.example.com`。
- 使用 Nginx 等反向代理时，IOLinker 监听内网端口，代理负责证书。
- 对外开放前先修改初始密码，并用防火墙或安全组限制来源。

## Docker

```sh
docker volume create iolinker-data
docker run --name iolinker -d -p 8080:80 -e Domain=localhost -v iolinker-data:/app iolinker/iolinker:latest
```

访问 `http://localhost:8080`。容器内数据在 `/app`，挂载卷后重建容器数据不丢失。

## 安全提醒

- 用最小权限的系统账户运行，把文件和命令工具限制在明确的工作目录。
- 外部 HTTP、数据库与 SSH 操作使用受控目标和参数绑定，不要把用户输入直接拼接为命令或 SQL。
- MCP STDIO 只运行经过审查的程序；企微遥控配置用户白名单。
- 模型、Embedding、搜索和 MCP 等外部服务需要网络和凭证；提示词、工具参数和业务数据会按配置发送给它们。
- 分享配置、截图和执行记录前，移除令牌、个人信息及真实业务数据。

## 性能参考

单机实测：异步 API 工作流 QPS 5000 以上，同步 API 工作流 QPS 100 以上；Crontab 工作流可同时启用 10 万个以上；1 核 1G 的机器即可运行。
