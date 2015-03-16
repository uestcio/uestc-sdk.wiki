# Duration Class / 课程记录类型

  SDK 系统的内建类型，用来表示 __课程时段__ 及其相关功能。

## Instantiation / 实例化

可由 [Course](Course) 对象的 `timespans` 字段产生。

```js
var course; //已初始化
var timespan = course.timepans[0];
```

## Static Fields / 静态字段

Duration 类型的所有公开静态字段。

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


### fromWeek / 开始周

课程时段的开始周。

Signature / 字段签名： 

```csharp
public int fromWeek;
```

### toWeek / 结束周

课程时段的结束周。

Signature / 字段签名： 

```csharp
public int toWeek;
```

### fromIndex / 开始节数

课程时段的开始节数。

Signature / 字段签名： 

```csharp
public int fromIndex;
```

### toIndex / 结束节数

课程时段的结束节数。

Signature / 字段签名： 

```csharp
public int toIndex;
```


### place / 所在教室

课程时段的所在教室。

Signature / 字段签名： 

```csharp
public string place;
```


## Static Methods / 静态方法

Duration 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Duration 类型的所有公开实例方法。

无。
