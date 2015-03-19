# User Class / 用户类型

  SDK 系统的内建类型，用来表示 __用户__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 类的 `identify` 方法产生。

```js
var application; //已初始化
var user = application.identify('2012019050031', '123456');
```

## Static Fields / 静态字段

User 类型的所有公开静态字段。

### events / 类型枚举

事件的用户可选类型。

Signature / 字段签名： 

```csharp
public static Enum events;
```

* `score` 为 __新成绩发布__ ，对应订阅的返回类型为 （ [Enrollment](Enrollment) / 课程记录 ）
* `exam` 为 __新考试信息发布__ ，对应订阅的返回类型为 （ [Exam](Exam) / 考试 ）
* `consumption` 为 __新一卡通消费__ ，对应订阅的返回类型为 （ [Consumption](Consumption) / 消费 ）

Example / 示例：

```js
var type = Course.events.consumption;
```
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
public Promise<List<Course>> getCourses(int grade=0, int semester=0);
```

* `grade` 为 __课程所在学年__ （ int / 整型 ），默认为 0（所有学年）。 
* `semester` 为 __课程所在学期__ （ int / 整型 ），默认为 0（所有学期）。
* `返回值` 为 __该用户的课程列表__ （ [Promise](https://www.promisejs.org/)\<List\<[Course](Course)\>\> / 课程列表许诺 ）

Example / 示例：

```js
var user; //已初始化
user.getCourses(2012, 1)
  .then(function(courses) {
    // Todo
}); // 获取 2012 年第一学期的课程列表
```

### getECardConsumption / 获取一卡通消费列表

获取该用户的一卡通消费列表。

Signature / 函数签名： 

```csharp
public Promise<List<Consumption>> getECardConsumption(int limit);
```

* `limit` 为 __消费的数量__ （ int / 整型 ）
* `返回值` 为 __指定数量的消费列表的许诺__ （ [Promise](https://www.promisejs.org/)\<List\<[Consumption](Consumption)\>\> / 消费列表许诺 ）

Example / 示例：

```js
var user; //已初始化
user.getECardConsumption(20)
  .then(function(consumptions) {
    // Todo
}; // 获取最近的 20 次一卡通消费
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

### on / 订阅事件通知

订阅该用户的指定事件通知。

Signature / 函数签名： 

```csharp
public Promise<Unknown> on(string event);

// or

public Promise<Unknown> on(Enum<User.events> event);
```

* `event` 为 __订阅的通知类型__ （ string / 字符串 | Enum\<User.events\> / 用户事件枚举 ）
* `返回值` 为 __订阅类型对应返回值的许诺__ （ [Promise](https://www.promisejs.org/)\<Unknown\> / 与 type 的类型相关的订阅返回值许诺 ）

Example / 示例：

```js
var user; //已初始化
user.on('consumption')
  .then(function(consumption) {
    console.log('饭卡于' + consumption.time + '在' + consumption.place + '消费了' + consumption.cost + '元');
});

// or

user.on(User.events.consumption)
  .then(function(consumption) {
    console.log('饭卡于' + consumption.time + '在' + consumption.place + '消费了' + consumption.cost + '元');
});
```