# API for `weixin-robot`

```javascript
var webot = require('weixin-robot');
```
## webot

### webot.checkSig()

返回检查微信服务器签名的 middleware

### webot.bodyParser(info)

*info*: 一个微信消息体，详细格式参考 [info](#info)

根据消息体返回符合微信要求格式的 xml 文本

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

*info*: 使用 `bodyParser` 得到的微信消息体
*next(err, ret)*：回调函数的参数有两个，出错信息和返回的消息内容，可以按需根据 `ret` 的内容动态更新 `info` 

## <a id="info">info</a>