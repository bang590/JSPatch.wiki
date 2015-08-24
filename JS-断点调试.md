JSPatch 支持使用 Safari 自带的调试工具对 JS 脚本进行断点调试：

![](images/debuggerCN.png)

###启动调试工具

首先需要开启 Safari 调试菜单：Safari -> 偏好设置 -> 高级 -> 勾选[在菜单栏中显示“开发”菜单]

接着启动APP -> Safari -> 开发 -> 选择你的机器 -> JSContext

即可开始调试。

###资源列表

资源列表列出了 JSPatch 所有执行中的脚本文件，点开文件后可以对其进行断点调试。

资源列表的文件名可以通过 `+evaluateScript:withSourceURL:` 接口设置，`sourceURL` 参数即是这里的资源文件名。

若直接使用 `+evaluateScript:` 接口，没有设置 `sourceURL`，会自动分配一个随机文件名。