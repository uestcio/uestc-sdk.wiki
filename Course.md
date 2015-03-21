# Course Class / 课程类型

  SDK 系统的内建类型，用来表示 __课程__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 对象的 `searchForCourse` 方法产生其列表。

```js
var application, options; //已初始化
application.searchForCourse(options, function(err, courses) {
  !err && console.log('你要找的是不是 ' + courses[0].instructor + ' 老师的 ' + courses[0].title + ' 课程？');
  // -> 你要找的是不是 徐世中 老师的 计算机通信网 课程？
});
```

可由 [User](User) 对象的 `getCourses` 方法回调时产生其列表。

```js
var user; //已初始化
user.getCourses(2013, 1, function (err, courses) {
  !err && console.log(user.id + ' 在 2013-2014 学年 1 学期有 ' + courses.length + '门课哟');
  // -> 2012019050031 在 2013-2014 学年 1 学期有 8 门课哟
});
```

## Structure / 组成

```js
{
  id: [String 'E0100940.02'],
  code: [String 'E0100940'],
  instructor: [String '徐世中'],
  campus: [String '清水河校区'],
  credit: [int 4],
  type: [String '学科基础课'],
  department: [String '通信与信息工程学院'],
  semester: [Array [2014, 2015, 2]],
  score: [Score {overall: 90, resit: null, final: 90, gpa: 4}],
  exam: [Exam {date: [Date date], from: [Date date], to: [Date date], ...}],
  durations: [Array [Duration {weeks: '111111111111111110000000', day: 5, ...}, ...]]
}
```

## Instance Fields / 实例字段

Course 类型的所有公开实例字段。

### title / 课程名称

课程的标题。

Signature / 字段签名： 

```csharp
public string title; // eg. '计算机通信网'
```

### code / 课程代码

课程的代码。

Signature / 字段签名： 

```csharp
public string code; // eg. 'E0100940'
```

### id / 课程序号

课程的唯一标识号。

Signature / 字段签名： 

```csharp
public string id; // eg. 'E0100940.02'
```

### instructor / 课程教师

课程的教师姓名。

Signature / 字段签名： 

```csharp
public string instructor; // eg. '徐世中'
```

### credit / 课程学分

课程的学分数。

Signature / 字段签名： 

```csharp
public int credit; // eg. 4
```

### hours / 课程学时

课程的学时数。

Signature / 字段签名： 

```csharp
public int hours; // eg. 64
```

### semester / 开课学期

课程的开课学期。

Signature / 字段签名： 

```csharp
public int[] semester; // eg. [2014, 2015, 2]
```

`[2014, 2015, 2]` 表示 `2014-2015学年第二学期` 。

### type / 课程类型

课程的所属类型。

Signature / 字段签名： 

```csharp
public string type; // eg. '学科基础课'
```

### durations / 课程时段

课程的上课时间段列表。

Signature / 字段签名： 

```csharp
public Duration[] durations; 
// eg. 
//[
//  {
//    weeks: '111111111111111110000000',
//    day: 5,
//    indexes: '000011110000',
//    place: 'C215',
//    fromWeek: 1,
//    toWeek: 17,
//    parity: 4,
//    fromIndex: 5,
//    toIndex: 8,
//    span: 4
//  }
//]
```

* [Duration](Duration)

### score / 课程成绩

课程的学生实际完成情况。

Signature / 字段签名： 

```csharp
public Score score;
// eg.
//{
//  overall: 90,
//  resit: null,
//  final: 90,
//  gpa: 4
//}
```

* [Score](score)

_注：可能为 null，如为当前学期课程或通过 `Application.searchForCourses` 查询返回。_

### exam / 考试

课程的考试安排信息。

Signature / 字段签名： 

```csharp
public Exam exam;
// eg.
//{
//  date: [Date <2015-07-02>],
//  from: [Date <2015-07-02 09:30:00>],
//  to: [Date <2015-07-02 11:30:00>],
//  description: '第19周 星期六(2015-07-02) 09:30-11:30',
//  place: 'A402',
//  seat: 22,
//  status: '正常'
//} 
```

* [Exam](Exam)

_注：可能为 null，如为当前学期课程或通过 `Application.searchForCourses` 查询返回。_



## Methods / 方法组

Course 类型的所有公开实例方法。

无。