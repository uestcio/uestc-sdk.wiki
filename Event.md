# Event Class / 事件类型

  SDK 系统的内建类型，用来表示 __事件__ 及其相关功能。

## Instantiation / 实例化

不可实例化。

## Static Fields / 静态字段

Event 类型的所有公开静态字段。


### appTypes / 类型枚举

事件的应用程序可选类型。

Signature / 字段签名： 

```csharp
public static Enum appTypes;
```

* `noticeAnnouncement` 为 __新通告发布__ ，返回类型为 （ [Notice](Notice) / 公告 ）

Example / 示例：

```js
var type = Event.appTypes.noticeAnnouncement;
```


### userTypes / 类型枚举

事件的用户可选类型。

Signature / 字段签名： 

```csharp
public static Enum userTypes;
```

* `courseScoreYield` 为 __新成绩发布__ ，返回类型为 （ [Enrollment](Enrollment) / 课程记录 ）
* `courseExamYield` 为 __新考试信息发布__ ，返回类型为 （ [Exam](Exam) / 考试 ）
* `eCardConsumption` 为 __新一卡通消费__ ，返回类型为 （ [Consumption](Consumption) / 消费 ）

Example / 示例：

```js
var type = Course.userTypes.courseScoreYield;
```


## Instance Fields / 实例字段

Event 类型的所有公开实例字段。

无。

## Static Methods / 静态方法

Event 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Event 类型的所有公开实例方法。

无。
