# MCBBS Extender文档参考
以下内容解释了`MExt对象`以及`MCBBS Extender Core`会提供哪些功能与事件.

## MExt对象
### 基本结构
```
MExt = {
    "exportModule": exportModule(function),
    "versionName": versionName(string),
    "versionCode": versionCode(int),
    "jQuery": $(Object),
    "configList": configList(array),
    "Storage": {
        "get": getValue(function),
        "set": setValue(function),
        "delete": deleteValue(function)
    },
    "Units": {
        "appendStyle": appendStyle(function),
        "getRequest": getRequest(function),
        "debugLog": debugLog(function),
    }
};
```

### exportModule
```
function exportModule (...Module(Object)): void {}
```
用于导出模块,无返回值,加载模块出错时会直接向控制台输出日志.  
这个方法接受多个参数,允许你一次加载多个模块,而不需要反复调用该方法.  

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

### Storage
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
function debugLog(any): void {}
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
  
`debugLog`是`console.debug`的一个简单包装,用于兼容旧的MCBBS Extender模块,一般用不到.  


## 事件
MCBBS Extender Core在`v2.0.3`以上的版本提供了一些事件,用于捕捉那些难以被监控的用户事件,如打开评分窗口,展开帖子预览等含有异步操作的,无法通过监听触发按钮的`click`事件而即时判断生效的操作.  
这些事件触发使用`MutationObserver`监控实现,拥有极高的性能和优雅的实现.  
这些事件具有冒泡属性,意味着你可以直接在目标元素上监听事件,也可以直接在`window`上监听.  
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
对帖子内容作出修改的脚本在刷新后修改会丢失,可以监听`Finished`事件进行重载.  
`Started`代表帖子开始异步加载.  
`Finished`代表帖子已经完全加载.  
**!注意!** `ThreadFlushStarted`事件并不总是会被触发.
事件对象内的`target`属性指向打开的帖子预览的元素.  

### RateWindow | ReplyWindow | ReportWindow
```
RateWindowPreOpen
RateWindowOpened
RateWindowClosed
ReplyWindowPreOpen
ReplyWindowOpened
ReplyWindowClosed
ReportWindowPreOpen
ReportWindowOpened
ReportWindowClosed
```
评分|回复|举报 窗口 预开启|打开|关闭 事件.
`PreOpen`代表窗口已打开但未完全加载.
`Opened`代表窗口已完全打开,内容已加载.
`Closed`代表窗口已关闭.
**注意**,此类事件`PreOpen`|`Opened`|`Closed`的`target`可能不总是指向同一元素,使用时请注意检查,在后期这个问题将会优化.

### NewReplyAppended
代表用户回复了帖子,由Discuz Ajax加进了回帖列表.
如果需要对帖子内容进行修改,可以监听此事件处理新加的回帖.
`target`指向新的楼层元素.

### ThreadsListLoad
```
ThreadsListLoadStart
ThreadsListLoadFinished
```
板块帖子列表异步加载事件.  
在板块列表内点击"下一页"触发此事件.
`target`指向"下一页"按钮.
