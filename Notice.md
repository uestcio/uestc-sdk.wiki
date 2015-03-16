# Notice Class / 公告类型

  SDK 系统的内建类型，用来表示 __公告__ 及其相关功能。

## Instantiation / 实例化

可由 [Application](Application) 对象的 `getLatestNotices` 方法产生其列表。

```js
var application; //已初始化
var notice;
application.getLatestNotices(1)
  .then(function(notices) {
    notice = notices[0];
});
```

可由 [Application](Application) 对象的 `on` 方法回调时产生。

```js
var application; //已初始化
var notice;
application.on(Event.appTypes.noticeAnnouncement)
  .then(function (theNotice) {
    notice = theNotice;
});
```

## Static Fields / 静态字段

Notice 类型的所有公开静态字段。


### types / 类型枚举

公告的所属类型。

Signature / 字段签名： 

```csharp
public static Enum types;
```

* `educationAdministration` 为 __教学管理公告__
* `educationResearch` 为 __教学研究公告__
* `educationNews` 为 __教学新闻__
* `academicActivity` 为 __学术活动__
* `textbook` 为 __教材公告__

Example / 示例：

```js
var type = Notice.types.educationAdministration;
```


## Instance Fields / 实例字段

Notice 类型的所有公开实例字段。

### title / 标题

公告的标题。

Signature / 字段签名： 

```csharp
public string title;
```

### publishTime / 发布时间

公告的发布时间。

Signature / 字段签名： 

```csharp
public DateTime publishTime;
```

### visitCount / 访问量

公告的被浏览次数。

Signature / 字段签名： 

```csharp
public int visitCount;
```

### content / 内容

公告的原始文本内容（含有 HTML 标签）。

Signature / 字段签名： 

```csharp
public string content;
```

### summary / 摘要

公告的摘要文本内容（去除了 HTML 标签、前后导空白和换行符，不超过 100 字）。

Signature / 字段签名： 

```csharp
public string summary;
```

### attachments / 附件列表

公告的中所含有的附件构成的列表。

Signature / 字段签名： 

```csharp
public List\<Attachment\> attachments;
```

* [Attachment](Attachment)

## Static Methods / 静态方法

Notice 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Notice 类型的所有公开实例方法。

无。
