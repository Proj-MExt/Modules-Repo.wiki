# MCBBS Extender文档参考
以下内容解释了`MExt对象`以及`MCBBS Extender Core`会提供哪些功能与事件.

## MExt对象
### 基本结构
```
MExt = {
    "exportModule": exportModule(function),
    "debugLog": debugLog(function),
    "versionName": versionName(string),
    "versionCode": versionCode(int),
    "jQuery": $(Object),
    "configList": configList(array),
    "ValueStorage": {
        "get": getValue(function),
        "set": setValue(function),
        "delete": deleteValue(function)
    },
    "Units": {
        "appendStyle": appendStyle(function),
        "getRequest": getRequest(function)
    }
};
```

### exportModule
```
function exportModule (...Module(Object)): void {}
```
用于导出模块,无返回值,加载模块出错时会直接向控制台输出日志.  
这个方法接受多个参数,允许你一次加载多个模块,而不需要反复调用该方法.  

### debugLog
```
function debugLog(any): void {}
```
是`console.debug`的一个简单包装,用于兼容旧的MCBBS Extender模块,一般用不到.  

### versionName / versionCode
是用于指示MCBBS Extender Core版本的常量.  
其中`versionName`是一个当前版本的显示名称,如`v2.0.0 - beta`.  
`versionCode`是一个指示当前版本的数字形式,结构为`1{1}1{2}4{3}`,如`121040`,这个数值越大,表明版本越新.

### jQuery
一个指向`jQuery`库的引用,可以直接获得jQuery对象.  
```
let $ = MExt.jQuery;
$("body").on("click", (e) => {});
```

### configList
一个包含了当前所有可用配置项的集合,一般用不到.   

### ValueStorage
```
function get(id(string)): any {}
function set(id(string), val(any)): void {}
function delete(id(string)): void {}
```
是一个基于`localStroage`的简单包装,不过会将所有的值以JSON的形式存入localStorage内.  
建议仅用于存储配置项的值,不建议频繁写入.  
如有此类需求,请直接操作localStorage或者其他存储.  
**!注意!** 禁止将数据存储进cookies内,有这种行为的模块将被禁止上架插件市场.  

### Units
```
function appendStyle(css(string)): void {}
function getRequest(name(string)): string | false {}
```
一个简单的工具库.  
  
`appendStyle`会将css代码即时添加到页面内,并立刻生效.  
这个函数仅接受一个`string`参数.  
**!注意!** 所有的css代码会共用一个`style`元素,如果你添加了有语法错误的css代码,会导致后面的代码都无法生效.  
  
`getRequest`能够获取当前页面的`location`里的查询参数,如果参数不存在则返回false.  
该函数仅接受一个`string`参数.  
```
// location = "https://www.mcbbs.net/home.php?mod=space&uid=2048697"

getRequest("mod"); // "space"
getRequest("username"); // false
```

## 事件
MCBBS Extender Core在`v2.0.3`以上的版本提供了一些事件,用于捕捉那些难以被监控的用户事件,如打开评分窗口,展开帖子预览等含有异步操作的,无法通过监听触发按钮的`click`事件而即时判断生效的操作.  
这些事件触发使用`MutationObserver`监控实现,拥有极高的性能和优雅的实现.  
这些事件仅可通过jQuery的`on`或者`bind`监听,无法使用`addEventListener`监听.  
以下是Core提供的事件列表.

### ThreadPreview
```
ThreadPreviewPreOpen
ThreadPreviewOpened
ThreadPreviewClosed
```
帖子列表打开预览事件,用户点击板块内帖子列表上的"预览"按钮会触发.  
`PreOpen`代表用户已经按下"预览"按钮,但是帖子预览并未加载完成.  
`Opened`代表帖子预览已经加载完成.  
`Closed`代表帖子预览被用户关闭.  
事件对象内的`target`属性指向打开的帖子预览的元素.  

### ThreadFlush
```
ThreadFlushStarted
ThreadFlushFinished
```
回帖内容刷新事件,用户对帖子翻页时,或者对帖子评分时会触发.  
`Started`代表帖子开始异步加载.  
`Finished`代表帖子已经完全加载.  
**!注意!** `ThreadFlushStarted`事件并不总是会被触发.
事件对象内的`target`属性指向打开的帖子预览的元素.  

懒得写了,自己翻源码吧