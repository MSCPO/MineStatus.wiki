# API 文档

注：请求方式均为 **GET/POST**

## 基岩版服务器

>当你的服务器是基岩版服务器时可用

**请求地址**：API地址 + /bedrock/

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

``` json
{
  "online": true, // 服务器状态，类型：布尔值
  "players": {
    "online": 366, // 服务器在线人数，类型：数字
    "max": 2000 // 服务器最大人数，类型：数字
  },
  "delay": 71.90477900030601, // 服务器的延迟，类型：数字
  "version": "", // 服务器的版本，类型：字符串
  "motd": {
    "plain": "", //服务器 Motd 的纯文本格式
    "html": "", //服务器 Motd 的 Html 格式（有颜色）
    "minecraft": "", //服务器 Motd 的 Minecraft color codes 格式
    "ansi": "" //服务器 Motd 的 ANSI 编码格式
  }, // 服务器的 Motd ，支持多种编码
  "icon": "" // 服务器的图标，编码格式：Base64（基岩版服务器大多无图标）
}
```
示例：https://api.example.com/bedrock/?ip=play.example.com

## Java版服务器

>当你的服务器是Java版服务器时可用

**请求地址**：API地址 + /java/

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

``` json
{
  "online": true, // 服务器状态，类型：布尔值
  "players": {
    "online": 366, // 服务器在线人数，类型：数字
    "max": 2000 // 服务器最大人数，类型：数字
  },
  "delay": 71.90477900030601, // 服务器的延迟，类型：数字
  "version": "", // 服务器的版本，类型：字符串
  "motd": {
    "plain": "", //服务器 Motd 的纯文本格式
    "html": "", //服务器 Motd 的 Html 格式（有颜色）
    "minecraft": "", //服务器 Motd 的 Minecraft color codes 格式
    "ansi": "" //服务器 Motd 的 ANSI 编码格式
  }, // 服务器的 Motd ，支持多种编码
  "icon": "" // 服务器的图标，编码格式：Base64
}
```

示例：https://api.example.com/java/?ip=play.example.com

## 未知服务器类型

>当你不知道服务器是基岩版还是Java版时可用

**请求地址**：API地址

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

``` json
{
  "online": true, // 服务器状态，类型：布尔值
  "players": {
    "online": 366, // 服务器在线人数，类型：数字
    "max": 2000 // 服务器最大人数，类型：数字
  },
  "delay": 71.90477900030601, // 服务器的延迟，类型：数字
  "version": "", // 服务器的版本，类型：字符串
  "motd": {
    "plain": "", //服务器 Motd 的纯文本格式
    "html": "", //服务器 Motd 的 Html 格式（有颜色）
    "minecraft": "", //服务器 Motd 的 Minecraft color codes 格式
    "ansi": "" //服务器 Motd 的 ANSI 编码格式
  }, // 服务器的 Motd ，支持多种编码
  "icon": "" // 服务器的图标，编码格式：Base64
}
```

示例：https://api.example.com/?ip=play.example.com