# StdDetail Class / 课程类型

  SDK 系统的内建类型，用来表示 __学生资料__ 及其相关功能。

## Instantiation / 实例化

可由 [User](User) 对象的 `getDetail` 方法产生。

```js
var application; //已初始化
user.getDetail(function(err, detail) {
    !err && console.log('中文名 ' + detail.name + ' <-> ' + detail.englishName + ' 英文名');
    // -> 中文名 高富帅 <-> Gao FuShuai 英文名
});
```

## Structure / 组成

```js
{
  id: [String '2012019050031'],
  name: [String '高富帅'],
  englishName: [String 'Gao FuShuai'],
  gender: [String '男'],
  project: [String '本科'],
  qualification: [String '本科'],
  type: [String '普通本科生'],
  college: [String '通信与信息工程学院'],
  major: [String '网络工程'],
  direction: [String ''],
  administrationCollege: [String '通信与信息工程学院'],
  studyType: [String '普通全日制'],
  educationType: [String ''],
  status: [String '在籍在校'],
  administrationClass: [String '2012010201'],
  campus: [String '清水河校区'],
  grade: [int 2012],
  length: [int 4],
  fromDate: [Date <Sat Sep 01 2012 08:00:00 GMT+0800 (CST)>],
  toDate: [Date <Fri Jul 01 2016 08:00:00 GMT+0800 (CST)>],
  inEnrollment: [bool true],
  inSchool: [bool false]
}
```


## Instance Fields / 实例字段

StdDetail 类型的所有公开实例字段。

### id / 学号

学生的学号资料。

Signature / 字段签名： 

```csharp
public string id;
```

### name / 姓名

学生的姓名资料。

Signature / 字段签名： 

```csharp
public string name;
```

### englishName / 英文名

学生的英文名资料。

Signature / 字段签名： 

```csharp
public string englishName;
```

### gender / 性别

学生的性别资料。

Signature / 字段签名： 

```csharp
public string gender;
```

### grade / 所在年级

学生的所在年级资料。

Signature / 字段签名： 

```csharp
public int grade;
```

### length / 学制

学生的学制资料。

Signature / 字段签名： 

```csharp
public int length;
```

### project / 项目

学生的项目资料。

Signature / 字段签名： 

```csharp
public string project;
```

### qualification / 学历层次

学生的学历层次资料。

Signature / 字段签名： 

```csharp
public string qualification;
```

### type / 学生类别

学生的类别资料。

Signature / 字段签名： 

```csharp
public string type;
```

### college / 院系

学生的院系资料。

Signature / 字段签名： 

```csharp
public string college;
```


### major / 专业

学生的专业资料。

Signature / 字段签名： 

```csharp
public string major;
```


### direction / 专业方向

学生的专业方向资料。

Signature / 字段签名： 

```csharp
public string direction;
```

### fromDate / 入校时间

学生的入校时间资料。

Signature / 字段签名： 

```csharp
public DateTime fromDate;
```

### toDate / 应毕业时间

学生的应毕业时间资料。

Signature / 字段签名： 

```csharp
public DateTime toDate;
```

### administrationCollege / 行政管理院系

学生的行政管理院系资料。

Signature / 字段签名： 

```csharp
public string administrationCollege;
```

### studyType / 学习形式

学生的学习形式资料。

Signature / 字段签名： 

```csharp
public string studyType;
```

### educationType / 教育形式

学生的教育形式资料。

Signature / 字段签名： 

```csharp
public string educationType;
```

### status / 学籍状态

学生的学籍状态资料。

Signature / 字段签名： 

```csharp
public string status;
```


### inEnrollment / 是否在籍

学生的是否在籍资料。

Signature / 字段签名： 

```csharp
public bool inEnrollment;
```

### inSchool / 是否在校

学生的是否在校资料。

Signature / 字段签名： 

```csharp
public bool inSchool;
```

### administrationClass / 行政班级

学生的行政班级资料。

Signature / 字段签名： 

```csharp
public string administrationClass;
```

### campus / 所属校区

学生的所属校区资料。

Signature / 字段签名： 

```csharp
public string campus;
```
