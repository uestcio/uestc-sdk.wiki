# Score Class / 课程成绩类型

  SDK 系统的内建类型，用来表示 __课程成绩__ 及其相关功能。

## Instantiation / 实例化

可由 [Course](Course) 对象的 `score` 字段产生。

```js
var course; //已初始化
var score = course.score;
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on('score')
  .then(function(score) {
    // Todo
});
```

## Static Fields / 静态字段

Score 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Score 类型的所有公开实例字段。

### user / 用户

课程成绩所属的用户。

Score / 字段签名： 

```csharp
public User user;
```

* [User](User)

### course / 课程

课程成绩所属的课程。

Signature / 字段签名： 

```csharp
public Course course;
```

* [Course](Course)


### overall / 总评成绩

课程成绩的总评成绩。

Signature / 字段签名： 

```csharp
public float overall;
```

### resit / 补考成绩

课程成绩的补考成绩。

Signature / 字段签名： 

```csharp
public float resit;
```

### final / 最终成绩

课程成绩的最终成绩。

Signature / 字段签名： 

```csharp
public float final;
```

### gpa / 绩点

课程成绩的所获绩点。

Signature / 字段签名： 

```csharp
public float gpa;
```


## Static Methods / 静态方法

Score 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Score 类型的所有公开实例方法。

无。
