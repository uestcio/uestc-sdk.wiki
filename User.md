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

获取该用户的课程列表（对象数组）。

Signature / 函数签名： 

```csharp
public void getCourses(int grade, int semester, Function callback);
```

* `grade` 为 __课程所在学年__ （ `int` / 整型 ），`0` 表示所有学年。
* `semester` 为 __课程所在学期__ （ `int` / 整型 ），`0` 表示所有学期。
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Course`](Course)`[] courses>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）


Example / 示例：

```js
var user; //已初始化
user.getCourses(2012, 1, function(err, courses) {
  !err && console.log(user.id + ' 在 2012-2013 学年第 1 学期共有 ' + courses.lenth + ' 门课';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共有 8 门课
});
```

### getExams / 获取考试安排列表

获取该用户的考试安排列表（对象数组）。

Signature / 函数签名： 

```csharp
public void getExams(int grade, int semester, Function callback);
```

* `grade` 为 __课程所在学年__ （ `int` / 整型 ），`0` 表示所有学年。 
* `semester` 为 __课程所在学期__ （ `int` / 整型 ），`0` 表示所有学期。
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Exam`](Exam)`[] exams>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）


Example / 示例：

```js
var user; //已初始化
user.getExams(2012, 1, function(err, exams) {
  !err && console.log(user.id + ' 在 2012-2013 学年第 1 学期共有 ' + exams.lenth + ' 门考试';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共有 8 门考试
});
```


### getDetail / 获取学生资料

获取该用户的详细资料。

Signature / 函数签名： 

```csharp
public void getDetail(Function callback);
```

* `callback` 为 __回调函数__ （ `Function<Error err, `[`Detail`](Detail)` detail>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）


Example / 示例：

```js
var user; //已初始化
user.getDetail(2012, 1, function(err, detail) {
  !err && console.log(user.id + ' 的英文名为 ' + detail.englishName;
  // -> 2012019050031 的英文名为 Gao FuShuai
});
```

### getScores / 获取成绩列表

获取该用户的成绩列表（对象数组）。

Signature / 函数签名： 

```csharp
public void getScores(int grade, int semester, Function callback);
```

* `grade` 为 __课程所在学年__ （ `int` / 整型 ），`0` 表示所有学年。 
* `semester` 为 __课程所在学期__ （ `int` / 整型 ），`0` 表示所有学期。
* `callback` 为 __回调函数__ （ `Function<Error err, `[`Score`](Score)`[] scores>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）


Example / 示例：

```js
var user; //已初始化
user.getScores(2012, 1, function(err, scores) {
  !err && console.log(user.id + '在 2012-2013 学年第 1 学期共出了 ' + scores.lenth + ' 门成绩';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共出了 8 门成绩
});
```

<!--
### getConsumptions / 获取一卡通消费列表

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
};
```
-->


### on / 订阅事件通知

订阅该应用程序的指定事件通知。

Signature / 函数签名： 

```csharp
public void on(string event, Function callback);
```

* `event` 为 __订阅的通知类型__ （ `string` / 应用事件字符串 ）
* `callback` 为 __回调函数__ （ `Function<Error err, Unknown res>` / 函数 ）
* `返回值` 为 __空__ （ `void` / 空类型 ）

可订阅的内容有：

* `score` 为 __新成绩发布__ ，对应订阅的返回类型为 （ [`Score`](Score) / 课程记录 ）
* `exam` 为 __新考试信息发布__ ，对应订阅的返回类型为 （ [`Exam`](Exam) / 考试 ）

Example / 示例：

```js
var user; //已初始化

user.on('score', function(err, score) {
  !err && console.log('课程《' + score.course.title + '》的成绩出了，为 ' + score.final + ' 分');
  // -> 课程《微积分I》的成绩出了，为 98 分
});
```
