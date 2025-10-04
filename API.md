# Bloret Launcher Web API

## 概述

Bloret Launcher 的 web.py 模块提供了一个内置的 HTTP 服务器，用于处理 OAuth 认证、插件安装确认和相关操作。该服务器在端口 25252 上运行，提供了一系列 API 端点来支持 Launcher 的功能。

## 基础信息

- **主机**: localhost
- **端口**: 25252
- **基础URL**: http://localhost:25252

## API 端点

### 1. Bloret Passport OAuth 认证

#### GET /login/Bloret-PassPort

处理 Bloret Passport 的 OAuth 认证回调。

**参数**:
- `code` (可选): OAuth 认证码

**响应**:
- 成功时返回 OAuth 认证成功页面
- 失败时返回错误页面

**流程**:
1. 用户在 OAuth 提供商处完成认证后被重定向到此端点
2. 服务器使用认证码向验证服务器发起请求
3. 根据验证结果返回成功或失败页面

### 2. 插件管理

#### GET /plugin/add

统一的插件添加端点，支持确认和安装操作。

**参数**:
- `action` (可选): 操作类型，可选值为 `confirm` 或 [install](file://g:\Work\git\Bloret-Launcher\modules\install.py#L0-L0)，默认为 `confirm`
- `list` (可选): 插件列表 URL，用于获取插件信息
- `download` (可选): 插件下载链接
- `name` (可选): 插件名称
- `master` (可选): 插件作者
- [version](file://g:\Work\git\Bloret-Launcher\.github\workflows\refresh-version.py#L54-L54) (可选): 插件版本

**操作类型**:

##### action=confirm (默认)

显示插件安装确认页面。

**参数组合**:
1. 提供 `list` 参数：从指定 URL 获取插件信息
2. 提供 `name` 和 `download` 参数：使用查询参数中的插件信息

**响应**:
- 成功时返回插件安装确认页面
- 失败时返回错误页面

##### action=install

执行插件安装操作。

**必需参数**:
- `download`: 插件下载链接

**响应**:
- 成功时返回插件安装成功页面
- 失败时返回错误页面

#### GET /plugin/confirm (已弃用)

插件安装确认页面（已合并到 [/plugin/add](#get-pluginadd)）。

#### GET /plugin/install (已弃用)

插件安装操作（已合并到 [/plugin/add](#get-pluginadd)）。

### 3. 静态资源

#### GET /index.css

提供 CSS 样式表文件。

**响应**:
- 成功时返回 CSS 文件内容
- 文件不存在时返回 404 错误

## 页面样式规范

所有网页界面都遵循统一的设计规范：

1. **背景图片**:
   - URL: `http://pcfs.eno.ink:20009/api/img/Takanashi-Hoshino?ratio=16_9`
   - 样式: 缩放并居中显示，不重复

2. **设计风格**:
   - 使用 Apple Liquid Glass 设计风格
   - 毛玻璃效果背景容器
   - 渐变色彩背景

## 错误处理

API 使用以下 HTTP 状态码：

- `200`: 请求成功
- `400`: 请求参数错误
- `404`: 资源未找到
- `500`: 服务器内部错误

所有错误都会返回一个用户友好的错误页面，包含详细的错误信息。

## 安全考虑

1. OAuth 认证使用 app_id 和 app_secret 进行验证
2. 插件安装前需要用户确认，防止恶意插件安装
3. 所有页面都使用 HTTPS 资源（背景图片除外）

## 使用示例

### OAuth 认证流程

1. 用户被重定向到 OAuth 提供商
2. 认证完成后，用户被重定向回: `http://localhost:25252/login/Bloret-PassPort?code=AUTH_CODE`
3. 服务器验证认证码并显示结果页面

### 插件安装流程

显示插件确认页面:

请将用户导向 http://localhost:25252/plugin/add?list=<插件 list 清单>


## 注意事项

1. 服务器在模块导入时自动启动
2. 所有页面都针对中文环境进行了优化
3. 插件安装是同步操作，会阻塞当前请求线程直到安装完成
4. 插件安装结果通过网页直接反馈给用户