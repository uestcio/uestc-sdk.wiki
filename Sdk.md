# Sdk Class / 应用程序类型

  SDK 系统的内建类型，用来表示 __Sdk本身__ 及全局相关功能。

## Import / 导入

可由 Node.js 的 require 语句导入。

```js
var sdk = require('uestc');
```

## Methods / 方法组

Application 类型的所有公开实例方法。

### config / 配置

配置程序的行为。

Signature / 函数签名： 

```csharp
public void config(object options);
```

* `options` 为 __参数对象__ （ object / 对象 ）
* `返回值` 为 __空__ （ void / 空类型 ）

options 的可能内容如下（ keys ）：

* `fast` : 高速模式开关 （ bool / 布尔值 ），默认为 `true` 。
* `cache` : 缓存模式开关 （ bool / 布尔值 ），默认为 `true` 。
* `collect` : 匿名数据收集开关 （ bool / 布尔值 ），默认为 `true` 。
* `period` : 自动更新间隔 （ int / 整型 ），默认为 `10` 。

> 由于目前根本没有实现这些功能，所以配置任何参数并不影响程序的运行。

选项说明（仅仅是构想）：

* __高速模式__ 采用缓存优先机制，即对于固有参数查询内容（如用户的课程、成绩、考试安排），使用相应的接口函数访问时会返回本地缓存的结果，同时后台向服务器发出请求以更新数据。由于 Sdk 本身具有自动请求更新功能，默认间隔为 10 分钟，故告诉模式的平均时延为 5 分钟，即可能函数返回的是数分钟之前的数据。但通过此机制可以大幅度提高相应速度，增强用户体验。

* __缓存模式__ 采用本地 json 存储，通过建立副本以保障在程序退出后仍然可以保留核心数据，在下次进入程序时可以大幅度提高初始化速度，减少不必要的网络访问。

* __匿名数据收集开关__ 开启后会将用户无关数据，如各个接口的调用频率、错误日志等信息传送到开发者的后台服务器上（不用担心，我还没有服务器），以方便定位程序的漏洞，从而更好的改善该项目。

* __自动更新间隔__ 为程序自动请求固有参数查询内容的时间间隔，以保证事件订阅的及时响应和高速模式的运转。

Example / 示例：

```js
var sdk = require('uestc'); //已初始化
sdk.config({fast: false});
```

### create / 创建实例

创建新的应用程序实例。

Signature / 函数签名： 

```csharp
public void create();
```

* `返回值` 为 __程序实例__ （ [Application](Application) / 应用程序类型 ）

Example / 示例：

```js
var sdk = require('uestc');
var application = sdk.create();

// or

var application = require('uestc').create();
```

_重要说明：每次使用 `require('uestc').create()` 产生的是不同的 `Application` 实例。_

__不推荐使用此方法。__


### single / 获取实例

获取一个应用程序实例。

Signature / 函数签名： 

```csharp
public void single();
```

* `返回值` 为 __程序实例__ （ [Application](Application) / 应用程序类型 ）

Example / 示例：

```js
var sdk = require('uestc');
var application = sdk.single();

// or

var application = require('uestc').single();
```

_重要说明：每次使用 `require('uestc').single()` 产生的是想同的 `Application` 实例。_

__推荐使用此方法。__