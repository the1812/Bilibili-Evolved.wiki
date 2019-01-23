# 文档:构建工具
使用构建工具可以简化工作流程, 只需编写预览版脚本和依赖项, 就能自动生成其他三个版本.

构建工具代码位于`./builder/dotnet/`.

## 环境需求
* [.NET Core 2.1+](https://www.microsoft.com/net)
* npm 包 [uglify-es](https://www.npmjs.com/package/uglify-es), [clean-css](https://github.com/jakubpawlowicz/clean-css-cli), [html-minifier](https://www.npmjs.com/package/html-minifier). (全局安装或局部安装皆可)

## 编译
> 如果希望直接使用编译好的文件, 可以直接跳过此步骤.
```powershell
./builder/dotnet> dotnet publish -c Release -o publish/
```
这将在`./builder/dotnet/publish/`中产生`build.dll`及依赖项.
## 运行
```powershell
> dotnet builder/dotnet/publish/build.dll
```
运行时需要载入配置文件, 路径为`./builder/builder-config.json`, 更换此路径需要修改源代码`.builder/dotnet/Program.cs`.
### 配置文件
默认配置如下:
```json
{
    "preview": "bilibili-evolved.preview.user.js",
    "offline": "bilibili-evolved.offline.user.js",
    "previewOffline": "bilibili-evolved.preview-offline.user.js",
    "master": "bilibili-evolved.user.js",
    "logoPath": "images/logo.png",
    "owner": "the1812"
}
```
* `preview`: 预览版源文件, 将以此为基础产生其他三个版本.
* `offline/previewOffline/master`: 分别指定三个版本的输出文件名.
* `logoPath`: 指定脚本图标的路径, 将用于离线版构建.
* `owner`: 如果仓库是Fork过的, 需要更改所有者名称.

## 附: Visual Studio Code 任务配置参考
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Run Project Builder",
            "type": "shell",
            "command": "dotnet builder/dotnet/publish/build.dll",
            "options": {
                "cwd": "./"
            },
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": []
        },
        {
            "label": "Compile Project Builder",
            "type": "shell",
            "command": "dotnet publish -c Release -o publish/",
            "options": {
                "cwd": "./builder/dotnet/"
            },
            "group": "build",
            "problemMatcher": []
        }
    ]
}
```