# API for `weixin-robot`
```javascript
var webot = require('weixin-robot');
```
## webot
### webot(options)
更新webot的配置选项

### webot.set(option_name, option_value)
按每个 option 来更新配置项

#### 目前支持的 options：

* **EMPTY_MESSAGE** {string} 回复消息（`[info](#info).reply`）和图文列表（`info.items`）均为空时，返回给用户的文字消息
* **'article props'** {object} 图文列表与 `info.items` 对象属性的对应关系

如
```javascript
// 有时候你通过后台API获取到的数据，是如下格式的内容：
var data = [{
  abstract: '这是消息摘要',
  url: 'http://www.example.com/...',
  wap_url: 'http://m.example.com/...',
  image: 'http://image.example.com/...',
}, {
  abstract: '这是消息2的摘要',
  url: 'http://www.example.com/...',
  wap_url: 'http://m.example.com/...',
  image: 'http://image.example.com/...',
}]

// 通过设置源数据与图文列表属性的对应关系，可直接将其作为图文列表传入
webot.set('article props', {
  title: function(item) {
    return '[快讯]' + item.abstract.slice(0, 20)
  },
  url: 'wap_url',
  desc: 'abstract',
  pic: 'image'
});

...

info.items = data;

...

```

### webot.checkSig()
返回检查微信服务器签名的 middleware

### webot.bodyParser(opt)
返回处理微信服务器请求的 middleware

#### opts
```javascript
 {
   keepblank: false //是否保留文本消息头尾空格
 }
```

将微信服务器转发的用户消息，生成一个 *[微信消息](#info)* 对象，附加在 req.wx_data 上

### webot.robot()
返回一个新的 Robot ，也可以通过 `new webot.robot.Robot()` 显式新建

### webot.router()
返回一个新的 Router ，也可以通过 `new webot.router.Router()` 显式新建

### webot.waiter()
返回一个新的 Waiter ，也可以通过 `new webot.waiter.Waiter()` 显式新建

### webot.makeMessage(info)
根据带有 `rebot.reply` 回复内容的消息体，生成符合微信格式要求的 xml 文本

## Robot
Robot 对象负责调度 router 和 waiter，目前只有一个方法

### robot.reply(info, next)
- **info**: 使用 `bodyParser` 得到的微信消息体
- **next(err, ret)**：回调函数的参数有两个，出错信息和返回的消息内容，可以按需根据 `ret` 的内容动态更新 `info` 

## Router
用于匹配消息回复的“路由器”

### router.set(name, options)
添加一条 route ，或者为特殊类型的消息指定处理方式

- **name**: route 的名字，暂时只是为了好看
- **options**： route 的配置

```javascript
{
  pattern: {RegExp|String|Function},
  parser: parseFunc(info, [next]),
  handler: handleFunc(info, [next])
}
```
凭直觉用吧，或者直接去看代码

### router.get(name)
获取某条 route ，暂时没什么用

### router.proceed(info, next)
尝试匹配消息，主要用在 `robot.reply` 内

### [router.waiter]
将 router 和 waiter 安排给 robot 后，可以通过 router.waiter 获得和其配对的 waiter

## waiter
waiter 可以等待用户的特定回复，所以需要在配置里指定期望回答，及如何处理不同的回答

### waiter.set(name, options)

添加一条等待操作规则

- **name**：给这个等待规则命名
- **options**：可用的选项包括：
```javascript
  pattern: {String|RegExp|Function}
  tip: {String|Function}        //返回一条等待操作的提示
  replies: {                    //replies 也可以是一个单独的 function
    'Y': {String|Function},
    'N': {String|Function},
    '回答内容': {String|Function} //不同回答可有不同回复
  }
```

### waiter.reserve(uid, act, info)

让机器人期待用户 `uid` 会为操作 `act` 做出回答。
如果 `set` 时指定的 `tip` 是一个 function ，则将 info 作为请求内容传入

### waiter.data(uid, n, [v]) 或 waiter.data(uid, [obj])

为用户 `uid` 保存一些回复时可能需要的数据，或者获取这些数据

## <span id="info">info</span>

parse 后：

```javascript
{
  type: d.MsgType, // 消息类型，可能是 text 或 location
  text: text, // 保证为 String ，且去掉了头尾空格的消息文本
  _text: d.Content, // 原始消息内容
  from: d.FromUserName, // 消息来自哪位用户（一个被混淆了的uid)
  to: d.ToUserName, // 你自己的公共帐号
}
```

在 `makeMessage` 之前 info 需包括：
```javascript
{
  ...
  reply: String, // 给用户的回复内容
  [items: Array]  // 图文消息列表，如果有 items 会优先使用 items ，reply 被忽略
  ...
}
```