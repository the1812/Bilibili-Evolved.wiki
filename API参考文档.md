Bilibili Evolved 的 API 分为 `外部API` 和 `内部API`, 有着不同的调用方式.

# 外部API
Bilibili Evolved 载入后, 会在浏览器里设定`window.bilibiliEvolved`对象, 其中包含了脚本的外部API.

以下的内容均为`window.bilibiliEvolved`的属性.

## `addons`
附加功能的开放接口, 参见[附加新功能](附加新功能).

## `SpinQuery`
封装等待相关的静态方法. 总共等待15秒, 15秒到后仍未满足等待条件, 则返回`null`. (如果页面挂在后台, 虽然会运行但不计入15秒限时中)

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
由于`document.querySelector`经常在这里使用, 所以还可以有一种特殊的简化写法, 即当传入字符串时, `SpinQuery`会自动将其作为`document.querySelector`的参数:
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
> 为方便使用, `callback`函数在开始监听前会先调用一次, records参数是1个空数组, 也就是无论监听是否满足, `callback`函数至少会执行一次.
#### 示例
```JavaScript
// 对匹配.someClass选择器的元素监听直接子元素的增删
const observer1 = Observer.childList('.someClass', () => console.log('ok'))
// 对已有的元素(Element)监听直接子元素的增删
const someElement = document.querySelector('.someClass')
const observer2 = Observer.childList(someElement, () => console.log('ok'))
// 停止监听
observer1.stop()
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

## `Ajax`
封装一些常用的AJAX请求方法.

### `Ajax.getText(url)`
从`url`下载文本, 返回相应的`Promise`. (下面都是返回`Promise`)
```JavaScript
const text = await Ajax.getText("https://23333.com");
```

### `Ajax.getTextWithCredentials(url)`
也是下载文本, 但下载时还会附带用户信息, 用于需要验证用户身份的请求, 如获取视频下载链接时服务器就会需要确定用户信息来返回对应的清晰度.

下面带有`WithCredentials`的方法含义与此相同.

### `Ajax.postText(url, body)/Ajax.postTextWithCredentials(url, body)`
向`url`发送POST请求, POST的内容由`body`指定(会直接传入`XMLHttpRequest.send()`方法中).

### 更换GET请求时的返回类型
上述两个GET方法返回的都是字符串, 如果需要`Blob`或`JSON对象`, 可以把方法里的`Text`换成`Blob`或`Json`, 如:
```JavaScript
const json = await Ajax.getJson("https://23333.com");
```

### `Ajax.addEventListener(type, handler)/Ajax.removeEventListener(type, handler)`
添加或移除对AJAX请求事件的监听, `type`的取值有: (不区分大小写)
- beforeOpen/afterOpen
- beforeOnReadyStateChange/afterOnReadyStateChange
- beforeOnLoad/afterOnLoad
- beforeSend/afterSend
对应的均为`XMLHttpRequest`的相应事件, `before/after`前缀表示在此之前或之后触发事件.

`handler`参数为事件回调, 函数内`this`将设为对应的`XMLHttpRequest`对象, 参数与原事件的参数相同.

示例:
```JavaScript
// 在`XMLHttpRequest`进行`open`之前记录请求URL
Ajax.addEventListener("beforeOpen", (callback, url) => console.log("请求URL:" + url));
```

## `DoubleClickEvent`
处理双击事件, 两次点击的时间间隔小于0.2秒即视为双击.

构造函数接受两个参数, 第一个为双击发生时的事件回调, 第二个(可选)为单击发生时的事件回调.

示例:
```JavaScript
const doubleClick = new DoubleClickEvent(() => {console.log("双击")}, () => {console.log("单击")});
const element = document.querySelector(".xxx");
doubleClick.bind(element); // 开始在element元素上监听双击事件
doubleClick.unbind(element); // 取消监听
```

## `addSettingsListener(key, callback)`
添加对脚本设置更改的监听.

`key`为设置的标识符, 可在`client/settings.js`里的`settings`对象里找到所有可用的标识符.
`callback`为监听回调, 参数依次为新值和旧值.

可以用`removeSettingsListener(key, callback)`取消监听.

示例:
```JavaScript
addSettingsListener("useDarkStyle", value => console.log("夜间模式设定已更改为" + value));
```

## `logError(error)`
向控制台输出错误信息, 并在页面也弹出错误消息提示(如果用户没有禁用`显示消息`的话). 如果`error`是一个`Error`对象, 则还会输出它的堆栈.

## `raiseEvent(element, eventName)`
在某一元素上触发事件:
```JavaScript
raiseEvent(document.querySelector(".xxx"), "change"); // 触发change事件
```

## `loadLazyPanel(selector)`
加载一个延迟载入的面板(指需要鼠标首次经过某个地方才会加载面板), 此方法会触发`mouseover`和`mouseout`事件迫使面板完成加载.
返回`Promise`, 在面板加载后完成.
`selector`为选择器, 会对选择到的元素触发上述两个事件.

例如播放器里的弹幕设置面板就属于这样的面板, 需要对里面的东西进行操作之前得用这个方法把面板加载好.
```JavaScript
await loadLazyPanel(".bilibili-player-video-danmaku-setting");
```

## `fixed(number, precision = 1)`
对小数四舍五入, `number`为要操作的数字, `precision`为保留几位小数, 默认为1.

注意返回的是字符串不是数字类型.

## `isEmbeddedPlayer()`
判断当前页面是不是嵌入的播放器.

## `isIframe()`
判断当前页面是不是作为`<iframe>`嵌入的.

## `theWorld(waitTime)`
在一定时间后~~停止页面的时间流动~~进入调试模式(`debugger`语句).

`waitTime`为要等待的时间(毫秒), 默认值为0.

## `monkeyInfo`
脚本管理器提供的`GM_info`对象.

## `monkeyApis`
脚本管理器提供的API.

## `settings`
脚本的设置对象, 对上面的一级属性赋值可以改变设置.
```JavaScript
settings.useDarkStyle = true; // 启用夜间模式
```

# 内部API
内部API是脚本功能模块在内部互相调用时用到的一些API, 它们与特定的模块相关联.

例如ASS弹幕转换器属于`danmakuConverter`模块, 要使用里面的`DanmakuConverter`类, 需要执行:
```JavaScript
const { DanmakuConverter } = await bilibiliEvolved.resources.importAsync("danmakuConverter");
```
> 所有的模块名称可以在`client/resource-manifest.js`中浏览

以下是含有内部API的模块:

## debounce
函数防抖, 原地址为 [https://github.com/component/debounce/](https://github.com/component/debounce/)

示例:
```JavaScript
const { debounce } = await bilibiliEvolved.resources.importAsync("debounce");
const func = () => console.log("hello world");
const range = document.querySelector("input.range");
range.addEventListener("change", debounce(func, 300)); // 在300ms的期间内只执行一次func
```

## downloadAudio
导出了音频下载器`AudioDownloader`.

示例: (导入基本都是这个格式, 下面除了特殊情况就不写了, 直接写用法)
```JavaScript
const { AudioDownloader } = await bilibiliEvolved.resources.importAsync("downloadAudio");
const downloader = new AudioDownloader();
// 设置进度更新回调
downloader.progress = progress => text.innerHTML = `${Math.round(progress)}%`;
// 从网址拿到音频的ID
downloader.sid = document.URL.match(/bilibili\.com\/audio\/au([\d]+)/)[1];
// 下载得到Blob对象
const blob = await downloader.download();
```

## medalHelper
直播间勋章和头衔操作.
导出了3个类:
- `Badge`: 勋章/头衔的基类 (貌似用不着这个)
- `Medal`: 勋章
- `Title`: 头衔
```JavaScript
// 获取勋章列表
const medals = await Medal.getList();
// 佩戴第一个勋章
const [medal] = medals;
let result = await medal.activate(); // 返回值为true表示成功, false表示失败
// 卸下这个勋章
result = await medal.deactivate();
// Title的用法跟Medal一样的
```

## danmakuConverter
弹幕转换器, 导出了`DanmakuConverter`类.

```JavaScript
const converter = new DanmakuConverter(config); // 初始化转换器, config为转换设置, 下述
const assDocument = converter.convertToAssDocument(xml); // 转换为ass文档, 假设XML弹幕内容在xml变量里了
const ass = assDocument.generateAss(); // 生成ass文本
```

DanmakuConverter 需要接收一个配置对象, 有以下属性:
- `title`: 视频标题
- `font`: 弹幕字体
- `alpha`: 弹幕透明度(0~1)
- `duration`: 弹幕持续时间, 是一个函数, 参数为弹幕信息, 可以根据不同类型的弹幕使用不同的持续时间. 例如`duration: danmaku => if (danmaku.type === 4 || danmaku.type === 5){ return 4; } else { return 6; }`, 顶端底端弹幕4秒时间, 其他6秒. `danmaku.type`对应值可以在`video/danmaku-converter/danmaku-converter.md`里找到.
- `blockTypes`: 数组, 指定要屏蔽的弹幕类型, 例如`[7, 8]`屏蔽高级弹幕.
- `resolution`: 视频的分辨率, 例如`{ x: 1920, y: 1080 }`.
- `bold`: 是否使用粗体
- `bottomMarginPercent`: 滚动弹幕在下方预留的空间, 这部分空间将禁止滚动弹幕出现, 可以防止挡住字幕之类的. 单位是百分比, 例如`0.15`预留15%的空间.

## title
导出了`getFriendlyTitle`函数, 能够获取标题.

```JavaScript
const title = getFriendlyTitle(); // 得到当前视频/直播间/番剧的标题
const title2 = getFriendlyTitle(false); // 传入false来表示不需要带上分P的标题
```

## videoInfo
导出了3个类: `VideoInfo`, `BangumiInfo`, `DanmakuInfo`, 分别用来查询视频, 番剧, 弹幕的信息.

### `VideoInfo`
根据av号查询视频信息.
```JavaScript
const info = new VideoInfo(107); // 构造器需要传入av号
await info.fetchInfo(); // 查询信息
```
查询完后, 对象会有以下属性可供查阅:
- cid: 视频的cid, 下载视频或者弹幕的时候都有用
- pageCount: 分P数
- coverUrl: 封面的链接
- tagId: 视频的分类ID
- tagName: 分类名称
- title: 标题
- description: 描述
- up: 视频的UP主信息, 是一个对象:
  - uid: 用户ID
  - name: 名称
  - faceUrl: 头像链接
- pages: 视频的分P信息, 是一个数组, 其中每一项都是一个对象:
  - cid: 当前P的cid
  - title: 标题
  - pageNumber: 第几P

### `DanmakuInfo`
根据cid查询弹幕信息.
```JavaScript
const info = new DanmakuInfo(233333); // 构造器需要传入cid
await info.fetchInfo(); // 查询弹幕
```
查询完后, 对象会有以下属性可供查阅:
- rawXML: 弹幕的原始XML文本
- xml: 弹幕XML根元素对应的document对象
- danmakus: 弹幕对象数组, 其中每一项的结构为:
  - text: 弹幕内容
  - p: 弹幕的原始属性

另外, 调用`VideoInfo`的`fetchDanmaku`方法可以直接下载那个视频的弹幕:
```JavaScript
await videoInfo.fetchDanmaku();
// 下载后danmaku属性就是一个DanmakuInfo对象
console.log(videoInfo.danmaku.rawXML);
```

### `BangumiInfo`
根据ep号查询番剧信息.
```JavaScript
const info = new BangumiInfo(233333); // 构造器需要传入ep号
await info.fetchInfo(); // 查询番剧信息
```
查询完后, 对象会有以下属性可供查阅:
- title: 番剧标题
- cover: 番剧封面链接
- squareCover: 方形封面的链接
- aid: 第一集的av号
- cid: 第一集的cid
- videos: 每集信息的数组, 其中每一项的结构为:
  - title: 标题
  - aid: av号
  - cid: cid
  - info: 那集对应的`VideoInfo`对象, 会自动调用`fetchInfo`查询好信息c