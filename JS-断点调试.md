在 iOS8 下，JSPatch 支持使用 Safari 自带的调试工具对 JS 脚本进行断点调试：

![](images/debuggerCN.png)

### 启动调试工具

首先需要开启 Safari 调试菜单：Safari -> 偏好设置 -> 高级 -> 勾选[在菜单栏中显示“开发”菜单]

接着启动APP -> Safari -> 开发 -> 选择你的机器 -> JSContext

即可开始调试。

连接真机调试时，需要打开真机的web检查器：设置 -> Safari -> 高级 -> Web检查器

### 资源列表

资源列表列出了 JSPatch 所有执行中的脚本文件，点开文件后可以对其进行断点调试。

通过 `[JPEngine evaluateScript:script]` 接口执行的脚本，在资源列表里都表示为 `main.js`。

通过 `[JPEngine evaluateScriptWithPath:filePath]` 接口执行的脚本，在资源列表里会以原文件名表示。