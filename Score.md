# Score Class / 课程成绩类型

  SDK 系统的内建类型，用来表示 __课程成绩__ 及其相关功能。

## Instantiation / 实例化

可由 [User](User) 对象的 `getScores` 方法产生。

```js
var user; //已初始化
user.getScores(2012, 1, function(err, scores) {
  !err && console.log(user.id + '在 2012-2013 学年第 1 学期共出了 ' + scores.lenth + ' 门成绩';
  // -> 2012019050031 在 2012-2013 学年第 1 学期共出了 8 门成绩
});
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on('score', function(err, score) {
  !err && console.log('课程《' + score.course.title + '》的成绩出了，为 ' + score.final + ' 分');
  // -> 课程《微积分I》的成绩出了，为 98 分
});
```

## Structure / 组成

```js
{
  overall: [float 54],
  resit: [float 70],
  final: [float 60],
  gpa: [float 2],
  course: [Course course]
}
```

## Instance Fields / 实例字段

Score 类型的所有公开实例字段。

### course / 课程

课程成绩所属的课程。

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
//  exam: [Exam {date: [Date date], from: [Date date], to: [Date date], ...}],
//  durations: [Array [Duration {weeks: '111111111111111110000000', day: 5, ...}, ...]]
//}
```

* [Course](Course)


### overall / 总评成绩

课程成绩的总评成绩。

Signature / 字段签名： 

```csharp
public float overall;  // eg. 90
``` 

### resit / 补考成绩

课程成绩的补考成绩。

Signature / 字段签名： 

```csharp
public float resit;  // eg. 80
```

### final / 最终成绩

课程成绩的最终成绩。

Signature / 字段签名： 

```csharp
public float final;  // eg. 70
```

### gpa / 绩点

课程成绩的所获绩点。

Signature / 字段签名： 

```csharp
public float gpa;  // eg. 3.5
```
