# User Class / 用户类型

  SDK 系统的内建类型，用来表示 __用户__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 类的 `identify` 方法产生。

```js
var application; //已初始化
var user = application.identify('2012019050031', '123456');
```

Example / 示例：

```js
var type = Course.events.consumption;
```

## Structure / 组成

```js
{
  id: [String '2012019050031'],
  status: [String '登陆成功'],
  getCourses: [Function function],
  getExams: [Function function],
  getDetail: [Function function],
  getScores: [Function function],
  on: [Function function],
}
```

## Methods / 方法组

User 类型的所有公开实例方法。

### getCourses / 获取课程列表

获取该用户的课程列表。

Signature / 函数签名： 

```csharp
public void getCourses(int grade, int semester, Function callback);
```

* `grade` 为 __课程所在学年__ （ `int` / 整型 ），默认为 0（所有学年）。 
* `semester` 为 __课程所在学期__ （ `int` / 整型 ），默认为 0（所有学期）。
* `callback` 为 __获取课程后的回调函数__ （ `Function<Error err, `[`Course`](Course)`[] courses>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）


Example / 示例：

```js
var user; //已初始化
user.getCourses(2012, 1, function(err, courses) {
  !err && console.log(user.id + '在 2012-2013 学年第 1 学期共有 ' + courses.lenth + ' 门课';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共有 8 门课
});
```

<!--
### getECardConsumption / 获取一卡通消费列表

获取该用户的一卡通消费列表。

Signature / 函数签名： 

```csharp
public Promise<List<Consumption>> getECardConsumption(int limit);
```

* `limit` 为 __消费的数量__ （ int / 整型 ）
* `返回值` 为 __指定数量的消费列表的许诺__ （ [Promise](https://www.promisejs.org/)\<List\<[Consumption](Consumption)\>\> / 消费列表许诺 ）

Example / 示例：

```js
var user; //已初始化
user.getECardConsumption(20)
  .then(function(consumptions) {
    // Todo
}; // 获取最近的 20 次一卡通消费
```
-->

### getName / 获取姓名

获取该用户的姓名信息。

Signature / 函数签名： 

```csharp
public string getName();
```

* `返回值` 为 __该用户对应的姓名__ （ string / 字符串 ）

Example / 示例：

```js
var user; //已初始化
var name = user.getName();
```


### getNumber / 获取学号

获取该用户的学号信息。

Signature / 函数签名： 

```csharp
public string getNumber();
```

* `返回值` 为 __该用户对应的学号__ （ string / 字符串 ）

Example / 示例：

```js
var user; //已初始化
var number = user.getNumber();
```


### reset / 重置

将当前的 User 重新设置为初始状态。

Signature / 函数签名： 

```csharp
public void reset();
```

* `返回值` 为 __空__ （ void / 空 ）

Example / 示例：

```js
var user; //已初始化
user.reset();
```

### on / 订阅事件通知

订阅该用户的指定事件通知。

Signature / 函数签名： 

```csharp
public Promise<Unknown> on(string event);

// or

public Promise<Unknown> on(Enum<User.events> event);
```

* `event` 为 __订阅的通知类型__ （ string / 字符串 | Enum\<User.events\> / 用户事件枚举 ）
* `返回值` 为 __订阅类型对应返回值的许诺__ （ [Promise](https://www.promisejs.org/)\<Unknown\> / 与 type 的类型相关的订阅返回值许诺 ）

可选的订阅类型有：

* `score` 为 __新成绩发布__ ，对应订阅的返回类型为 （ [Score](Score) / 课程记录 ）
* `exam` 为 __新考试信息发布__ ，对应订阅的返回类型为 （ [Exam](Exam) / 考试 ）

<!-- * `consumption` 为 __新一卡通消费__ ，对应订阅的返回类型为 （ [Consumption](Consumption) / 消费 ）-->

Example / 示例：

```js
var user; //已初始化
user.on('score', function(err, score) {
  !err && console.log('课程《' + score.course.title + '》的成绩出了，为 ' + score.final + ' 分');
});
```