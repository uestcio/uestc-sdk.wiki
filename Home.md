# UESTC Documentation / 官方文档

  简洁、可靠且功能强大的 [UESTC](http://portal.uestc.edu.cn) 集成 API 工具。

## Installation / 安装

```bash
$ npm install uestc
```

## Tests / 测试

```bash
$ npm install
$ npm test
```

## Getting Start / 开始使用

```js
var sdk = require('uestc');
var app = sdk();
```

返回的 app 变量为 [Application](Application) 类的实例。