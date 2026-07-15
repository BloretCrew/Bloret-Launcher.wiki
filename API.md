# Bloret Launcher Web API

## 概述

Bloret Launcher 内置 HTTP 服务（`modules/web.py`），监听本地端口 **25252**，用于：

- Bloret PassPort OAuth 回调
- 插件安装确认 / 商店投递
- 遥控器 / 手柄等页面
- **Plugin Web API**（`/api/v1/*`，供外部程序与插件调用）

> 进程内插件（主题、钩子、面板、Agent）请优先阅读：**[插件开发规范](插件开发规范)**（文首有「插件能做什么」）。

## 基础信息

| 项 | 值 |
|----|-----|
| 主机 | `localhost` / `127.0.0.1` |
| 端口 | `25252` |
| 基础 URL | `http://localhost:25252` |

---

## 1. Bloret Passport OAuth 认证

### GET `/login/Bloret-PassPort`

处理 Bloret Passport 的 OAuth 认证回调。

**参数**:

- `code`（可选）: OAuth 认证码

**响应**: 成功 / 失败 HTML 页面。

---

## 2. 插件交互页面（HTML）

### GET `/plugin/add`

统一插件添加入口（确认或安装）。

**参数**:

| 参数 | 说明 |
|------|------|
| `action` | `confirm`（默认）或 `install` |
| `list` | 插件信息 JSON 的 URL |
| `download` | 插件 ZIP 下载 URL |
| `name` / `master` / `version` | 可选元数据 |
| `oauth` | 部分场景需要 |
| `redirect` | 成功后跳转 URL（可选） |

**商店一键安装（推荐，无 OAuth）**:

```text
bloret://plugin/install?download=https://.../plugin.zip&id=...&name=...&version=...
```

启动器已在运行：`POST http://127.0.0.1:25252/plugin/store/propose`（仅投递确认队列，禁止静默安装）。

### GET `/plugin/confirm`、`/plugin/install`

旧版路径，功能已并入 `/plugin/add`，仍可能可用。

---

## 3. Plugin Web API（`/api/v1`）

> **规则**  
> - 内置业务接口以 **GET** 为主  
> - **插件自定义路由**（`web.routes`）支持 **GET / POST / PUT / DELETE / PATCH**  
> - 多数 `/api/v1/*` **必须携带 `oauth`**  
> - 可选 `redirect=<url>`（主要用于 GET 成功跳转）  
> - 写配置会触发进程内钩子 **`config.changed`**

### OAuth 参数

推荐 JSON 并 URL 编码：

```text
oauth={"name":"APP_NAME","secret":"APP_SECRET"}
```

兼容：`APP_NAME:APP_SECRET`、`oauth_name` + `oauth_secret` 等。  
服务端会向 Bloret PassPort 校验应用。

### 通用响应

成功：

```json
{ "status": "success", "message": "...", "data": { } }
```

失败：

```json
{ "status": "error", "message": "原因" }
```

### 端点列表

| 路径 | 说明 |
|------|------|
| `/api/v1/ping` | 健康检查 |
| `/api/v1/system/info` | 系统与路径信息 |
| `/api/v1/launch/items` | 启动项列表 |
| `/api/v1/launch/start?version=` | 启动游戏（走插件 launch 钩子） |
| `/api/v1/passport/status` | 通行证登录状态 |
| `/api/v1/passport/sync-accounts` | 同步账户 |
| `/api/v1/passport/prepare-launch-account` | 启动前账户准备 |
| `/api/v1/minecraft/accounts` | Minecraft 账户配置（摘要） |
| `/api/v1/config/get?key=` | 读配置 |
| `/api/v1/config/set?key=&value=` | 写配置（→ `config.changed`） |
| `/api/v1/activity/get` | 活动信息 |
| `/api/v1/activity/refresh` | 刷新活动 |
| `/api/v1/versions/list` | **结构化版本列表** |
| `/api/v1/mods/list?version=` | **指定版本 Mods 列表** |
| `/api/v1/resourcepacks/list?version=` | **资源包列表** |
| `/api/v1/plugin/install?download=&name=` | 安装插件 |
| `/api/v1/plugin/list` | 插件列表 |
| `/api/v1/plugin/uninstall?name=` | 卸载 |
| `/api/v1/plugin/enable?name=` | 启用 |
| `/api/v1/plugin/disable?name=` | 禁用 |
| `/api/v1/plugin/info?name=` | 插件详情 |
| `/api/v1/plugin/{plugin_id}/...` | **插件注册路由**（GET/POST/PUT/DELETE/PATCH） |
| `/api/v1/help` | 规则与路径清单 |

更完整的字段说明见主仓库 `PLUGIN_WEB_API.md`。

**示例 — 启动游戏**:

```text
GET http://localhost:25252/api/v1/launch/start?version=1.20.4&oauth=...
```

**示例 — 列出版本**:

```text
GET http://localhost:25252/api/v1/versions/list?oauth=...
```

**示例 — 启用插件**:

```text
GET http://localhost:25252/api/v1/plugin/enable?name=com.example.demo&oauth=...
```

---

## 4. 静态资源

### GET `/index.css` 等

返回遥控器 / 插件确认页等样式与脚本。

---

## 错误处理

| 状态码 | 含义 |
|--------|------|
| 200 | 成功 |
| 302 | 带 `redirect` 时的跳转 |
| 400 | 参数错误 |
| 401 | OAuth 失败 |
| 404 | 未找到 |
| 500 | 服务器错误 |

---

## 安全

1. `/api/v1` 依赖 PassPort 应用 OAuth，勿泄露 app secret。  
2. 插件安装前应有用户确认。  
3. 仅监听本机；勿将 25252 暴露到公网。  
4. 进程内 Python 插件等同本地代码执行，只安装可信插件。详见 [插件开发规范](插件开发规范)。

---

## 注意事项

1. 启动器运行时服务才可用。  
2. 安装 ZIP 可能较慢，请等待页面反馈。  
3. 进程内扩展（钩子 / 主题 / 面板 / Agent）**不是**仅靠 Web API 完成，需按 [插件开发规范](插件开发规范) 编写 `plugin.json` 与可选 `main.py`。
