# API 文档

注：请求方式均为 **GET/POST**

## 基岩版服务器

>当你的服务器是基岩版服务器时可用

**请求地址**：API地址 + /bedrock/

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

示例：https://api.example.com/bedrock/?ip=play.example.com

## Java版服务器

>当你的服务器是Java版服务器时可用

**请求地址**：API地址 + /java/

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

示例：https://api.example.com/java/?ip=play.example.com

## 未知服务器类型

>当你不知道服务器是基岩版还是Java版时可用

**请求地址**：API地址

**参数表**
|字段|值|
|:---:|:---:|
|ip|服务器IP|

示例：https://api.example.com/?ip=play.example.com