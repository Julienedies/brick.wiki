##简介
brick.mobile是brick的mobile版本，核心及架构同pc端是一样的。主要是针对mobile对directives部分做了许多优化。

##注意点
*  使用[fastclick](https://github.com/ftlabs/fastclick)类库或类似类库处理移动浏览器上的点击延迟；
默认brick里大部分的交互都是通过click事件触发的。可以通过```brick.set('event.action', 'tap');```修改默认触发事件。
*  自定义组件，[https://github.com/Julienedies/brick/blob/master/brick.mobile.js](https://github.com/Julienedies/brick/blob/master/brick.mobile.js),根据自己需要添加或移除组件；
