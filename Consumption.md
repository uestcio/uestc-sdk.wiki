# Consumption Class / 公告类型

  SDK 系统的内建类型，用来表示 __一卡通消费__ 及其相关功能。

## Instantiation / 实例化

可由 [User](User) 对象的 `getConsumptions` 方法产生其列表。

```js
var user; //已初始化
application.getConsumptions('20150226', '20150321', function(err, consumptions) {
    !err && console.log('2 月 26 日至 3 月 21 日间共有 ' + consumptions.length + '比消费');
});
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on('consumption', function(err, consumption) {
    !err && console.log('饭卡于' + consumption.time + '在' + consumption.place + '消费了' + consumption.cost + '元');
});
```

## Structure / 组成

```js
{
  time: [Date <Thu Jul 02 2015 08:00:00 GMT+0800 (CST)>],
  place: [String '校园6店硕士20#'],
  cost: [float 4.40],
  remain: [float 250.41],
  user: [User user]
}
```

## Instance Fields / 实例字段

Consumption 类型的所有公开实例字段。

### user / 用户

饭卡消费所属的用户。

Signature / 字段签名： 

```csharp
public User user;
// eg. 
//{
//  id: [String '2012019050031'],
//  status: [String '登陆成功'],
//  getCourses: [Function function],
//  getExams: [Function function],
//  getDetail: [Function function],
//  getScores: [Function function],
//  on: [Function function],
//}
```

### time / 消费时间

公告的发布时间。

Signature / 字段签名： 

```csharp
public Date time;  // eg. <Thu Jul 02 2015 09:30:00 GMT+0800 (CST)>
```

### place / 消费地点

消费发生的地点。

Signature / 字段签名： 

```csharp
public string place;  // eg. '校园6店硕士20#'
```

### cost / 消费金额

消费金额。

Signature / 字段签名： 

```csharp
public float cost;  // eg. 4.40
```

_注：若消费金额为负，则为充值事件。_

### remain / 余额

消费后的一卡通余额。

Signature / 字段签名： 

```csharp
public float remain;  // eg. 250.41
```
