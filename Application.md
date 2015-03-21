# Application Class / 应用程序类型

  SDK 系统的内建类型，用来表示 __应用程序__ 及其相关功能。


## Instantiation / 实例化

可由 [uestc](Home) 模块的 `create` 方法产生。

```js
var sdk = require('uestc');
var application = sdk.create();

// or

var application = require('uestc').create();
```

_重要说明：每次使用 `require('uestc').create()` 产生的是不同的 `Application` 实例。_

__不推荐使用此方法。__

可由 [uestc](Home) 模块的 `single` 方法产生。

```js
var sdk = require('uestc');
var application = sdk.single();

// or

var application = require('uestc').single();
```

_重要说明，每次使用 `require('uestc').single()` 产生的是相同的 `Application` 实例。_

__推荐使用此方法。__

## Structure / 组成

```js
{
  identify: [Function function],
  on: [Function function],
  reset: [Function function],
  searchForCourse: [Function function],
  searchForPeople: [Function function],
}
```

## Methods / 方法组

Application 类型的所有公开实例方法。


<!--### getLatestNotices / 获取最新公告

获得一定数量的最新的公告列表（对象数组）。

Signature / 函数签名： 

```csharp
public void getLatestNotices(int limit, string type, Function callback);
```

* `limit` 为 __公告数量__ （ `int` / 整型 ），按公告发布时间由后向前计数。
* `type` 为 __公告类型__ （ `string` / 公告类型字符串 ）
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Notice`](Notice)`[] notices>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）

Example / 示例：

```js
var application; //已初始化
application.getLatestNotices(10, '教学管理' ,function(err, notices) {
  !err && console.log('最新的公告为《' + notices[0].title + '》');
  // -> 最新的公告为《关于2011级体育选修II（体质测试）最后一次补测时间安排的通知》
});
```
-->

### identify / 登陆

获得学号和密码对应的用户。

Signature / 函数签名： 

```csharp
public User identify(string username, string password, Function callback);
```

* `username` 为 __用户学号__ （ `string` / 字符串 ）
* `password` 为 __用户密码__ （ `string` / 字符串 ）
* `callback` 为 __回调函数__ （ `Function<Error err, `[`User`](User)` user>` / 函数 ）
* `返回值` 为 __该学号对应的用户__ （ [`User`](User) / 用户 ）

Example / 示例：

```js
var application; //已初始化
var username = '2012019050031';
var password = '123456';

application.identify(username, password, function (err, user) {
  !err && console.log('User ' + user.id + ' has logged in!');
  // -> User 2012019050031 has logged in!  
});
```

_注1：函数返回的用户和回调函数返回的用户为同一个用户实例，函数本身会立刻返回，回调函数会在登陆结果产生后返回。_

_注2：可以同时登陆多个用户，只需保存每次登陆后返回的用户实例即可，每个用户具有独立的缓存和 Cookie 。_

_注3：对于每个学号只产生一个用户实例，两次调用同一学号返回的是相同的用户实例。_

### searchForCourses / 查找课程

获得含有指定条件的课程列表（对象数组）。

Signature / 函数签名： 

```csharp
public void searchForCourses(object options, Function callback);
```

* `options` 为 __课程条件__ （ `object` / 对象 ）
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Course`](Course)`[] courses>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）

options 的可能内容如下（ keys ）：

* `name` : 课程名称 （ `string` / 字符串 ）
* `department` : 开课院系名称 （ `string` / 字符串 ）
* `instructor` : 教师姓名 （ `string` / 字符串 ）
* `grade` : 上课年级 （ `int` / 整型 ），可为入学年份如 `2014` 或 年级如 `3` 。
* `type` : 课程类别 （ `string` / 课程类型字符串 ）

Example / 示例：

```js
var application; //已初始化
var options = {
  instructor: '徐世中',
  grade: 2013
};
application.searchForCourses(options ,function(err, courses) {
  !err && console.log('徐世中总共在 2013 级教' + courses.length + '门课');
  // -> 徐世中总共在 2013 级教 1 门课
});
```


### searchForPeople / 查找人员

获得含有指定信息的人员列表（对象数组）。

Signature / 函数签名： 

```csharp
public void searchForPeople(string term, int limit, Function callback);
```

* `term` 为 __人员信息__ （ `string` / 字符串 ），可以为全部或部分学号、姓名、学院名称等。
* `limit` 为 __人数上限__ （ `int` / 整型 ）
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Person`](Person)`[] people>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）

Example / 示例：

```js
var application; //已初始化
var term = '2012019050';
application.searchForPeople(term, 100, function(people) {
    !err && console.log('2012级通信5班共有 ' + people.length + ' 人');
    // -> 2012级通信5班共有 29 人
}); 
```


### reset / 重置

将当前的 Application 重新设置为初始状态。

Signature / 函数签名： 

```csharp
public void reset();
```

* `返回值` 为 __空__ （ `void` / 空 ）

Example / 示例：

```js
var application; //已初始化
application.reset();
```

### on / 订阅事件通知

订阅该应用程序的指定事件通知。

Signature / 函数签名： 

```csharp
public void on(string event, Function callback);

* `event` 为 __订阅的通知类型__ （ `string` / 应用事件字符串 ）
* `callback` 为 __回调函数__ （ `Function<Error err, Unknown res>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）

可订阅的内容有：

* 暂无。

<!-- * `notice` 为 __新通告发布__ ，订阅的返回类型为 （ [`Notice`](Notice) / 公告 ）-->

Example / 示例：

```js
var application; //已初始化

application.on('notice', function (notice) {
  !err && console.log('教务处发布了一篇名为《' + notice.title + '》的新公告');
  // -> 教务处发布了一篇名为《关于2011级体育选修II（体质测试）最后一次补测时间安排的通知》的新公告
});
```