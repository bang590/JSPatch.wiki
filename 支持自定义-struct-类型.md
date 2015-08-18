##API
使用 `JPEngine` 的 `+defineStruct:` 接口，可以让 JS 支持新的 struct 类型：
```
@interface JPEngine : NSObject
/*
@param defineDict = @{
  @"name": @"",   //struct 名
  @"types": @"",  //struct 各字段类型
  @"keys": @[@"", ...]  //struct 各字段名
}
*/
+ (void)defineStruct:(NSDictionary *)defineDict;
...
@end
```

###types

types 字段表示 struct 各字段的类型，每种类型都由一个字母代替，字母含义如下：
```
'c': char 
'C': unsigned char 
's': short 
'S': unsigned short 
'i': int 
'I': unsigned int 
'l': long 
'L': unsigned long 
'q': long long 
'Q': unsigned long long 
'f': float 
'F': CGFloat 
'N': NSInteger 
'U': NSUInteger 
'd': double 
'B': BOOL 
```

这里 struct 有多少个字段，types 就有多少个字母，types 的字母顺序必须按 struct 定义的顺序写，举例：

```
struct JPDemoStruct {
  CGFloat a;
  long b;
  double c;
  BOOL d;
}
```

`JPDemoStruct` 对应的 type 就是 `@"FldB"`。

###keys

keys 数组表示 struct 各个字段在 JS 中使用的名字，其顺序必须与 struct 字段顺序一致，拿上述 `JPDemoStruct` 举例，它对应的 keys 数组应该是：`@[@"a", @"b", @"c", @"d"]`.


##完整例子

OC 里有 `JPDemoStruct` 这个 struct 类型：

```objc
struct JPDemoStruct {
  CGFloat a;
  long b;
  double c;
  BOOL d;
}
```

想能在 JS 上使用，需要事先调用定义：

```objc
[JPEngine defineStruct:@{
  @"name": @"JPDemoStruct",
  @"types": @"FldB",
  @"keys": @[@"a", @"b", @"c", @"d"]
}]
```

接着就可以在 JS 里使用了：

```objc
//OC
@implementation JPObject
+ (void)passStruct:(JPDemoStruct)s;
+ (JPDemoStruct)returnStruct;
@end
```
```js
//JS
require('JPObject').passStruct({a:1, b:2, c:4.2, d:1})
var s = require('JPObject').returnStruct();
```


##动态定义

我们也可以在 JS 里动态定义 struct 类型：

```js
require('JPEngine').defineStruct({
  "name": "JPDemoStruct",
  "types": "FldB",
  "keys": ["a", "b", "c", "d"]
})
```

也可以在 JS 里用简化的接口 `defineStruct(name, type, keys)` 进行定义：

```js
defineStruct("JPDemoStruct", "FldB", ["a", "b", "c", "d"])
defineStruct("CGAffineTransform", "ffffff", ["a", "b", "c", "d","tx","ty"])
```


