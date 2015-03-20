# Duration Class / 课程记录类型

  SDK 系统的内建类型，用来表示 __课程时段__ 及其相关功能。

## Instantiation / 实例化

可由 [Course](Course) 对象的 `durations` 字段产生。

```js
var course; //已初始化
var duration = course.durations[0];
```

## Static Fields / 静态字段

Duration 类型的所有公开静态字段。

无。

## Instance Fields / 实例字段

Duration 类型的所有公开实例字段。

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

### parity / 单双周

课程时段的单双周标记。

Signature / 字段签名： 

```csharp
public int parity;
```

* `1` 为 __单周__ 
* `2` 为 __双周__
* `4` 为 __全周__

### weeks / 周次

课程时段的周次标记字符串。

Signature / 字段签名： 

```csharp
public string weeks;
```

* `111111111111111110000000` 为 __1-17 全周__
* `010101010101010100000000` 为 __2-16 双周__

### day / 天 （谁帮我想个更好的中文翻译。。）

课程时段的所在天（以 1 为周一，7 为周日，没有 0）。

Signature / 字段签名： 

```csharp
public int day;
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

### span / 节数

课程时段的节数。

Signature / 字段签名： 

```csharp
public int span;
```

### indexes / 节次

课程时段的节次标记字符串。

Signature / 字段签名： 

```csharp
public string indexes;
```

* `001100000000` 为 __3-4 节__ 
* `000000001110` 为 __9-11 节__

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
