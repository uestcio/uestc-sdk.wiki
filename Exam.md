# Exam Class / 考试安排类型

  SDK 系统的内建类型，用来表示 __考试安排__ 及其相关功能。

## Instantiation / 实例化

可由 [Course](Course) 对象的 `exam` 字段产生。

```js
var course; //已初始化
var timespan = course.exam;
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on(Event.userTypes.courseExamYield)
  .then(function(exam) {
    // Todo
});
```

## Static Fields / 静态字段

Exam 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Duration 类型的所有公开实例字段。


### course / 课程

课程时段所属的课程。

Signature / 字段签名： 

```csharp
public Course course;
```

* [Course](Course)

### date / 日期

考试的日期。

Signature / 字段签名： 

```csharp
public DateTime date;
```

### from / 开始时间

考试的开始时间。

Signature / 字段签名： 

```csharp
public DateTime from;
```

### to / 结束时间

考试的结束时间。

Signature / 字段签名： 

```csharp
public DateTime to;
```

### description / 描述

考试的完整时间描述。

Signature / 字段签名： 

```csharp
public string description;
```

### place / 教室

考试考场所在教室。

Signature / 字段签名： 

```csharp
public string place;
```

### seat / 座位号

考试所在考场的座位号。

Signature / 字段签名： 

```csharp
public int seat;
```

### status / 考试情况

考试的情况。

Signature / 字段签名： 

```csharp
public string status;
```

## Static Methods / 静态方法

Exam 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Exam 类型的所有公开实例方法。

无。