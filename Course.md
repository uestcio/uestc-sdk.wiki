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
  id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
id: [String 'E0100940.02'],
}
```

## Static Fields / 静态字段

Course 类型的所有公开静态字段。


### types / 类型枚举

公告的所属类型。

Signature / 字段签名： 

```csharp
public static Enum types;
```

* `publicDisciplinary` 为 __公共基础课__
* `basicDisciplinary` 为 __学科基础课__
* `basicDisciplinaryElective` 为 __学科基础课（选修）__
* `practicalEducation` 为 __实践性教学__
* `majorDisciplinary` 为 __专业核心课__
* `majorElective` 为 __专业选修课__
* `innovationCredit` 为 __创新学分__
* `qualityElective` 为 __素质教育选修课__

Example / 示例：

```js
var type = Course.types.basicDisciplinaryElective;
```


## Instance Fields / 实例字段

Course 类型的所有公开实例字段。

### title / 课程名称

课程的标题。

Signature / 字段签名： 

```csharp
public string title;
```

### code / 课程代码

课程的代码。

Signature / 字段签名： 

```csharp
public string code;
```

### id / 课程序号

课程的唯一标识号。

Signature / 字段签名： 

```csharp
public string id;
```

### instructor / 课程序号

课程的教师姓名。

Signature / 字段签名： 

```csharp
public string instructor;
```

### credit / 课程学分

课程的学分数。

Signature / 字段签名： 

```csharp
public int credit;
```

### hours / 课程学时

课程的学时数。

Signature / 字段签名： 

```csharp
public int hours;
```

### semester / 开课学期

课程的开课学期。

Signature / 字段签名： 

```csharp
public List<int> semester;
```

`[2013, 2014, 2]` 表示 _2013-2014学年第二学期_ 。

### type / 课程类型

课程的所属类型。

Signature / 字段签名： 

```csharp
public Enum<Course.types> type;
```

### durations / 课程时段

课程的上课时间段列表。

Signature / 字段签名： 

```csharp
public List<Duration> durations;
```

* [Duration](Duration)

### score / 课程成绩

课程的学生实际完成情况。

Signature / 字段签名： 

```csharp
public Score score;
```

* [Score](score)

_注：可能为 null，如为当前学期课程或通过 `Application.searchForCourses` 查询返回。_

### exam / 考试

课程的考试安排信息。（可能为 Null）

Signature / 字段签名： 

```csharp
public Exam exam;
```

* [Exam](Exam)

## Static Methods / 静态方法

Course 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Course 类型的所有公开实例方法。

无。
