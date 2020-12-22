# 模块结构  
### 1. 定义脚本Meta信息:
由于模块依赖导出到`unsafeWindow`的`MExt`对象,所以需要与MCBBS Extender Core同时运行(`document-start`)或者晚于(`document-body`/`document-end`/...)MCBBS Extender Core运行.  
同时需要获得使用`unsafeWindow`的权限,以从`unsafeWindow`导入`MExt`对象.
```
// @run-at       document-body
// @grant        unsafeWindow
```
一个示例的Meta信息:
```
// ==UserScript==
// @name         Example Module
// @namespace    https://example.zapic.cc/
// @version      0.1
// @description  Example Module
// @author       Zapic
// @match        https://www.mcbbs.net/*
// @run-at       document-body
// @grant        unsafeWindow
// ==/UserScript==
```
  
### 2. 定义模块:  
```
const ExampleModule = {
    "config": array(configObject),
    "core": function,
    "style": string,
    "case": function:boolean
}
```
结构内的每一项都是可选的.  
  
`config`的值是一个包含`configObject`的`array`,加载时Core将会使用`array`的`forEach`方法遍历并添加到设置菜单里.  
**!注意!** 只有当模块与Core同时运行时,`config`才会被正常显示在配置菜单里.  
`configObject`的结构如下:
```
{
        "id": string,
        "default": string,
        "type": string(configType),
        "name": string,
        "desc": string
}
```
结构内每一项都是**必须**的.  
* `id` 指定数据名称,这个数据会被存入`ValueStorage`里,可以通过`valueStorage.get(id)`获取.  
* `default` 指定一个默认值,模块初次加载时会向`ValueStorage`里存入这个默认值.
* `type` 指定数据类型,必须为以下值中的一个:
  * `num` -- 数字,将为用户提供一个数字输入框.
  * `check` -- 选择框,为用户提供一个选择框,存储值为布尔值.
  * `text` -- 文本,为用户提供一个单行文本框.
  * `textarea` -- 多行文本,为用户提供一个多行文本框.
* `name` 指定该配置的显示名称,支持HTML,将在设置菜单里显示.  
* `desc` 指定该配置的注释,支持HTML,将在设置菜单里显示.  
  
如:  
```
{
        "id": "ljyys", 
        "default": "nmsl", 
        "type": "text", 
        "name": "LJYYS", 
        "desc": "我可去你的LJYYS吧"
}
```
一个`config`的示例:
```
"config": [
    {
        "id": "ljyys", 
        "default": "nmsl", 
        "type": "text", 
        "name": "LJYYS", 
        "desc": "我可去你的LJYYS吧"
    },
    { ... },
    { ... }
]
```
  
`core`需要一个`function`,当Core判断模块需要被加载时会被调用:  
```
"core": () => {
    // Code here...
}
```
`style`需要一个`string`,当Core判断模块需要被加载时会被加入到页面里并生效.  
```
"style": `
#example{
    width: 100%
}
`
```

`case`需要一个返回类型为`boolean`的函数,如果`case`的返回值为`true`,`core`内的代码将会被执行,`style`将会被添加到页面上,反之亦然.  
但是无论如何,`config`都会被遍历并加载.
你可以从`ValueStorage`里读取指定设置项的值:
```
"case": () => {return MExt.ValueStorage.get(id)}
```
或者自行判断:
```
"case": ()=>{
    return document.getElementById("example") == null ? false : true
}
```
如果不指定`case`,模块将会始终被运行.  
### 3. 导出模块
调用`MExt`里的`exportModule`方法即可导出模块,该方法可以接受多个函数.
```
MExt.exportModule(Module1);
MExt.exportModule(Module1,Module2,Module3,Module4);
```