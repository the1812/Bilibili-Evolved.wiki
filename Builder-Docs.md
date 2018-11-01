# 文档:构建工具
使用构建工具可以简化工作流程, 只需编写预览版脚本和依赖项, 就能自动生成其他三个版本.

构建工具代码位于`./builder/dotnet/`.

## 环境需求
* [.NET Core 2.1](https://www.microsoft.com/net)
* Node.js 包 [uglify-es](https://www.npmjs.com/package/uglify-es) (全局安装或局部安装皆可)

## 编译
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
*稍后添加*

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