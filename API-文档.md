# API 文档

> 请求方式均为 **GET**。
> - `ip` 为**必填**查询参数，缺失时返回 **HTTP 422**（参数校验错误）。
> - `cache` 为**可选**查询参数，默认 `true`（使用缓存）；填 `false` 时跳过缓存、强制实时查询。查询结果默认缓存 10 分钟。

## 错误说明（通用）

| 场景 | HTTP 状态 | 响应体 |
| :--- | :---: | :--- |
| 未提供 `ip` 参数 | 422 | `{ "detail": [ { "type": "missing", "loc": ["query", "ip"], "msg": "Field required" } ] }` |
| 服务器不可达 / 查询失败 | 200 | `{ "error": "错误信息" }` |

## 基岩版服务器

> 当你的服务器是基岩版服务器时可用

**请求地址**：API地址 + `/bedrock/`

**参数表**

| 字段 | 必填 | 说明 |
| :---: | :---: | :--- |
| ip | 是 | 服务器IP/地址，例如 `play.example.com` |
| cache | 否 | 是否使用缓存，默认 `true`；`false` 强制实时查询 |

请求示例：
- `https://api.example.com/bedrock/?ip=play.example.com`
- `https://api.example.com/bedrock/?ip=play.example.com&cache=false`

成功响应（HTTP 200）：

```json
{
  "online": true,
  "players": {
    "online": 366,
    "max": 2000
  },
  "delay": 71.90477900030601,
  "version": "1.21",
  "motd": {
    "plain": "服务器 Motd 纯文本格式",
    "html": "服务器 Motd 的 Html 格式（有颜色）",
    "minecraft": "服务器 Motd 的 Minecraft color codes 格式",
    "ansi": "服务器 Motd 的 ANSI 编码格式"
  },
  "icon": ""
}
```

## Java版服务器

> 当你的服务器是Java版服务器时可用

**请求地址**：API地址 + `/java/`

**参数表**

| 字段 | 必填 | 说明 |
| :---: | :---: | :--- |
| ip | 是 | 服务器IP/地址，例如 `play.example.com` |
| cache | 否 | 是否使用缓存，默认 `true`；`false` 强制实时查询 |

请求示例：
- `https://api.example.com/java/?ip=play.example.com`
- `https://api.example.com/java/?ip=play.example.com&cache=false`

成功响应（HTTP 200）：

```json
{
  "online": true,
  "players": {
    "online": 366,
    "max": 2000
  },
  "delay": 71.90477900030601,
  "version": "1.21",
  "motd": {
    "plain": "服务器 Motd 纯文本格式",
    "html": "服务器 Motd 的 Html 格式（有颜色）",
    "minecraft": "服务器 Motd 的 Minecraft color codes 格式",
    "ansi": "服务器 Motd 的 ANSI 编码格式"
  },
  "icon": ""
}
```

### 获取服务器图标

在 `ip` 参数值后追加 `/icon`，接口直接返回服务器图标的 **PNG 图片**（`image/png`）。

请求示例：
- `https://api.example.com/java/?ip=play.example.com/icon`

| 场景 | HTTP 状态 | 返回内容 |
| :--- | :---: | :--- |
| 成功 | 200 | PNG 图片（`image/png`） |
| 服务器不可达 / 无图标 / 数据异常 | 404 | `{ "detail": "错误信息" }` |

`cache` 参数同样生效；图标数据与状态查询共用同一份缓存。

## 未知服务器类型

> 当你不知道服务器是基岩版还是Java版时可用

**请求地址**：API地址（根路径）

**参数表**

| 字段 | 必填 | 说明 |
| :---: | :---: | :--- |
| ip | 是 | 服务器IP/地址，例如 `play.example.com` |
| cache | 否 | 是否使用缓存，默认 `true`；`false` 强制实时查询 |

请求示例：
- `https://api.example.com/?ip=play.example.com`
- `https://api.example.com/?ip=play.example.com&cache=false`

成功响应（HTTP 200）：

```json
{
  "online": true,
  "players": {
    "online": 366,
    "max": 2000
  },
  "delay": 71.90477900030601,
  "version": "1.21",
  "motd": {
    "plain": "服务器 Motd 纯文本格式",
    "html": "服务器 Motd 的 Html 格式（有颜色）",
    "minecraft": "服务器 Motd 的 Minecraft color codes 格式",
    "ansi": "服务器 Motd 的 ANSI 编码格式"
  },
  "icon": ""
}
```