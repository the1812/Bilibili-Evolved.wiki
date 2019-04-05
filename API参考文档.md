Bilibili Evolved 的 API 分为 `外部API` 和 `内部API`, 有着不同的调用方式.

# 外部API
Bilibili Evolved 载入后, 会在浏览器里设定`window.bilibiliEvolved`对象, 其中包含了脚本的外部API.

以下的内容均为`window.bilibiliEvolved`的属性.

## `addons`
附加功能的开放接口, 参见[附加新功能](附加新功能).

## `SpinQuery`
封装等待相关的静态方法. 总共等待15秒, 15秒到后仍未满足等待条件, 则返回null.
### `SpinQuery.condition(query, condition)`
返回一个`Promise`, 等待某一条件达成后再执行代码, 通常用于等待页面中延迟加载的元素出现.

`query`为返回一个值的函数, 这个值用于后面的`condition`做条件判断.

`condition`也是一个函数, 接受一个参数, 参数是`query`的执行结果, 返回布尔值表示条件是否达成.
#### 示例
```JavaScript
// 等待文档中出现匹配button.someClass选择器的元素
const button = await SpinQuery.condition(() => document.querySelector("button.someClass"), it => it !== null);
```
### `SpinQuery.select(query)`
相当于`SpinQuery.condition(query, it => it !== null && it !== undefined)`. 等待某一元素不为`null`或`undefined`.

上面的示例就可以简化为:
```JavaScript
// 等待文档中出现匹配button.someClass选择器的元素
const button = await SpinQuery.select(() => document.querySelector("button.someClass"));
```
由于`document.querySelector`经常在这里使用, 所以还可以有一种特殊写法:
```JavaScript
const button = await SpinQuery.select("button.someClass");
```

### `SpinQuery.any(query)`
相当于`SpinQuery.condition(query, it => it.length > 0)`, 通常配合jQuery`$`查询使用.
```JavaScript
// 等待文档中出现匹配button.someClass选择器的元素
const $button = await SpinQuery.any(() => $("button.someClass"));
```
### `SpinQuery.count(query)`
相当于`SpinQuery.condition(query, it => it.length === count)`, 用于精确选择指定个数的元素.
```JavaScript
// 等待文档中出现6个匹配.someClass选择器的元素
const nodeList = await SpinQuery.count(() => document.querySelectorAll(".someClass"), 6);
```
### `SpinQuery.unsafeJquery()`
相当于`SpinQuery.condition(() => unsafeWindow.$, jquery => jquery !== undefined)`, 用于等待宿主页面的jQuery载入完成.
> 等待完成后请使用`unsafeWindow.$`访问宿主页面的jQuery, 因为此方法的返回值不保证与`unsafeWindow.$`全等.
```JavaScript
await SpinQuery.unsafeJquery();
unsafeWindow.$(...); // OK

const unsafe$ = await SpinQuery.unsafeJquery();
unsafe$(...); // May cause bugs
```

## `Observer`
封装`MutationObserver`相关的方法.

### `Observer.childList(selector, callback)`
监听元素的直接子元素的增删.

`selector`为选择元素的选择器, `callback`为满足监听条件时的回调函数, 返回`Observer`的实例数组, 下同.
> 为方便使用, `callback`函数在开始监听前会先调用一次, 也就是无论监听是否满足, `callback`函数至少会执行一次.
#### 示例
```JavaScript
// 对匹配.someClass选择器的元素监听直接子元素的增删
const observers = Observer.childList(".someClass", () => console.log("ok"));
// 停止监听
observers.forEach(it => it.stop());
```
### `Observer.childListSubtree(selector, callback)`
监听元素的所有子元素的增删.
### `Observer.attributes(selector, callback)`
监听元素的属性更改.
### `Observer.attributesSubtree(selector, callback)`
监听元素及其所有子元素的属性更改.
### `Observer.all(selector, callback)`
监听元素及其所有子元素的属性更改和增删.
### `Observer.videoChange(callback)`
监听视频页面的视频更改, 此方法异步执行(内部等待视频元素加载), 只需要一个`callback`参数. 

## `Toast`
在网页左下角推送消息, 需要用户已开启脚本的`显示消息`功能.

### `Toast.show(message, title, duration)`
显示普通消息(灰色边框), 参数分别为消息内容, 标题和持续时间. 如果省略持续时间, 则持续时间为无限, 下同.

消息内容允许内嵌HTML元素, 其中`<span></span>`和`<a class="link"></a>`会包上一层半透明背景.
### `Toast.info(message, title, duration)`
显示提示消息(蓝色边框).

### `Toast.success(message, title, duration)`
显示成功消息(绿色边框).

### `Toast.error(message, title, duration)`
显示错误消息(红色边框).

.

.

.

咕咕咕