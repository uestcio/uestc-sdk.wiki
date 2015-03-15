# Application Class / 应用程序类型

  SDK 系统的内建类型，用来表示单独的 __应用程序__ 及其相关功能。

## Instantiation / 实例化

可由 `uestc` 模块作为函数调用后直接产生。

```js
var application = require('uestc')();
```

## Static Fields / 静态字段

Application 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Application 类型的所有公开实例字段。

无。

## Static Methods / 静态方法

Application 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Application 类型的所有公开实例方法。

### getLatestNotices / 获取最新公告

获得一定数量的最新的公告列表。

Signature / 函数签名： 

```csharp
public List<Notice> getLatestNotices(int limit, Enum<Notice.types> type=0);
```

* `limit` 为 __公告数量__ （ int / 整型 ），按公告发布时间由后向前计数。
* `type` 为 __公告类型__ （ Enum<[Notice](Notice).types> / 公告类型枚举 ）
* `返回值` 为 __小于或等于指定数量的公告列表__ （ List<[Notice](Notice)> / 公告列表 ）

Example / 示例：

```js
var application; //已初始化
var people = application.getLatestNotices(10, Notice.types.educationAdministartion);
```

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

### searchForCourse / 查找课程

获得含有指定条件的课程列表。

Signature / 函数签名： 

```csharp
public List<Person> searchForPerson(object options);
```

* `options` 为 __课程条件__ （ object / 对象 ）
* `返回值` 为 __含有该信息的人员列表__ （ List<[Person](Person)> / 人员列表 ）

options 的可能内容如下（ keys ）：

* `name` : 课程全部或部分名称 （ string / 字符串 ）
* `department` : 开课院系名称 （ string / 字符串 ）
* `instructor` : 教师姓名 （ string / 字符串 ）
* `grade` : 上课年级 （ string / 字符串 ），为入学年份如 2012 。
* `type` : 课程类别 （ Enum<[Course](Course).types> / 课程类型枚举 ）

Example / 示例：

```js
var application; //已初始化
var options = {
  name: '微积分',
  instructor: '傅英定'
};
var courses = application.searchForCourse(options); // 傅英定教授开设的微积分课程列表
```


### searchForPerson / 查找人员

获得含有指定信息的人员列表。

Signature / 函数签名： 

```csharp
public List<Person> searchForPerson(string term);
```

* `term` 为 __人员信息__ （ string / 字符串 ），可以为全部或部分学号、全部或部分姓名、学院 / 部分名称等。
* `返回值` 为 __含有该信息的人员列表__ （ List<[Person](Person)> / 人员列表 ）

Example / 示例：

```js
var application; //已初始化
var term = '2012019050';
var people = application.searchForPerson(term); // 2012级通信5班的全体人员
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

### subscribe / 订阅事件通知

订阅该应用程序的指定事件通知。

Signature / 函数签名： 

```csharp
public Subscription<typeof(type)> subscribe(Enum<Event.appTypes> type, Function<ErrorType error, Unknown data> callback);
```

* `type` 为 __订阅的通知类型__ （ Enum<Event.appTypes> / 用户订阅类型枚举 ）
* `callback` 为 __订阅的回调函数__ （ Function<[ErrorType](ErrorType) error, Unknown data> / 参数为错误类型和不确定类型的函数 ），`data` 的类型依 `type` 确定。
* `返回值` 为 __指定类型的订阅__ （ [Subscription](Subscription)<typeof(type)> / 与 type 的类型相关的订阅类型 ）

Example / 示例：

```js
var application; //已初始化
application.subscribe(Event.appTypes.noticeAnnouncement, function (error, notice) {
  console.log('教务处发布了一篇名为' + notice.title + '的新公告');
});
```
