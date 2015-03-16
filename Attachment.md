# Attachment Class / 附件类型

  SDK 系统的内建类型，用来表示 __附件__ 及其相关功能。

## Instantiation / 实例化

可由 [Notice](Notice) 对象的 `attachments` 字段产生其列表。

```js
var notice; //已初始化
var attachment = notice.attachments[0];
```

## Static Fields / 静态字段

Attachment 类型的所有公开静态字段。


### types / 类型枚举

公告的所属类型。

Signature / 字段签名： 

```csharp
public static Enum types;
```

* `image` 为 __图片附件__
* `word` 为 __文档附件__
* `excel` 为 __表格附件__
* `powerpoint` 为 __演示文稿附件__
* `text` 为 __文本文件附件__
* `other` 为 __其他附件__

Example / 示例：

```js
var type = Attachment.types.word;
```


## Instance Fields / 实例字段

Attachment 类型的所有公开实例字段。

### title / 标题

附件的文件名。

Signature / 字段签名： 

```csharp
public string title;
```

### type / 附件类型

附件的类型。

Signature / 字段签名： 

```csharp
public Enum<Attachment.types> type;
```

### url / 链接地址

附件的下载地址。

Signature / 字段签名： 

```csharp
public int url;
```


## Static Methods / 静态方法

Attachment 类型的所有公开静态方法。

无。

## Instance Methods / 实例方法

Attachment 类型的所有公开实例方法。

无。
