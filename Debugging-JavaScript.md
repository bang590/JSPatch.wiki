We can use Safari Web Inspector to debug JSPatch script in iOS8 +:

![](images/debuggerCN.png)

###Run

To start using Web Inspector, you must first enable the Develop menu:  

Safari -> Preference -> Advanced -> Enable the "Show Develop menu in menu bar"  

Then start your APP -> Open Safari -> Develop menu -> Choose your device -> JSContext  

You can start to debug JSPatch scripts now.

If you try to connect your device instead of Simulator, you should enable the Web Inspector in you device: System Setting -> Safari -> Advance -> enable the "Web Inspector".

For more information of Web Inspector, please see the [official documents](https://developer.apple.com/library/safari/documentation/AppleApplications/Conceptual/Safari_Developer_Guide/GettingStarted/GettingStarted.html)

###Resource list

Resources will list all JSPatch script files executed, open these files you can add debugger into it.

If you execute script through `[JPEngine evaluateScript:script]`, will show as `main.js` in resource list.

If you execute script through `[JPEngine evaluateScriptWithPath:filePath]`, will show as the original name of the JS file in resource list.