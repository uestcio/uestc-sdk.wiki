# UESTC Documentation / 官方文档

  简洁、可靠且功能强大的 [UESTC](http://portal.uestc.edu.cn) 集成 SDK 平台。

## Installation / 安装

通过 Npm 安装：

```bash
$ npm install uestc
```

安装并将项目添加到依赖库中：

```bash
$ npm install uestc --save
```

安装并将项目添加到开发依赖库中：

```bash
$ npm install uestc --save-dev
```

## Tests / 测试

  单元测试：

```bash
$ npm install
$ npm test
```

  代码覆盖率测试：

```bash
$ npm install
$ npm run test-ci
```

## Getting Start / 开始使用

```js
var sdk = require('uestc');
var app = sdk.getApp();
```

* sdk 变量为 [Sdk](Sdk) 静态类。
* app 变量为 [Application](Application) 类的实例。