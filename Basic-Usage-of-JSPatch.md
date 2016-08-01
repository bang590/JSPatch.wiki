## 0. Index

> [1.require](#1-require)  
> [2.Invoke OC method](#2invoke-oc-method)  
> &nbsp;&nbsp;&nbsp;[Invoke class method](#invoke-class-method)  
> &nbsp;&nbsp;&nbsp;[Invoke instance method](#invoke-instance-method)  
> &nbsp;&nbsp;&nbsp;[Pass parameters](#pass-parameters)  
> &nbsp;&nbsp;&nbsp;[Property](#property)  
> &nbsp;&nbsp;&nbsp;[Convert name of method](#convert-name-of-method)  
> [3.defineClass](#3-defineclass)  
> &nbsp;&nbsp;&nbsp;[API](#api)  
> &nbsp;&nbsp;&nbsp;[Override method](#override-method)  
> &nbsp;&nbsp;&nbsp;[Override class method](#override-class-method)  
> &nbsp;&nbsp;&nbsp;[Override category method](#override-category-method)  
> &nbsp;&nbsp;&nbsp;[Super](#super)  
> &nbsp;&nbsp;&nbsp;[Property](#property)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Get/Modify property declared in OC](#getmodify-property-declared-in-oc)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Add property dynamically](#add-property-dynamically)  
> &nbsp;&nbsp;&nbsp;[Private member variable](#private-member-variable)  
> &nbsp;&nbsp;&nbsp;[Add new method](#add-new-method)  
> &nbsp;&nbsp;&nbsp;[Protocol](#protocol)  
> [4.Special type](#4-special-type)  
> &nbsp;&nbsp;&nbsp;[Struct](#struct)  
> &nbsp;&nbsp;&nbsp;[Selector](#selector)  
> &nbsp;&nbsp;&nbsp;[nil](#nil)  
> [5.NSArray / NSString / NSDictionary](#5nsarray--nsstring--nsdictionary)  
> [6.Block](#6block)  
> &nbsp;&nbsp;&nbsp;[Pass block](#pass-block)  
> &nbsp;&nbsp;&nbsp;[Use self in block](#use-self-in-block)  
> &nbsp;&nbsp;&nbsp;[Limitation](#limitation)  
> [7.__weak / __strong](#7-__weak--__strong)  
> [8.GCD](#8gcd)  
> [9.Pass parameter of type id*](#pass-parameter-of-type-id)  
> [10.Constant、Enum、Macros、Global variable](#constantenummacrosglobal-variable)  
> &nbsp;&nbsp;&nbsp;[Constant/Enum](#constantenum)  
> &nbsp;&nbsp;&nbsp;[Macros](#macros)  
> &nbsp;&nbsp;&nbsp;[Global variable](#global-variable)  
> [11.Swift](#11swift)  
> [12.Link dynamic library](#12link-dynamic-library)  
> [13.Debug](#13debug)

##1. require

You should call `require('className’)` before using Objective-C classes:

```js
require('UIView')
var view = UIView.alloc().init()
```

You can also import several classes at one time with comma as the seperator:

```js
require('UIView, UIColor')
var view = UIView.alloc().init()
var red = UIColor.redColor()
```

Or you can call `require()` method just before calling OC method:

```js
require('UIView').alloc().init()
```

<h2 id="2">2.Invoke OC method</h2>

<h3 id="2.1">Invoke class method</h3>

```js
var redColor = UIColor.redColor();
```

<h3 id="2.2">Invoke instance method</h3>

```js
var view = UIView.alloc().init();
view.setNeedsLayout();
```

<h3 id="2.3">Pass parameters</h3>

You can pass parameters into method just like in OC:

```js
var view = UIView.alloc().init();
var superView = UIView.alloc().init()
superView.addSubview(view)
```

<h3 id="2.4">Property</h3>

Don't forget to add `()` when accessing or modifying a property and you are actually calling its  getter and setter method:

```js
view.setBackgroundColor(redColor);
var bgColor = view.backgroundColor();
```

<h3 id="2.5">Convert name of method</h3>

If the method in OC has several parameters, you should use `_` as seperator:

```js
var indexPath = require('NSIndexPath').indexPathForRow_inSection(0, 1);
```

You should use double underline `__` in case a single underline exists in the name of OC method:

```js
// Obj-C: [JPObject _privateMethod];
JPObject.__privateMethod()
```

<h2 id="3">3. defineClass</h2>

<h3 id="3.1">API</h3>

```js
defineClass(classDeclaration, [properties,] instanceMethods, classMethods)
```

* @param `classDeclaration`: It is a string which represents the name of  a class, super class or protocol.
* @param `properties`: Properties you want to add, an array whose elements are string, it's optional.
* @param `instanceMethods`: Instance methods you want to add or override.
* @param `classMethods`: Class methods you want to add or override.

<h3 id="3.2">Override method</h3>

1.You can define an OC method in `defineClass` to override it, and just like calling a method, you should use underline `_` as the seperator:

```objc
// OC
@implementation JPTestObject
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
}
@end
```

```js
// JS
defineClass("JPTableViewController", {
  tableView_didSelectRowAtIndexPath: function(tableView, indexPath) {
    ...
  },
})
```

2.You should use double underline `__` to represent the original underline in OC method:

```objc
// OC
@implementation JPTableViewController
- (NSArray *) _dataSource {
}
@end
```

```js
// JS
defineClass("JPTableViewController", {
  __dataSource: function() {
  },
})
```

3.You can add prefix `ORIG` to call the original method:

```objc
// OC
@implementation JPTableViewController
- (void)viewDidLoad {
}
@end
```

```js
// JS
defineClass("JPTableViewController", {
  viewDidLoad: function() {
     self.ORIGviewDidLoad();
  },
})
```

<h3 id="3.3">Override class method</h3>

The third parameter of `defineClass()` is the class method you want to define or override. You should also follow the rules described above:

```objc
// OC
@implementation JPTestObject
+ (void)shareInstance
{
}
@end
```

```js
defineClass("JPTableViewController", {
  //实例方法
}, {
  //类方法
  shareInstance: function() {
    ...
  },
})
```

<h3 id="3.4">Override category method</h3>

You can override method declared in category just like they were in the class itself:

```objc
@implementation UIView (custom)
- (void)methodA {
}
+ (void)clsMethodB {
}
@end
```

```js
defineClass('UIView', {
  methodA: function() {
  }
}, {
  clsMethodB: function() {
  }
});
```

<h3 id="3.5">Super</h3>

You can use `self.super` as the keyword `super` in OC, therefore you can call method of super class:

```js
// JS
defineClass("JPTableViewController", {
  viewDidLoad: function() {
     self.super().viewDidLoad();
  }
})
```

<h3 id="3.6">Property</h3>

<h4 id="3.6.1">Get/Modify property declared in OC</h4>

You can use getter and setter method to access or modify property which is defined in OC:

```objc
// OC
@interface JPTableViewController
@property (nonatomic) NSArray *data;
@end
@implementation JPTableViewController
@end
```

```js
// JS
defineClass("JPTableViewController", {
  viewDidLoad: function() {
     var data = self.data();     //get property value
     self.setData(data.toJS().push("JSPatch"));     //set property value
  },
})
```

<h4 id="3.6.2">Add property dynamically</h4>

The second parameter of `defineClass()` is the properties you want to add. It is an array whose elements are string. These new properties can be accessed and modified in the same way as those defined in OC:

```js
defineClass("JPTableViewController", ['data', 'totalCount'], {
  init: function() {
     self = self.super().init()
     self.setData(["a", "b"])     //Set value of new property (id data)
     self.setTotalCount(2)
     return self
  },
  viewDidLoad: function() {
     var data = self.data()     //Get the value of property
     var totalCount = self.totalCount()
  },
})
```

<h3 id="3.7">Private member variable</h3>

You can use `valueForKey()` and `setValue_forKey()` to access and modify private member variables:

```objc
// OC
@implementation JPTableViewController {
     NSArray *_data;
}
@end
```

```js
// JS
defineClass("JPTableViewController", {
  viewDidLoad: function() {
     var data = self.valueForKey("_data")     //get member variables
     self.setValue_forKey(["JSPatch"], "_data")     //set member variables
  },
})
```

<h3 id="3.8">Add new method</h3>

You can add a new method to any class but type of all values is `id`:

```objc
// OC
@implementation JPTableViewController
- (void)viewDidLoad
{
     NSString* data = [self dataAtIndex:@(1)];
     NSLog(@"%@", data);      //output: Patch
}
@end
```

```js
// JS
var data = ["JS", "Patch"]
defineClass("JPTableViewController", {
  dataAtIndex: function(idx) {
     return idx < data.length ? data[idx]: ""
  }
})
```

If you are implementing a method declared in a protocol, you must specify which protocol you are implementing in  `defineClass()`. You can get more information about this in next section.

<h3 id="3.9">Protocol</h3>

When defining a class, you can force it to conform to a protocol. The syntax looks like OC:

```js
defineClass("JPViewController: UIViewController<UIScrollViewDelegate, UITextViewDelegate>", {

})
```

As we talked before, type of all values is id when adding a new method to a class. Here, the advantage of doing so is that your types can be inferred from the method definition in protocol:

```objc
@protocol UIAlertViewDelegate <NSObject>
...
- (void)alertView:(UIAlertView *)alertView clickedButtonAtIndex:(NSInteger)buttonIndex;
...
@end
```

```js
defineClass("JPViewController: UIViewController <UIAlertViewDelegate>", {
  viewDidAppear: function(animated) {
    var alertView = require('UIAlertView')
      .alloc()
      .initWithTitle_message_delegate_cancelButtonTitle_otherButtonTitles(
        "Alert",
        self.dataSource().objectAtIndex(indexPath.row()), 
        self, 
        "OK", 
        null
      )
     alertView.show()
  }
  alertView_clickedButtonAtIndex: function(alertView, buttonIndex) {
    console.log('clicked index ' + buttonIndex)
  }
})
```

<h2 id="4">4. Special type</h2>

<h3 id="4.1">Struct</h3>

JSPatch supports the following four struct types: CGRect/CGPoint/CGSize/NSRange, here is how we represent them in JS:

```objc
// Obj-C
UIView *view = [[UIView alloc] initWithFrame:CGRectMake(20, 20, 100, 100)];
[view setCenter:CGPointMake(10,10)];
[view sizeThatFits:CGSizeMake(100, 100)];
CGFloat x = view.frame.origin.x;

NSRange range = NSMakeRange(0, 1);
```

```js
// JS
var view = UIView.alloc().initWithFrame({x:20, y:20, width:100, height:100})
view.setCenter({x: 10, y: 10})
view.sizeThatFits({width: 100, height:100})

var x = view.frame().x
var range = {location: 0, length: 1}
```

For other Struct types, pleas take a look at this article [Add support to struct type](https://github.com/bang590/JSPatch/wiki/%E6%B7%BB%E5%8A%A0-struct-%E7%B1%BB%E5%9E%8B%E6%94%AF%E6%8C%81)

<h3 id="4.2">Selector</h3>

In JS, you can use string to represent a selector:

```objc
//Obj-C
[self performSelector:@selector(viewWillAppear:) withObject:@(YES)];
```

```js
//JS
self.performSelector_withObject("viewWillAppear:", 1)
```

<h3 id="4.3">nil</h3>

In JS, you can use both `null` and `undefined` to represent `nil` in OC while `nsnull` means `NSNull` in OC and `null` means `NULL` in OC:

```objc
//Obj-C
@implemention JPTestObject
+ (BOOL)testNull(NSNull *null) {
    return [null isKindOfClass:[NSNull class]]
}
@end
```

```js
//JS
require('JPTestObject').testNull(nsnull) //return 1
require('JPTestObject').testNull(null) //return 0

```

If you want to know if an object is nil or not, compare it to false rather than nil:

```js
var url = "";
var rawData = NSData.dataWithContentsOfURL(NSURL.URLWithString(url));
if (rawData != null) {} // This is wrong
// You should compare like this:
if (!rawData){}
//In the source code of JSPatch.js, undefined, null, isNil are converted to false in _formatOCToJS
```

<h2 id="5">5.NSArray / NSString / NSDictionary</h2>

NSArray, NSString and NSDictionary won't be converted to corresponding JS type, you can use them just like normal NSObject:

```objc
//Obj-C
@implementation JPObject
+ (NSArray *)data
{
  return @[[NSMutableString stringWithString:@"JS"]]
}
+ (NSMutableDictionary *)dict
{
    return [[NSMutableDictionary alloc] init];
}
@end
```

```js
// JS
require('JPObject')
var ocStr = JPObject.data().objectAtIndex(0)
ocStr.appendString("Patch")

var dict = JPObject.dict()
dict.setObject_forKey(ocStr, 'name')
console.log(dict.objectForKey('name')) //output: JSPatch
```

If you really need to convert them to corresponding JS type, please use `.toJS()` method:

```js
// JS
var data = require('JPObject').data().toJS()
//data instanceof Array === true
data.push("Patch")

var dict = JPObject.dict()
dict.setObject_forKey(data.join(''), 'name')
dict = dict.toJS()
console.log(dict['name'])    //output: JSPatch
```

<h2 id="6">6.Block</h2>

<h3 id="6.1">Pass block</h3>

If you want to pass an JS method as a block to OC, you should use `block(paramTypes, function)` to wrap it:

```objc
// Obj-C
@implementation JPObject
+ (void)request:(void(^)(NSString *content, BOOL success))callback
{
  callback(@"I'm content", YES);
}
@end
```

```js
// JS
require('JPObject').request(block("NSString *, BOOL", function(ctn, succ) {
  if (succ) log(ctn)  //output: I'm content
}))
```

Types of parameters in block are represented as string and separated by comma. You can use `id` to represent NSObject like `NSString *` and `NSArray *` while you should use `NSBlock *` to represent a block object.

Blocks given by OC will be converted to JS functions automatically which means you can call it directly(For detailed reason, take a look at [issue #155]():

```objc
// Obj-C
@implementation JPObject
typedef void (^JSBlock)(NSDictionary *dict);
+ (JSBlock)genBlock
{
  NSString *ctn = @"JSPatch";
  JSBlock block = ^(NSDictionary *dict) {
    NSLog(@"I'm %@, version: %@", ctn, dict[@"v"])
  };
  return block;
}
+ (void)execBlock:(JSBlock)blk
{
}
@end
```

```js
// JS
var blk = require('JPObject').genBlock();
blk({v: "0.0.1"});  //output: I'm JSPatch, version: 0.0.1
```

If this block will be passed back to OC, you need to use `block()` to wrap it again since the block is a normal JS function now:

```js
// JS
var blk = require('JPObject').genBlock();
blk({v: "0.0.1"});  //output: I'm JSPatch, version: 0.0.1
require('JPObject').execBlock(block("id", blk));
```

In conclusion: JS doesn't have a block type and blocks in OC will be converted to JS function which means you have to use `block()` to wrap it when you are going to pass a JS function to OC.

<h3 id="6.2">Use self in block</h3>

You can't use `self` in block, instead, you have to use a temp variable to store self outside block:

```js
defineClass("JPViewController", {
  viewDidLoad: function() {
    var slf = self;
    require("JPTestObject").callBlock(block(function(){
      //`self` is not available here, use `slf` instead.
      slf.doSomething();
    });
  }
}
```

<h3 id="6.3">Limitation</h3>

You will get two limitations when pass blocks from JS to OC:

1. The block has at most 6 parameters. You can modify the source code to support more parameters.
2. Type of parameters in block can't be double.

Besides, if a block is wrapped in JS and passed to OC, you can't use it in JS when it is given back:

```objc
- (void)callBlock:(void(^)(NSString *str))block {
}
```
```js
defineClass('JPTestObject', {
    run: function() {
        self.callBlock(block('NSString*', function(str) {
            console.log(str);
        }));
    },
    callBlock: function(blk) {
        // The blk was defined in run method and passed to OC, you can't use it when given back
        blk("test block");   
    }
});
```

<h2 id="7">7. __weak / __strong</h2>

You can declare a weak variable in JS by calling `__weak()` method, so that you can break the retain cycle.

For example, to avoid the retain cycle, our code in OC may look like this:

```objc
- (void)test {
    __weak id weakSelf = self;
    [self setCompleteBlock:^(){
        [weakSelf blabla];
    }]
}
```

The corresponding syntax in JS is shown below:

```js
var weakSelf = __weak(self)
self.setCompleteBlock(block(function(){
    weakSelf.blabla();
}))
```

You can call `__strong()` method if  you want to use a strong variable instead of weak: 

```js
var weakSelf = __weak(self)
self.setCompleteBlock(block(function(){
    var strongSelf = __strong(weakSelf)
    strongSelf.blabla();
}))
```

<h2 id="8">8.GCD</h2>

The following method can be used to call GCD funcions: `dispatch_after()`，`dispatch_async_main()`，`dispatch_sync_main()`，`dispatch_async_global_queue()`.

```objc
// Obj-C
dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(1.0 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
  // do something
});

dispatch_async(dispatch_get_main_queue(), ^{
  // do something
});
```

```js
// JS
dispatch_after(1.0, function(){
  // do something
})
dispatch_async_main(function(){
  // do something
})
dispatch_sync_main(function(){
  // do something
})
dispatch_async_global_queue(function(){
  // do something
})
```

<h2 id="9">Pass parameter of type id*</h2>

If you want to pass a parameter of type `id *`, for example, `NSError **` parameter of the following method  in `NSURLConnection`:

```objc
+ (NSData *)sendSynchronousRequest:(NSURLRequest *)request returningResponse:(NSURLResponse **)response error:(NSError **)error;
```

Here, the parameter is a pointer to a NSObject. If you point it to a new object inside the method, the caller can get the object you pointed to after calling the method. To handle this kind of parameter, you have to include [JSMemory extension](https://github.com/bang590/JSPatch/wiki/JPMemory-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3), and follow the guides below:

1. Call `malloc(sizeof(id))` to create  a new pointer
2. Pass the pointer into method as a parameter
3. Call `pval()` to get the new object after calling the method
4. Call `releaseTmpObj()` to release this object after using it.
5. Call `free()` to release the pointer

For an example:

```objc
//OC
- (void)testPointer:(NSError **)error {
    NSError *err = [[NSError alloc]initWithDomain:@"com.jspatch" code:42 userInfo:nil];
    *error = err;
}
```

```js
//JS
//malloc() pval() free() is provided by JPMemory extension
require('JPEngine').addExtensions(['JPMemory'])

var pError = malloc(sizeof("id"))
self.testPointer(pError)
var error = pval(pError)
if (!error) {
    console.log("success")
} else {
    console.log(error)
}
releaseTmpObj(pError)
free(pError)
```

On the other hand，if you want to replace `-testPointer:` method in JS and make the pointer parameter refer to a new `NSError` object, your code would be like this:

```js
defineClass('JPClassName', {
    testPointer: function(error){
        var  tmp = require('NSError').errorWithDomain_code_userInfo("test", 1, null);
        var newErrorPointer = getPointer(tmp)
        memcpy(error, newErrorPointer, sizeof('id'))
    }
);
```

<h2 id="10">Constant、Enum、Macros、Global variable</h2>

<h3 id="10.1">Constant/Enum</h3>

Constant and enum in OC can't be used in JS, you have to use the real value instead:

```objc
//OC
[btn addTarget:self action:@selector(handleBtn) forControlEvents:UIControlEventTouchUpInside];
```

```js
//UIControlEventTouchUpInside的值是1<<6
btn.addTarget_action_forControlEvents(self, "handleBtn", 1<<6);
```

You can define a global variable with the same name as well:

```js
//js
var UIControlEventTouchUpInside  = 1 << 6;
btn.addTarget_action_forControlEvents(self, "handleBtn", UIControlEventTouchUpInside);
```

Values of some constant strings are unknown until you print them out:

```objc
//OC
[[NSAttributedString alloc].initWithString:@"str" attributes:@{NSForegroundColorAttributeName: [UIColor redColor]];
```

The `NSForegroundColorAttributeName` in the code above is a static constant value whose value is unknown from the source code. So you can print its value out with `NSLog` can use this value in JS:

```objc
//OC
NSLog(@"%@", NSForegroundColorAttributeName) //output 'NSColor'
```

```js
NSAttributedString.alloc().initWithString_attributes("无效啊", {'NSColor': UIColor.redColor()});
```

<h3 id="10.2">Macros</h3>

Macros in OC can't be used in JS either. You can use the real value if the macro defines a constant value, or you can unwrap the function defined by macro:

```objc
#define TABBAR_HEIGHT 40
#define SCREEN_WIDTH [[UIScreen mainScreen] bounds].size.height
[view setWidth:SCREEN_WIDTH height:TABBAR_HEIGHT];
```

```js
//JS
view.setWidth_height(UIScreen.mainScreen().bounds().height, 40);
```

If the default value of macro is unknown and may be different in different system, you can define a method to return it and add an extension:

```objc
@implementation JPMacroSupport
+ (void)main:(JSContext *)context
{
  context[@"CGFLOAT_MIN"] = ^CGFloat() {
    return CGFLOAT_MIN;
  }
}
@end
```

```js
require('JPEngine').addExtensions(['JPMacroSupport'])
var floatMin = CGFLOAT_MIN();
```

<h3 id="10.3">Global variable</h3>

Global static variable defined inside the class is not accessible in JS, you have to declare a class method or instance method to return it:

```objc
static NSString *name;
@implementation JPTestObject
+ (NSString *)name {
  return name;
}
@end
```

```js
var name = JPTestObject.name() //拿到全局变量值
```

<h2 id="11">11.Swift</h2>

When overriding swift class, you should use `projectName.originalClass` instead of the class name. For example, your code will look like this if you are going to override a swift class called ViewController:

```js
defineClass('demo.ViewController', {})
```

It is the same when using an existed swift class:

```js
require('demo.ViewController')
```

Here are some notes you should pay attention to:

1. You can only use those swift classes who inherit from `NSObject`
2. For those swift classes who inherit from `NSObject`, you can only call methods inherited from superclass or swift method with `dynamic ` keyword.
3. If the type of parameters only exists in swift(such as Character or Tuple), you can't call it in JS
4. It is the same to add new class in swift project as in OC project.

You can read [this article](https://mp.weixin.qq.com/s?__biz=MzA3ODg4MDk0Ng==&mid=403153173&idx=1&sn=c631f95b28a0eb4b842a9494e43a30e5&scene=1&srcid=0411nXUTkQ6iwljBxNeAy5jg&key=b28b03434249256b60dcb9aea88dce40e7a1ee0e66963b948073d936b9786aa8046c2a3ba77f72f6cd452d879551fca7&ascene=0&uin=MTIwODIw&devicetype=iMac+MacBookPro12%2C1+OSX+OSX+10.10.5+build(14F1713)&version=11020201&pass_ticket=pKQWNzQ2V2dg3tSKmDrWNBPOSe7PPshsFTP6OHAGVys%3D) for more details

<h2 id="12">12.Link dynamic library</h2>

If a dynamic framework exist in iOS system but is not loaded in app, you can load it with the code below. Let's try to load `SafariServices.framework` and take it as an example:

```js
var bundle = NSBundle.bundleWithPath("/System/Library/Frameworks/SafariServices.framework");
bundle.load();
```

You can use `SafariServices.framework` after loading it.

<h2 id="13">13.Debug</h2>

You can call `console.log()` to print an object to the console of Xcode, just  works like `NSLog()`.

You can put any parameter into `console.log()` except string concatenation with a placeholder: `NSLog(@"num:%f", 1.0)`:

```js
var view = UIView.alloc().init();
var str = "test";
var num = 1;
console.log(view, str, num)
console.log(str + num);   //You should do the string concatenation in JS
```

You can also use the debug tools of Safari to set a breakpoint for easier debugging. For more details, please read [Use breakpoint to debug JS](https://github.com/bang590/JSPatch/wiki/JS-%E6%96%AD%E7%82%B9%E8%B0%83%E8%AF%95)