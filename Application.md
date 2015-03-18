# Application Class / 应用程序类型

  SDK 系统的内建类型，用来表示 __应用程序__ 及其相关功能。

## Instantiation / 实例化

可由 `uestc` 模块作为函数调用后直接产生。

```js
var sdk = require('uestc');
var application = sdk();

// or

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
public Promise<List<Notice>> getLatestNotices(int limit, Enum<Notice.types> type=Notice.types.all);
```

* `limit` 为 __公告数量__ （ int / 整型 ），按公告发布时间由后向前计数。
* `type` 为 __公告类型__ （ Enum\<[Notice](Notice).types\> / 公告类型枚举 ），默认为所有类型。
* `返回值` 为 __返回公告列表的许诺__ （ [Promise](https://www.promisejs.org/)\<List\<[Notice](Notice)\>\> / 公告列表许诺 ）

Example / 示例：

```js
var application; //已初始化
application.getLatestNotices(10, Notice.types.educationAdministartion)
  .then(function(notices) {
    console.log('公告标题：' + notice.title);
});
```

### identify / 登陆

获得学号和密码对应的用户或其许诺。（自动尝试登陆 或 等待登陆结果）

Signature / 函数签名： 

```csharp
public User identify(string username, string password);
```

```csharp
public Promise<User> identify(string username, string password, bool wait=true);
```

* `username` 为 __用户学号__ （ string / 字符串 ）
* `password` 为 __用户密码__ （ string / 字符串 ）
* `wait` 为 __等待登陆结果__ （ bool / 布尔值 ）
* `返回值1` 为 __该学号对应的用户__ （ [User](User) / 用户 ），当未传入 `wait` 或其为 `false` 时出现。
* `返回值2` 为 __该学号对应的用户许诺__ （ [Promise](https://www.promisejs.org/)\<[User](User)\> / 用户许诺 ），当 `wait` 为 `true` 时出现。

Example / 示例：

```js
var application; //已初始化
var username = '2012019050031';
var password = '123456';

var user = application.identify(username, password); // The user is now login in the background

// or

application.identify(username, password, true).then(function (user) {
    // The user is already logged in
});
```

### searchForCourses / 查找课程

获得含有指定条件的课程列表。

Signature / 函数签名： 

```csharp
public Promise<List<Person>> searchForCourses(object options);
```

* `options` 为 __课程条件__ （ object / 对象 ）
* `返回值` 为 __含有该信息的课程列表的许诺__ （ [Promise](https://www.promisejs.org/)\<List\<[Person](Person)\>\> / 人员列表许诺 ）

options 的可能内容如下（ keys ）：

* `name` : 课程全部或部分名称 （ string / 字符串 ）
* `department` : 开课院系名称 （ string / 字符串 ）
* `instructor` : 教师姓名 （ string / 字符串 ）
* `grade` : 上课年级 （ string / 字符串 ），为入学年份如 2012 。
* `type` : 课程类别 （ Enum\<[Course](Course).types\> / 课程类型枚举 ）

Example / 示例：

```js
var application; //已初始化
var options = {
  instructor: '傅英定',
  grade: 2014
};
application.searchForCourses(options)
  .then(function(courses) {
    console.log('傅英定总共在 2014 级教' + courses.length + '门课');
});
```


### searchForPeople / 查找人员

获得含有指定信息的人员列表。

Signature / 函数签名： 

```csharp
public Promise<List<Person>> searchForPeople(string term, int limit=10);
```

* `term` 为 __人员信息__ （ string / 字符串 ），可以为全部或部分学号、全部或部分姓名、学院 / 部分名称等。
* `limit` 为 __人数上限__ （ int / 整型 ），默认查询 10 人。
* `返回值` 为 __含有该信息的人员列表的许诺__ （ [Promise](https://www.promisejs.org/)\<List\<[Person](Person)\>\> / 人员列表许诺 ）

Example / 示例：

```js
var application; //已初始化
var term = '2012019050';
application.searchForPeople(term)
  .then(function(people) {
    console.log('2012级通信5班共有' + people.length + '人');
}); 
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

### on / 订阅事件通知

订阅该应用程序的指定事件通知。

Signature / 函数签名： 

```csharp
public Promise<Unknown> on(string event);
```

* `event` 为 __订阅的通知类型__ （ string / 用户事件字符串 ）
* `返回值` 为 __订阅类型对应返回内容的许诺__ （ [Promise](https://www.promisejs.org/)\<Unknown\> / 与 `event` 的类型相关类型的许诺 ）

Example / 示例：

```js
var application; //已初始化
application.on('notice').then(function (notice) {
  console.log('教务处发布了一篇名为《' + notice.title + '》的新公告');
});
```