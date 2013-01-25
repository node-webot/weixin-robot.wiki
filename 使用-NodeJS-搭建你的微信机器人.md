你可以把该程序运行在任何支持 NodeJS 的云平台，或者你自己的 VPS 上。

首先你需要理解几个概念：

1. [NodeJS](http://nodejs.org/) -使用v8引擎的服务器端 JavaScript
2. [npm](https://npmjs.org/) - nodejs 的包管理工具

## 有关 npm 的要点：

1. **package.json** - 位于项目根目录对的包配置文件。

下面以 AppFog 为例：

首先参考一下其自身的文档： [https://docs.appfog.com/languages/node](https://docs.appfog.com/languages/node)

重点关注一下 [Deloyment](https://docs.appfog.com/languages/node#node-deployment) 这段。可以看到，我们通过在 package.json 里面定义 `npm start` 要执行的命令（start script），即可启动命令。

webot 的 start script 写的是 `node examples/app.js` ，即执行 examples 里面 app.js 这个启动脚本。我们并不推荐你用这种做法，你应该总是自己新建一个自己项目目录，然后把 `weixin-robot` 作为一个 npm module 。