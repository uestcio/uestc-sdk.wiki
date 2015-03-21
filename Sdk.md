### config / 配置

配置程序的行为。

Signature / 函数签名： 

```csharp
public void config(object options);
```

* `options` 为 __参数对象__ （ object / 对象 ）
* `返回值` 为 __空__ （ void / 空类型 ）

options 的可能内容如下（ keys ）：

* `fast` : 高速模式开关 （ bool / 布尔值 ），默认为 `true` 。
* `cache` : 缓存模式开关 （ bool / 布尔值 ），默认为 `true` 。
* `storage` : 暂存模式开关 （ bool / 布尔值 ），默认为 `true` 。
* `collect` : 匿名数据收集开关 （ bool / 布尔值 ），默认为 `true` 。

> 由于目前根本就没有实现配置功能，所以配置任何参数并不影响程序的实际运行结果。

Example / 示例：

```js
var application; //已初始化
application.getLatestNotices(10, 'educationAdministartion')
  .then(function(notices) {
    console.log('公告标题：' + notice.title);
});
```