## 设置
### 终端shell更改
windows版在安装VS code之后，打开终端是cmd或者powershell，bash shell更好用。
>GUI
* 文件->首选项->设置->功能->终端
* 修改 终端在 Windows 上使用的 Shell 的路径。本人用的是Git的bash。```C:\Program Files\Git\bin\bash.exe```
>setting.json
* 文件->首选项->设置->右上角 打开设置(json)
* ```"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe"```
* 参考：[setting](https://code.visualstudio.com/docs/editor/integrated-terminal#_windows)

###新版VSCode（V1.66）※2022/5/1
>
```
 "terminal.integrated.profiles.windows": {
        "PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell"
        },
        "Command Prompt": {
            "path": [
                "${env:windir}\\Sysnative\\cmd.exe",
                "${env:windir}\\System32\\cmd.exe"
            ],
            "args": [],
            "icon": "terminal-cmd"
        },
        "Git-Bash": {
            "path":"D:\\Program Files\\Git\\bin\\bash.exe",
            "args": []
        }
    },
    "terminal.integrated.defaultProfile.windows":"Git-Bash"
```

### 代理设置
* 文件->首选项->设置->应用程序->代理服务器
* 填写 *proxy*
* 勾选掉 *Proxy Strict SSL*

### 代码保存时自动格式化
```
"files.autoSave": "onFocusChange"
"editor.formatOnSave": true,
```

### 不同语言
* python安装插件，可有代码提示之类。参考:[python](https://www.cnblogs.com/bloglkl/p/5797805.html)

## 插件
### 快捷拷贝相对路径
* 安装插件*Copy Relative Path*
* 右击菜单就会出现"Copy Relative Path"

### Mocha代码智能提示
* 安装插件*ES6 Mocha Snippets*
* describe,it等可智能提示，参考：[ES6 Mocha Snippets](https://marketplace.visualstudio.com/items?itemName=spoonscen.es6-mocha-snippets)

### nodejs项目
Ctrl+S可自动实现fix eslint
* 安装eslint，插件prettier
* 在setting.json文件里追加一下
```
"javascript.updateImportsOnFileMove.enabled":"always"
"prettier.eslintIntegration": true,
"files.autoSave": "onFocusChange",
"eslint.autoFixOnSave": true,
```
参考：
[updateImportsOnFileMove](https://code.visualstudio.com/Docs/languages/javascript#_update-imports-on-file-moves),
[prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode),
[autoSave](https://code.visualstudio.com/docs/editor/codebasics#_save-auto-save),
[autoFixOnSave](https://code.visualstudio.com/updates/v1_7#_linter-extensions)

## 小技巧

### 快捷键
* Shift+Alt+F 规范化脚本
* Ctrl+` 开关终端

### 简化终端显示路径
* ```export PS1="$ "```


***

参考：
[使用VScode进行python编程](http://developer.51cto.com/art/201809/582991.htm#topx)


