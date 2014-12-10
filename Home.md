> Welcome to the brick wiki!

#简介
brick是一个轻量级前端开发框架，主要用于提升前端页面开发效率及复杂功能页面js代码的组织性和维护性。
其设计及实现主要借鉴并且反映了angular的前端开发思想及解决方案。

其主要思想包含两点：

1. 对代码类型进行划分，隔离。
因为前端开发通常同时涉及html、css、js，通过对代码类型进行划分，以提高代码复用性及维护性。
通常分为以下几种类型的代码：
ctrl（控制器）类型代码，主要用于衔接dom操作及：
service（服务）类型代码：主要用于封装纯js操作类型代码，会比较接近于mvc里m的概念；
ddirective（指令）类型代码，通常封装操作dom的代码，譬如一个典型的标签页功能;

2. 尽量解耦js行为与css样式。
虽然已经存在众多的UI组件，但是其使用便捷性及移植性并不好。
譬如虽然jQuery提供了jQuery UI，但实际项目开发中，很少有人会直接使用jQuery UI的样式，很多时间精力花费在样式的修改上。
brick一开始就考虑到这点，通过指令的形式（自定义html属性）提供基本的js行为，用户可以随意定义模板及样式；

#相关概念
1. 控制器
控制器本质就是一个函数。作用的话比较像mvc里的c。定义一个控制器的同时，也即声明了一个作用域对象。该作用域对象在控制器factory执行时作为形参scope被注入。使用<code>brick.controllers.reg</code>方法定义并注册一个控制器。控制器的定义需要必须的两个参数，控制器id，控制器Factory function，可选的控制器配置。例如：
```javascript
brick.controllers.reg('demoCtrl',function(scope, xxx){

},{depend:['xxx']});
```
以上的代码定义了一个id为demoCtrl的控制器，可选的第三个参数定义了该控制器依赖的服务。

2. 服务(service)
服务通常是一个单例对象。用于封装提供特定的功能。例如对一个数据模型的增删改查。mvc里的v通常可以作为一个service存在。但service并不仅仅限于v。
使用<code>brick.services.add</code>方法注册service

