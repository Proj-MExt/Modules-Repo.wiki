# MCBBS Extender 模块开发快速起步
这是一个简单的例子,会像你展现一个模块的基本结构.  

## 1. 定义脚本模块信息
```
// ==UserScript==
// @name         LJYYSNMSL
// @namespace    https://example.zapic.cc/
// @version      0.1
// @description  大喊LJYYSNMSL
// @author       Zapic
// @match        https://www.mcbbs.net/*
// @run-at       document-body
// @grant        unsafeWindow
// ==/UserScript==
```

## 2. 创建基本结构
```
(async () => {
    const MExt = await new Promise(_ => { !unsafeWindow.MExt ? unsafeWindow.addEventListener("MExtLoaded", __ => { _(unsafeWindow.MExt) }) : _(unsafeWindow.MExt)});
    const Module = {
        "core": () => {},
        "style": "",
        "config": [],
        "runcase": () => {}
    }
})();
```

## 3. 编写代码
```
(async () => {
    const MExt = await new Promise(_ => { !unsafeWindow.MExt ? unsafeWindow.addEventListener("MExtLoaded", __ => { _(unsafeWindow.MExt) }) : _(unsafeWindow.MExt)});    const MExt = unsafeWindow.MExt;
    const Module = {
        "core": () => { alert("LJYYSNMSL"); },
        "style": "body { filter: gray-scale(1); } ",
        "config": [
              {
                   "id": "ljyysnmsl",
                   "type": "check",
                   "default": true,
                   "name": "LJYYSNMSL",
                   "desc": "大喊LJYYSNMSL"
              }
        ],
        "runcase": () => { return (MExt.Storage.get("ljyysnmsl") && window.location == "https://www.mcbbs.net/?458143"); }
    }
})();
```

## 4. 导出模块
```
MExt.exportModule(Module);
```

## 5. 结果
```
// ==UserScript==
// @name         LJYYSNMSL
// @namespace    https://example.zapic.cc/
// @version      0.1
// @description  大喊LJYYSNMSL
// @author       Zapic
// @match        https://www.mcbbs.net/*
// @run-at       document-body
// @grant        unsafeWindow
// ==/UserScript==

(async () => {
    const MExt = await new Promise(_ => { !unsafeWindow.MExt ? unsafeWindow.addEventListener("MExtLoaded", __ => { _(unsafeWindow.MExt) }) : _(unsafeWindow.MExt)});
    const MExt = unsafeWindow.MExt;
    const Module = {
        "core": () => { alert("LJYYSNMSL"); },
        "style": "body { filter: gray-scale(1); } ",
        "config": [
              {
                   "id": "ljyysnmsl",
                   "type": "check",
                   "default": true,
                   "name": "LJYYSNMSL",
                   "desc": "大喊LJYYSNMSL"
              }
        ],
        "runcase": () => { return (MExt.Storage.get("ljyysnmsl") && window.location == "https://www.mcbbs.net/?458143"); }
    }
    MExt.exportModule(Module);
})();
```