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

### getECardConsumption / 获取一卡通消费列表

获取该用户的一卡通消费列表。

Signature / 函数签名： 

```csharp
public List<Consumption> getECardConsumption(int limit);
```

* `limit` 为 __消费的数量__ （ int / 整型 ）
* `返回值` 为 __小于或等于指定数量的消费列表__ （ List<[Consumption](Consumption)> / 消费列表 ）

Example / 示例：

```js
var user; //已初始化
var consumptions = user.getECardConsumption(20); // 获取最近的 20 次一卡通消费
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

### subscribe / 订阅事件通知

订阅该用户的指定事件通知。

Signature / 函数签名： 

```csharp
public Subscription<typeof(type)> subscribe(Enum<Event.userTypes> type, Function<ErrorType error, Unknown data> callback);
```

* `type` 为 __订阅的通知类型__ （ Enum<Event.userTypes> / 用户订阅类型枚举 ）
* `callback` 为 __订阅的回调函数__ （ Function<[ErrorType](ErrorType) error, Unknown data> / 参数为错误类型和不确定类型的函数 ），`data` 的类型依 `type` 确定。
* `返回值` 为 __指定类型的订阅__ （ [Subscription](Subscription)<typeof(type)> / 与 type 的类型相关的订阅类型 ）

Example / 示例：

```js
var user; //已初始化
user.subscribe(Event.userTypes.eCardConsumption, function (error, consumption) {
  console.log('饭卡于' + consumption.time + '在' + consumption.place + '消费了' + consumption.cost + '元');
});
```
