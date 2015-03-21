# Attachment Class / 附件类型

  SDK 系统的内建类型，用来表示 __附件__ 及其相关功能。

## Existence / 宿处

出现在 [Notice](Notice) 对象的 `attachments` 字段中。

```js
var notice; //已初始化
var attachment = notice.attachments[0];
```

## Structure / 组成

```js
{
  title: [String '2012-2013学年第1学期大面积考试安排表.xls'],
  type: [String 'xls'],
  url: [String 'http://www.jwc.uestc.edu.cn/path/to/it.xls']
}
```

## Instance Fields / 实例字段

Attachment 类型的所有公开实例字段。

### title / 标题

附件的文件名。

Signature / 字段签名： 

```csharp
public string title;  // eg. '2012-2013学年第1学期大面积考试安排表.xls'
```

### type / 附件类型

附件的类型。

Signature / 字段签名： 

```csharp
public string type;  // eg. 'xls'
```

### url / 链接地址

附件的下载地址。

Signature / 字段签名： 

```csharp
public int url;  // eg. 'http://www.jwc.uestc.edu.cn/path/to/it.xls'
```
