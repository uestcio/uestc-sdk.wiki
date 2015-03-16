# Consumption Class / 公告类型

  SDK 系统的内建类型，用来表示 __一卡通消费__ 及其相关功能。

## Instantiation / 实例化

可由 [User](User) 对象的 `getECardConsumptions` 方法产生其列表。

```js
var user; //已初始化
application.getECardConsumptions(10)
  .then(function(consumptions) {
    // Todo
});
```

可由 [User](User) 对象的 `on` 方法回调时产生。

```js
var user; //已初始化
user.on(Event.userTypes.eCardConsumption)
  .then(function(consumption) {
    console.log('饭卡于' + consumption.time + '在' + consumption.place + '消费了' + consumption.cost + '元');
});
```

## Static Fields / 静态字段

Consumption 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Consumption 类型的所有公开实例字段。

### user / 用户

饭卡消费所属的用户。

Signature / 字段签名： 

```csharp
public User user;
```

### time / 消费时间

公告的发布时间。

Signature / 字段签名： 

```csharp
public DateTime time;
```

### place / 消费地点

消费发生的地点。

Signature / 字段签名： 

```csharp
public string place;
```

### cost / 消费金额

消费金额。

Signature / 字段签名： 

```csharp
public float cost;
```

### remain / 余额

消费后的一卡通余额。

Signature / 字段签名： 

```csharp
public float remain;
```

## Static Methods / 静态方法

Consumption 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Consumption 类型的所有公开实例方法。

无。
