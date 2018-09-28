### 使用
```html
<div ic-view-stage>

    <div ic-view="0" ic-view-ani-id="77" ic-active>
        视图0
        <a href="javascript:;" ic-view-to="1">to view 1</a>
    </div>

    <div ic-view="1">
        视图1
        <a href="javascript:;" ic-view-to="2">to view 2</a>
        <a href="javascript:;"  ic-view-back>back</a>
    </div>

    <div ic-view="2">
        视图2
        <a href="javascript:;" ic-view-to="3">to view 3</a>
        <a href="javascript:;"  ic-view-back>back</a>
    </div>

    <div ic-view="3">
        视图3
        <a href="javascript:;" ic-view-to="0">to view 0</a>
        <a href="javascript:;" ic-view-back>back</a>
    </div>

</div>
```
<a href="http://julienedies.github.io/brick/public/example/view.html" target="_blank">查看example</a>

### 源码
[https://github.com/Julienedies/brick/blob/master/src/extend/transition.js](https://github.com/Julienedies/brick/blob/master/src/extend/transition.js)
### 依赖
转场动画使用css3类库[https://github.com/h5bp/Effeckt.css](https://github.com/h5bp/Effeckt.css)实现

### 相关选项
*  ic-view - 定义所属dom元素为一个视图，添加转场动画行为及样式。值为视图id，必须提供，同时应该保持唯一性。
*  ic-view-ani-id - 可选，定义转场动画id，(1-67,可选),大于67，则为随机动画；无定义，默认为9；```可以通过brick.config.set('view.aniId',39)```设置默认动画
*  ic-active  - 默认激活视图。

#### 相关dom元素选项
*  ic-view-stage  - 可选，ic-view指令dom父元素上使用. 定义dom为ic-view元素容器，主要用于实现3d动画效果。


### js接口

```javascript
brick.view.to('2'); //转到特定视图
brick.view.back(); //返回上个视图
brick.set('view.bindURL', true); //设定视图切换是否与页面url关联(未完成)
brick.view.$current;  //返回当前激活视图关联的Jquery对象
brick.view.current(); //返回当前激活视图的name
```
### 事件
转到一个视图会触发ic-view.active事件。
```javascript
$('[ic-view=2]').on('ic-view.active', function(e, msg){
    //msg => 激活的视图的相关信息。
    console.info(msg);
});

```

### 样式
相关css：[https://github.com/Julienedies/brick/blob/master/css/ic-view.scss](https://github.com/Julienedies/brick/blob/master/css/ic-view.scss)