# Person Class / 人员类型

  SDK 系统的内建类型，用来表示 __人员__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 对象的 `searchForPeople` 方法产生其列表。

```js
var application; //已初始化
app.searchForPeople('章萌芊').then(function (people) {
  console.log('全电子科大叫章萌芊的共有' + people.length + '人，分别是：');
  for(var i in people) {
    person = people[i];
    console.log('身份：' + person.metier + '，学院：' + person.deptName + '，学号：' + person.id);
  }
});
```

## Structure / 组成

```js
{
  id: [id '2012019050031'],
  name: [String '高富帅'],
  metier: [String '本科生'],
  deptName: [String '通信与信息工程学院'],
  description: [String '通信与信息工程学院']
}
```

## Instance Fields / 实例字段

Person 类型的所有公开实例字段。

### id / 编号

人员的学号或教职工号。

Signature / 字段签名： 

```csharp
public string id;  // eg. '2012019050031'
```

### name / 姓名

人员的姓名。

Signature / 字段签名： 

```csharp
public string name;  // eg. '高富帅'
```

### metier / 身份

人员的身份。

Signature / 字段签名： 

```csharp
public string metier;  // eg. '本科生'
```

### deptName / 部门

人员所在部门或学院系所。

Signature / 字段签名： 

```csharp
public string deptName;  // eg. '通信与信息工程学院'
```

### description / 描述

API 返回值自带，用途不明。

Signature / 字段签名： 

```csharp
public string description;  // eg. '通信与信息工程学院'
```
