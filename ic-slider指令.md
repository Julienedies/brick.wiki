##使用
```html
    <div id="slide-box" class="inline v-top" ic-slider="a" ic-slider-interval="4000">
        <ul ic-role-slider-view>
            <li ic-role-slider-item><a href="http://my.fresh.chinascope.net/index/banner/3" target="_blank"><img src="http://my.assets.shukugang.net/vcn/img/banner/b_1.jpg"/></a></li>
            <li ic-role-slider-item><a href="http://my.fresh.chinascope.net/index/banner/4" target="_blank"><img src="http://my.assets.shukugang.net/vcn/img/banner/b_2.jpg"/></a></li>
            <li ic-role-slider-item><a href="http://my.fresh.chinascope.net/index/banner/2" target="_blank"><img src="http://my.assets.shukugang.net/vcn/img/banner/b_3.jpg"/></a></li>
            <li ic-role-slider-item><a href="http://my.fresh.chinascope.net/index/banner/1" target="_blank"><img src="http://my.assets.shukugang.net/vcn/img/banner/b_4.jpg"/></a></li>
            <li ic-role-slider-item><a href="http://my.fresh.chinascope.net/download/app" target="_blank"><img src="http://my.assets.shukugang.net/vcn/img/banner/b_5.jpg"/></a></li>
        </ul>
        <span class="btn btn-0" style="left:0;" ic-role-slider-prev>
            <i class="icon icon-arrows-left"></i>
        </span>
        <span class="btn btn-0" style="right:0;" ic-role-slider-next>
            <i class="icon icon-arrows-right"></i>
        </span>
        <!-- banner对应按钮，与banner部分同步 -->
        <ol class="inline-list-1 hc" style="position: absolute; bottom: 10px;width:100%">
            <li class="" ic-role-slider-pagination="1"></li>
            <li class="" ic-role-slider-pagination="2"></li>
            <li class="" ic-role-slider-pagination="3"></li>
            <li class="" ic-role-slider-pagination="4"></li>
            <li class="" ic-role-slider-pagination="5"></li>
        </ol>
    </div>

```
<a href="http://julienedies.github.io/brick/static/example/slider.html" target="_blank">查看example</a>

##相关选项
*   ic-pagination @定义所属dom元素为分页组件
*   ic-pagination-total @定义总页数；
*   ic-pagination-rows @定义每页显示记录数
*   ic-pagination-step @定义步长。可选，默认为10；
*   ic-pagination-current @定义当前激活页码。可选，默认为1；
*   ic-source @定义关联的要做分页的dom对象或者json对象。
*   ic-source-ajax @用于定义从服务器获取分页数据的url地址。

##相关dom元素选项
*   ic-role-pagination-prev属性表示所属元素为prev按钮；
*   ic-role-pagination-next属性表示所属元素为next按钮；
*   ic-role-pagination-ellipsis属性表示所属元素为分隔符;
*   ic-role-pagination-num属性表示所属元素为页码按钮，其中的{{}}占位符会被替换为具体的页码数;

*  ic-role-pagination-page @定义所属dom元素的直接子元素要做分页处理。
##js接口
无。

##事件
每当分页项发生改变，会触发ic-pagination.change事件。
```javascript
$('[ic-pagination=a]').on('ic-pagination.change',function(e, msg){
       //当前激活的分页
      console.log(msg);
});
```

##样式
被激活的分页项dom默认会被添加active类；
