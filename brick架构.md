## brick的组织和结构
brick使用[fis](https://github.com/fex-team/fis)作为项目构建工具，```__inline```是fis中嵌入代码的语法。

[代码组织和结构](https://github.com/Julienedies/brick/blob/master/brick.mobile.js)

brick的核心非常小，以下5个文件实现brick的核心功能，对js代码进行类型划分，设定基本的执行流程。
* [config](https://github.com/Julienedies/brick/blob/master/src/config.js), 定义brick的各种配置；
* [controllers](https://github.com/Julienedies/brick/blob/master/src/controllers.js), 管理控制器factory及scope对象；
* [directives](https://github.com/Julienedies/brick/blob/master/src/directives.js), 管理指令factory；
* [services](https://github.com/Julienedies/brick/blob/master/src/services.js), 管理服务factory；
* [init](https://github.com/Julienedies/brick/blob/master/src/init.js), 设定对外接口；
