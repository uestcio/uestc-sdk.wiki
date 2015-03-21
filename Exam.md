# Exam Class / 考试安排类型

  SDK 系统的内建类型，用来表示 __考试安排__ 及其相关功能。

## Instantiation / 实例化

可由 [User](User) 对象的 `getExams` 方法产生。

```js
var user; //已初始化
user.getExams(2012, 1, function(err, exams) {
  !err && console.log(user.id + ' 在 2012-2013 学年第 1 学期共有 ' + exams.lenth + ' 门考试';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共有 8 门考试
});
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on('exam', function(err, exam) {
  !err && console.log('课程《' + exam.course.title + '》的考试安排出了，于 ' + exam.description + ' 在 ' + exam.place + '进行');
  // -> 课程《微积分I》的考试安排出了，于 第19周 星期六(2015-01-10) 09:30-11:30 在 A213 进行
});
```

## Structure / 组成

```js
{
  date: [Date <2015-07-02>],
  from: [Date <2015-07-02 09:30:00>],
  to: [Date <2015-07-02 11:30:00>],
  description: [String '第19周 星期六(2015-07-02) 09:30-11:30'],
  place: [String 'A402'],
  seat: [int 22],
  status: [String '正常']
} 
```
## Instance Fields / 实例字段

Duration 类型的所有公开实例字段。


### course / 课程

课程时段所属的课程。

Signature / 字段签名： 

```csharp
public Course course;
// eg.
//{
//  id: 'E0100940.02',
//  code: 'E0100940',
//  instructor: '徐世中',
//  campus: '清水河校区',
//  credit: 4,
//  type: '学科基础课',
//  department: '通信与信息工程学院',
//  semester: [2014, 2015, 2],
//  score: [Score {overall: 90, resit: null, final: 90, gpa: 4}],
//  durations: [Array [Duration {weeks: '111111111111111110000000', day: 5, ...}, ...]]
//}
```

* [Course](Course)

### date / 日期

考试的日期。

Signature / 字段签名： 

```csharp
public Date date;  // eg. <Thu Jul 02 2015 00:00:00 GMT+0800 (CST)>
```

### from / 开始时间

考试的开始时间。

Signature / 字段签名： 

```csharp
public Date from;  // eg. <Thu Jul 02 2015 09:30:00 GMT+0800 (CST)>
```

### to / 结束时间

考试的结束时间。

Signature / 字段签名： 

```csharp
public Date to;  // eg. <Thu Jul 02 2015 11:30:00 GMT+0800 (CST)>
```

### description / 描述

考试的完整时间描述。

Signature / 字段签名： 

```csharp
public string description;  //eg. '第19周 星期六(2015-01-10) 09:30-11:30'
```

### place / 教室

考试考场所在教室。

Signature / 字段签名： 

```csharp
public string place;  //eg. 'A402'
```

### seat / 座位号

考试所在考场的座位号。

Signature / 字段签名： 

```csharp
public int seat;  //eg. 17
```

### status / 考试情况

考试的情况。

Signature / 字段签名： 

```csharp
public string status;  //eg. '正常'
```
