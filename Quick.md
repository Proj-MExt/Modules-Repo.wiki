# MCBBS Extender 模块开发快速起步

## 1. 定义脚本模块信息
```
// ==UserScript==
// @name         Example Module
// @namespace    https://example.zapic.cc/
// @version      0.1
// @description  Example Modulee
// @author       Zapic
// @match        https://www.mcbbs.net/*
// @run-at       document-body
// @grant        unsafeWindow
// ==/UserScript==
```

## 2. 创建基本结构
```
(async () => {
    await unsafeWindow.MExt;
    const MExt = unsafeWindow.MExt;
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
    await unsafeWindow.MExt;
    const MExt = unsafeWindow.MExt;
    const Module = {
        "core": () => { alert("LJYYSNMSL"); },
        "style": "body {filter: gray-scale(1); } ",
        "config": [
              {
                   "id": "ljyysnmsl",
                   "type": "check",
                   "default": true,
                   "name": "LJYYSNMSL",
                   "desc": "大喊LJYYSNMSL"
              }
        ],
        "runcase": () => { return MExt.ValueStorage.get("ljyysnmsl") && window.location == "https://www.mcbbs.net/?458143" }
    }
})();
```

## 4. 导出模块
```
MExt.exportModule(Module);
```