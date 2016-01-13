##NSString 相关问题

###转换

在 JSPatch 脚本里有 **两种** 字符串，一种是在 JS 定义的
 JS String，另一种是从 OC 传过来的 NSString 对象：
```objc
//OC
@implementation JPTestObject
+ (NSString *)name {
  return @"I'm NSString";
}
@end
```

```js

var str = "I'm JS String";
var ocStr = JPTestObject.name();

str.rangeOfString("I'm");  //crash, str 是 JS字符串，没有rangeOfString方法
ocStr.rangeOfString("I'm");  //OK

var concatStr = str + " in JSPatch";  //OK JS字符串可以拼接，变成"I'm JS String in JSPatch"
var contactOCStr = ocStr + " in JSPatch";  //错误，ocStr不能当成JS字符串去拼接
```

NSString 对象和 JS String 可以互转：
```js
//NSString可通过 .toJS() 转为 JS String：
var ocToJSStr = ocStr.toJS();
var contactOCStr2 = ocToJSStr + " in JSPatch";  //OK，ocToJSStr是JS字符串，可以用于拼接。

//JS String 可以转为 NSString 对象：
var jsToOCStr = NSString.alloc().initWithString(str);
jsToOCStr.rangeOfString("I'm");  //OK
```

JS String传入 OC 方法后会自动转为 OC 里的 NSString 对象，不需要额外做处理：
```
var ocStr = NSMutableString.alloc().init();
var jsStr = "jspatch";
ocStr.appendString(jsStr); //JS String 直接传入 OC
```

### stringWithFormat

需要注意的是在 JSPatch **不支持**调用 `[NSString stringWithFormat:@""]` 方法，原因是这是参数个数可变方法，JSPatch 原理是通过 NSInvocation 动态调用方法，而 NSInvocation 不支持可变参数，参见[官方文档](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSInvocation_Class/index.html)。

若需要拼接字符串，请把 NSString 对象全转为 JS String 后在 JS 语法下拼接，在 JS 语法下数字也可以直接用运算符拼接：

```
OC:
NSString *ret = [NSString stringWithFormat:@"name:%@ age:(%d)", @"alex", @"12"];

JS:
var ret = "name:" + "alex" + " age:(" + 12 + ")";
```

##NSArray / NSDictionary / NSDate 相关问题

NSArray / NSDictionary / NSDate 与上述 NSString 一样，在 JSPatch 都存在两种对象，JS 有原生的 Array / Dictionary object / Date，分别与这三个 OC 对象对应，与 NSString 一样，从 OC 传过来的就是 OC 对象，在 JS 生成的就是 JS 原生对象，同样可以通过 `.toJS()` 以及 OC 对象的初始化方法互转。

```objc
//OC
@implementation JPTestObject
+ (NSArray *)returnNSArray {
    return @[@"Objective-C", @"Swift"];
}
@end
```
```js
var ocArray = JPTestObject.returnNSArray()    //OC返回的NSArray对象
var array = ["Objective-C", "Swift"]  //JS原生数组

var str = array[0];   //正确，JS原生数组可以用下标方式取值
var str = ocArray[0]; //错误，得到的是一个不正确的对象，不要使用下标的方式获取 NSArray / NSDictionary 对象。

array.objectAtIndex(0);  //错误，JS原生数组不能调用 NSArray 方法
ocArray.objectAtIndex(0);  //正确

//互转：
var ocToJSArr = ocArray.toJS()
var jsToOCArr = NSArray.alloc().initWithArray(array)

var str = ocToJSArr[0]  //正确
jsToOCArr.objectAtIndex(0)  //正确
```

NSDictionary 与 NSDate 同理。

##NSNumber 相关问题

NSNumber 与上述四个类型**不一样**，所有数值类型以及 NSNumber 对象到 JS 后都会变成数值，不能再调用这个数值的任何方法：

```objc
//OC
@implementation JPTestObject
+ (NSNumber *)returnNSNumber {
    return @(42);
}
+ (int)returnInt
{
  return 42;
}
@end
```

```js
var numFromOC = JPTestObject.returnNumber()
var intFromOC = JPTestObject.returnInt()
var jsNum = 42

//以上三个变量是相等的：
console.log(numFromOC == intFromOC == jsNum) //true

//不能调用 NSNumber 方法：
numFromOC.isEqualToNumber(42);  //crash

//所有数值操作都应该在 JS 语法下操作：
parseInt(numFromOC);
var all = numFromOC + intFromOC + jsNum;
```

## JS for...in

首先从 OC 返回的 NSArray / NSDictionary 对象是不能直接用 for...in 遍历的，需要调用 `.toJS()` 后才能进行遍历，详情见上文。

然后在遍历数组时，JavaScript 的 for...in 语法定义与 Objective-C 不同：

```objc
//OC
NSArray *arr = @[@"name", @"age"];
for (var o in arr) {
  NSLog(@"%@", o); //输出 name age
}
```

```js
var arr = ["name", "age"];
for (var o in arr) {
  console.log(o); //输出 0, 1，表示遍历数组的序号
  console.log(arr[o]); //输出 name age，这样才表示数组的值
}
```

## block 相关问题
若使用 block 时出现 crash，最常见的原因是在 block 里使用了 `self` 变量，应该在 JS 声明另一个变量持有 self，[详情见这里](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#block-%E9%87%8C%E4%BD%BF%E7%94%A8-self-%E5%8F%98%E9%87%8F)。

另外请详读 block 的[传递规则](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#block-%E4%BC%A0%E9%80%92)，以及使用 block 的几个[限制](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E9%99%90%E5%88%B6)。

## 内存释放问题

如果一个 OC 对象被 JS 引用，或者在 JS 创建这个对象，这个 OC 对象在退出作用域后不会马上释放，而是会等到 JS 垃圾回收时才释放，这会导致一些 OC 对象延迟释放：
```js
defineClass('JPTestObject', {
  testObj: function() {
    var view = UIView.alloc().init();
    //函数执行完退出作用域，或者手动把这个变量置为null，这个 OC 对象都不会立即释放
    //在 JS 没有变量持有这些对象后，JS 引擎会在垃圾回收时才释放
    view = null;
  }
});
```

没有被 JS 引用过的 OC 对象不受影响。更多讨论见 [#69](https://github.com/bang590/JSPatch/issues/69)



## 其他

[如何获取和修改property](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#property)  
[如何获取和修改私有变量](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E7%A7%81%E6%9C%89%E6%88%90%E5%91%98%E5%8F%98%E9%87%8F)  
[如何修改类方法](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E8%A6%86%E7%9B%96%E7%B1%BB%E6%96%B9%E6%B3%95)  
[如何调用 super 方法](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#super)  
[带下划线的方法如何调用]  (https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E6%96%B9%E6%B3%95%E5%90%8D%E8%BD%AC%E6%8D%A2)/[如何替换](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E8%A6%86%E7%9B%96%E6%96%B9%E6%B3%95)  
[如何传 @selector 参数](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#selector)  
[如何使用和修改常量/宏/静态变量](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#9-%E5%B8%B8%E9%87%8F%E5%AE%8F%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F)  
[如何用于Swift](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#10-swift)  