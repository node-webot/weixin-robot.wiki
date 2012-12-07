## 建立项目：
首先你需要[微信公众平台](http://mp.weixin.qq.com/cgi-bin/indexpage?t=wxm-index&lang=zh_CN)帐号，
并稍微熟悉一下他们的[开放信息接口](http://mp.weixin.qq.com/cgi-bin/callbackprofile?t=wxm-callbackapi&type=info&lang=zh_CN)。

开始开发前，确认你已成功安装 [nodejs](http://nodejs.org/) 和 npm ，
新建一个项目目录，使用 `npm init` 新建一个 `package.json`。

修改 `package.json` ，添加必要的依赖：
```javascript
{
  "name": "weixin-event",
  "version": "0.0.1",
  "description": "破烂微信机器人",
  "private": true,
  "contributors": [
    "ktmud <jyyjcc@gmail.com> (http://ktmud.com)"
  ],
  "dependencies": {
    "express": ">= 3.0.0beta2",
    "weixin-robot": ">= 0.0.4",
  },
  "engines": {
    "node" : ">=0.6.0",
    "npm" : ">=1.1.6"
  }
}
```

## 使用 express 搭建服务器

新建主程序文件 `app.js` ，以及 router 配置 `routes.js` 和 waiter 配置 `waits.js`：

### app.js
```javascript
var express = require('express');
var log = debug('weixin');

var webot = require('weixin-robot');

// 这里 require 的即是新建的 routes.js 和 waits.js
var routes = require('./routes');
var waits = require('./waits')

var robot = webot.robot(routes, waits);

// 用 express 新建一个 Web 服务器
var app = express();
// 方便用 nginx 做代理
app.enable('trust proxy');

// 用于校验微信服务器请求签名的方法
var checkSig = webot.checkSig(conf.weixin);

app.get('/', checkSig);
app.post('/', checkSig, webot.bodyParser(), function(req, res, next) {
  // wx_data 是经过 webot.bodyParser() 处理过的微信请求信息
  var info = req.wx_data;

  // 微信服务器只接受 xml 返回
  res.type('xml');

  function end() {
    // webot.makeMessage 方法是根据请求过来的 wx_data 和你附加的回复，
    // （现在只有 info.items 和 info.reply 有用）
    // 构造返回给服务器的回复消息（一段 xml ）
    res.send(webot.makeMessage(info));
  }

  if (!info) {
    info.reply = '不太懂你在说什么哦';
    return end();
  }

  // robot.reply 负责按照预先定义的规则跑 waiter 和 router
  robot.reply(info, function(err, ret) {
    if (err || !ret) {
      info.reply = ret || '我现在有点累，不知道怎么回答你';
    } else if (ret instanceof Array) {
      // 返回内容如果是数组，附加给 info.items ，以发送图文消息
      info.items = ret;
    } else if (typeof ret == 'string') {
      info.reply = ret;
    } else {
      // 返回的内容既不是 String 也不是 Array ，是有点难以让人接受的
      info.reply = '不好意思哈，服务器出了点错';
    }
    end();
  });
});

// 微信目前的开放信息接口只允许 80 端口，如果你的 80 端口被占用
// 可以考虑用 nginx 做一层代理
app.listen(80);
```

### routes.js
```
var weixin = require('weixin-robot');
// 新建一个 robot
var router = weixin.router();
var geo2loc = weixin.geo2loc;

// 扫描指定目录内的指定对话配置文件
// 对于 js 文件，请直接返回对话 Array
// 对于文本文件，用空行分隔多个对话回复
// 具体写法参考 `[examples/dialogs](https://github.com/ktmud/weixin-robot/tree/master/examples/dialogs)` 目录下的 .txt 文件
var dialogs = weixin.dialogs({
  dir: __dirname + '/' + 'dialogs',
  files: ['basic', 'greetings.js', 'gags']
});
// 生成的dialogs 就是一个Array
// 类似于：
// [
//   ['你好', '你也好'],
//   [/我叫(.*)/, '你好，\1']
// ]

router.dialog(dialogs);

// 'location' 是保留字，用作用户发送位置的情况
router.set('location', function(info, next) {
  // 已经提供了geo转地址的工具，使用的是高德地图的API
  geo2loc(info.param, function(loc_info) {
    if (!loc_info) return '我不知道你在什么地方。';
    return '你正在' + loc_info['addr'];
  });
});

// 为每个route命名，暂时只是为了好看
router.set('say_hi', {
  'pattern': /^Hi/i,
  // 指定如何回复
  'handler': function(info, next) {
    // 如果给传入的 request info 标记 ended，
    // 则不会进去下一个route（如果有的话）
    info.ended = true;
    next(null, '你也好哈');
  }
});

var reg_search_cmd = /^(搜索|search)\s*(.+)/i
router.set('search', {
  // 匹配消息的方法，可以是正则，也可以是 function
  'pattern': function(info) {
    return reg_search_cmd.test(info.text);
  },
  // 如何分析文本参数
  'parser': function(info) {
    // 匹配到的关键词
    info.q = info.text.match(reg_search_cmd)[2];
  },
  // parser 也是可以异步的，error 可以忽略，
  //'parser': function(info, next) {
  //  SomeQueryToDatabase(function(err, ret) {
  //    // err 可直接忽略，如果确已出错，
  //    // 可以指定:
  //    //  info.ended = true;
  //    //  info.err = '获取数据出错..';
  //    info._data = ret;
  //    return next(info);
  //  });
  //},
  'handler': function(info, next) {
    // 从某个地方搜索到数据...
    do_search({ q: info.q }, next);
  }
});

// 怎么搜索，自己实现吧...
function do_search(param, next) {
  // code...
  var ret = [{
    pic: 'http://img.xxx....',
    url: 'http://....',
    title: '这个搜索结果是这样的'
    desc: '哈哈哈哈哈....'
  }];
  // ret 会直接作为
  // robot.reply() 的返回值
  next(null, ret);
}

module.exports = router;
```


### waits.js
待续