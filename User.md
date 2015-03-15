# User Class / 用户类型

  SDK 系统的内建类型，用来表示单独的 __用户__ 及其相关功能。

## Instantiation / 实例化

可由 `Application` 类的 `login` 方法产生。

```js
var application; //已初始化
var user = application.login();
```

## Static Fields / 静态字段

User 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

User 类型的所有公开实例字段。

无。

## Static Methods / 静态方法

User 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

User 类型的所有公开实例方法。


### getCourses / 获取课程列表

获取该用户的课程列表。

Signature / 函数签名： 

```csharp
public List<Course> getCourses(int grade=0, int semester=0);
```

* `grade` 为 __课程所在学年__ （ int / 整型 ），默认为 0（所有学年）。 
* `int` 为 __课程所在学期__ （ int / 整型 ），默认为 0（所有学期）。
* `返回值` 为 __该用户的课程列表__ （ List<[Course](Course)> / 课程列表 ）

Example / 示例：

```js
var user; //已初始化
var courses = user.getCourses(4, 1); // 获取第四学年第一学期的课程列表
```

### getName / 获取姓名

获取该用户的姓名信息。

Signature / 函数签名： 

```csharp
public string getName();
```

* `返回值` 为 __该用户对应的姓名__ （ string / 字符串 ）

Example / 示例：

```js
var user; //已初始化
var name = user.getName();
```


### getNumber / 获取学号

获取该用户的学号信息。

Signature / 函数签名： 

```csharp
public string getNumber();
```

* `返回值` 为 __该用户对应的学号__ （ string / 字符串 ）

Example / 示例：

```js
var user; //已初始化
var number = user.getNumber();
```


### reset / 重置

将当前的 User 重新设置为初始状态。

Signature / 函数签名： 

```csharp
public void reset();
```

* `返回值` 为 __空__ （ void / 空 ）

Example / 示例：

```js
var user; //已初始化
user.reset();
```