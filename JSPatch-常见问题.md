## 字符串 / 数组 / 字典 操作问题

刚使用 JSPatch 经常会对 NSString / NSArray / NSDictionary / NSDate 这四个类的使用感到迷惑，因为 JS 语言本身有对应的这四个类型，会跟 OC 的这四个类混淆。要避免混淆，要弄清楚两点：

1.需要认清这四个类有 JS 跟 OC **两种类型**

```objc
//OC
@implementation JPTestObject
+ (NSString *)name {
  return @"I'm NSString";
}
+ (NSMutableDictionary *)info {
  return @{@"k": @"v"};
}
+ (NSArray *)users {
  return @[@"alex", @"bang", @"cat"];
}
@end
```

```js
var ocStr = JPTestObject.name();
var ocInfo = JPTestObject.info();
var ocUsers = JPTestObject.users();

//以上三个是从 OC 返回的 OC 对象，可以调用 OC 方法：
ocStr.rangeOfString("I'm");   //OK
ocInfo.addObject_forKey("a", "b");   //OK
ocUsers.firstObject();    //OK

///////////////////////////////////////

var str = "I'm JS String";
var info = @{"k": "v"};
var users = ["alex", "bang", "cat"];

//以上三个是 JS 对象，不能调用 OC 方法：
str.rangeOfString("I'm");   //crash
str.addObject_forKey("a", "b");   //crash
str.firstObject();    //crash
```

2.若要**用JS语法操作**这些类型，要确保它是 JS 对象。

```js
//错误：ocStr 不是 JS 对象，不能用 JS 语法拼接字符串
var newStr = ocStr + "js string";   

//正确：已用 .toJS() 接口转为 JS 对象，可以用 JS语法操作
var transStr = ocStr.toJS();
var newStr = transStr + "js string";  


//错误：ocUsers 不是 JS 对象，不能用[]语法，也不能用 JS 语法遍历
var firstUser = ocUser[0];
for (var i = 0; i < ocUsers.length; i ++) {
  var user = ocUsers[i];
}


//正确：已用 .toJS() 接口转为 JS 对象，可以用 JS语法操作
var transArr = ocUsers.toJS();
var firstUser = ocUser[0];
for (var i = 0; i < transArr.length; i ++) {
  var user = transArr[i];
}
```


## stringWithFormat

在 JSPatch **不支持**调用 `[NSString stringWithFormat:@""]` 方法，原因是这是参数个数可变方法，JSPatch 原理是通过 NSInvocation 动态调用方法，而 NSInvocation 不支持可变参数，参见[官方文档](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSInvocation_Class/index.html)。

若需要拼接字符串，请把 NSString 对象全转为 JS String 后在 JS 语法下拼接。另外在 JS 语法下数字也可以直接用运算符拼接：

```
OC:
NSString *ret = [NSString stringWithFormat:@"name:%@ age:(%d)", @"alex", @"12"];

JS:
var ret = "name:" + "alex" + " age:(" + 12 + ")";
```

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

## for...in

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

## dealloc问题

在 JSPatch 脚本不能替换 `-dealloc` 方法。原因：

在调用到 JS 替换的 deadlock 方法时，按目前流程会把当前对象包装成 weakObject 传给 JS，在包装的过程会出现以下crash：
```
Cannot form weak reference to instance (0x7fb74ac26270) of class JPTestObject. It is possible that this object was over-released, or is in the process of deallocation.
```

意思是在 dealloc 过程中对象不能赋给一个 weak 变量，无法包装成一个 weakObject 给 JS。

若在这里不包装当前调用对象，或不传任何对象给 JS，就可以成功执行到 JS 上替换的 dealloc 方法，但这时没有调用原生 dealloc 方法，此对象不会释放成功，会造成内存泄露。若在执行完 JS 的 dealloc 方法后再强制调用一遍原 OC 的 dealloc 方法，会crash，原因猜测是 ARC 对 dealloc 这个方法做了处理，当调用的函数名是 `dealloc` 时会做一些做，而我们替换了 dealloc 方法后原生的 dealloc 方法名就变成了 `_JPdealloc`，调用这个方法时没有进入到 ARC 的一些处理逻辑里。

## 其他

[如何获取和修改property](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#property)  
[如何获取和修改私有变量](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E7%A7%81%E6%9C%89%E6%88%90%E5%91%98%E5%8F%98%E9%87%8F)  
[如何修改类方法](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E8%A6%86%E7%9B%96%E7%B1%BB%E6%96%B9%E6%B3%95)  
[如何调用 super 方法](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#super)  
[带下划线的方法如何调用]  (https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E6%96%B9%E6%B3%95%E5%90%8D%E8%BD%AC%E6%8D%A2)/[如何替换](https://github.com/bang590/JSPatch/wiki/defineClass%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E8%A6%86%E7%9B%96%E6%96%B9%E6%B3%95)  
[如何传 @selector 参数](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#selector)  
[如何使用和修改常量/宏/静态变量](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#9-%E5%B8%B8%E9%87%8F%E5%AE%8F%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F)  
[如何用于Swift](https://github.com/bang590/JSPatch/wiki/%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#10-swift)  