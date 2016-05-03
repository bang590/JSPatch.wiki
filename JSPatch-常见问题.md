## 搜索

有问题请先搜索，github 的 issue 和 wiki 已经差不多提到所有问题了，可以用 Google 搜索：  

[https://www.google.com.hk/search?q=私有变量%20site%3Agithub.com%2Fbang590%2FJSPatch](https://www.google.com.hk/search?q=私有变量%20site%3Agithub.com%2Fbang590%2FJSPatch)

把{私有变量}替换成你想问的关键字就行。

## 索引

[字符串 / 数组 / 字典 操作问题](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#%E5%AD%97%E7%AC%A6%E4%B8%B2--%E6%95%B0%E7%BB%84--%E5%AD%97%E5%85%B8-%E6%93%8D%E4%BD%9C%E9%97%AE%E9%A2%98)  
[stringWithFormat](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#stringwithformat)  
[NSNumber 相关问题](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#nsnumber-%E7%9B%B8%E5%85%B3%E9%97%AE%E9%A2%98)  
[for...in](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#forin)  
[block 相关问题](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#block-%E7%9B%B8%E5%85%B3%E9%97%AE%E9%A2%98)  
[内存释放问题](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#%E5%86%85%E5%AD%98%E9%87%8A%E6%94%BE%E9%97%AE%E9%A2%98)  

[如何获取和修改property](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E8%8E%B7%E5%8F%96%E4%BF%AE%E6%94%B9-oc-%E5%AE%9A%E4%B9%89%E7%9A%84-property)  
[如何获取和修改私有变量](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E7%A7%81%E6%9C%89%E6%88%90%E5%91%98%E5%8F%98%E9%87%8F)  
[如何修改类方法](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E8%A6%86%E7%9B%96%E7%B1%BB%E6%96%B9%E6%B3%95)  
[如何调用 super 方法](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#super)  
[带下划线的方法如何调用]  (https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E6%96%B9%E6%B3%95%E5%90%8D%E8%BD%AC%E6%8D%A2)/[如何替换](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#%E8%A6%86%E7%9B%96%E6%96%B9%E6%B3%95)  
[如何传 @selector 参数](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#selector)  
[如何使用和修改常量/宏/静态变量](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#10-%E5%B8%B8%E9%87%8F%E6%9E%9A%E4%B8%BE%E5%AE%8F%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F)  
[如何用于Swift](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95#11-swift)  
[如何调用 C 函数](https://github.com/bang590/JSPatch/wiki/%E5%88%9B%E5%BB%BA%E6%89%A9%E5%B1%95#%E7%A4%BA%E4%BE%8B%E6%B7%BB%E5%8A%A0c%E5%87%BD%E6%95%B0%E6%94%AF%E6%8C%81)  
[webView 无法使用问题](https://github.com/bang590/JSPatch/wiki/performSelectorInOC-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#uiwebview%E4%BE%8B%E5%AD%90)  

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
info.addObject_forKey("a", "b");   //crash
users.firstObject();    //crash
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
var firstUser = transArr[0];
for (var i = 0; i < transArr.length; i ++) {
  var user = transArr[i];
}
```


## stringWithFormat

JSPatch 支持调用 stringWithFormat，不过所有参数类型都需改为 `%@`:

```objc
//OC
[NSString stringWithFormat:@"name:%@, age:%d", @"alex", 12];
```
```js
//JS
NSString.stringWithFormat("name:%@, age:%@", "alex", 12);
```

虽然支持 `stringWithFormat`，但还是建议使用 JS 语法拼接字符串：

```js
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