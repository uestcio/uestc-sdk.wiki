# Application Class / 应用程序类型

  SDK 系统的内建类型，用来表示单独的 __应用程序__ 及其相关功能。

## Instantiation / 实例化

可由 `uestc` 模块作为函数调用后直接产生。

```js
var application = require('uestc')();
```

## Methods / 方法组

Application 类型的所有公开方法。

### login / 登陆

获得学号和密码对应的用户。（会自动尝试登陆）

Signature / 函数签名： 

```csharp
public User login(string username, string password);
```

* `username` 为 __用户学号__ （ string / 字符串 ）
* `password` 为 __用户密码__ （ string / 字符串 ）
* `返回值` 为 __该学号对应的用户__ （ [User](User) / 用户 ）

Example / 示例：

```js
var application; //已初始化
var username = '2012019050031';
var password = '123456';
var user = application.login(username, password);
```

### reset / 重置

将当前的 Application 重新设置为初始状态。

Signature / 函数签名： 

```csharp
public void reset();
```

* `返回值` 为 __空__ （ void / 空 ）

Example / 示例：

```js
var application; //已初始化
application.reset();
```
