##API

`defineClass(classDeclaration, instanceMethods, classMethods)`

@param `classDeclaration`: class name, super classname and protocols  
@param `instanceMethods`: instance methods you want to override or add  
@param `classMethods`: class methods you want to override or add  

## Replace Existing Method

1.Use `_` to separate multiple params:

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

2.Use `__` to represent `_` in the Objective-C method name:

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

3.Call original method by adding prefix `ORIG` to the method name.

```objc
// OC
@implementation JPTableViewController
- (void) viewDidLoad {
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

## Super / Property / Member variables

1.Use `self.super()` to call super methods.

```js
// JS
defineClass("JPTableViewController", {
  viewDidLoad: function() {
     self.super().viewDidLoad();
  }
})
```

2.Call methods to get / set existing property 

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
     var data = self.data()     //get property value
     self.setData(data.toJS().push("JSPatch"))     //set property value
  },
})
```

3.Use `getProp()` and `setProp_forKey()` to get / set new property

```objc
// OC
@interface JPTableViewController
@end
@implementation JPTableViewController
@end
```
```js
// JS
defineClass("JPTableViewController", {
  init: function() {
     self = self.super().init()
     self.setProp_forKey("JSPatch", "data")     //add new property (id data)
     return self;
  }
  viewDidLoad: function() {
     var data = self.getProp("data")     //get the new property value
  },
})
```

4.Use `valueForKey()` and `setValue_forKey()` to get / set member variables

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

## Add New Methods

You can add new methods to the existing Class, if you want to call the new method in Objective-C, all the params type is `id`.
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

## Protocol

You can make class conforms to protocols:

```js
defineClass("JPViewController: UIViewController<UIScrollViewDelegate, UITextViewDelegate>", {
  
})
```

If you want to add method that defined in protocol and params or return types is not `id`, you must conforms to the protocol.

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