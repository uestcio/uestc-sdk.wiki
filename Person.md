# Person Class / 课程类型

  SDK 系统的内建类型，用来表示 __人员__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 对象的 `searchForPeople` 方法产生其列表。

```js
var application, options; //已初始化
application.searchForPeople(term, limit)
  .then(function(people) {
    // Todo
});
```

## Static Fields / 静态字段

Person 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Person 类型的所有公开实例字段。

### id / 编号

人员的学号或教职工号。

Signature / 字段签名： 

```csharp
public string id;
```

### name / 姓名

人员的姓名。

Signature / 字段签名： 

```csharp
public string name;
```

### metier / 身份

人员的身份。

Signature / 字段签名： 

```csharp
public string metier;
```

### deptName / 部门

人员所在部门或学院系所。

Signature / 字段签名： 

```csharp
public string deptName;
```

### description / 描述

API 返回值自带，用途不明。

Signature / 字段签名： 

```csharp
public string description;
```

## Static Methods / 静态方法

Person 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Person 类型的所有公开实例方法。

无。
