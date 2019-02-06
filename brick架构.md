## brick的组织和结构

[代码组织和结构](https://github.com/Julienedies/brick/blob/master/src/brick.js)

brick的核心非常小，以下5个文件实现brick的核心功能，对js代码进行类型划分，设定基本的执行流程。
* [config](https://github.com/Julienedies/brick/blob/master/src/core/config.js), 定义brick的各种配置；
* [controllers](https://github.com/Julienedies/brick/blob/master/src/core/controllers.js), 管理控制器factory及scope对象；
* [directives](https://github.com/Julienedies/brick/blob/master/src/core/directives.js), 管理指令factory；
* [services](https://github.com/Julienedies/brick/blob/master/src/core/services.js), 管理服务factory；
* [export](https://github.com/Julienedies/brick/blob/master/src/core/export.js), 设定对外接口；
