##使用
```html

        <div class="inline search">
            <div>
                <i class="btn icon icon-search"></i>
                <input type="text"
                       placeholder="公司搜索"
                       class="input-text"
                       ic-type-ahead="topSearch"
                       ic-on-type-complete="topSearch.complete"
                       ic-source-ajax="/search/company"
                       ic-submit-method="post"/>
                <!-- 输入提示列表 -->
                <div ic-role-list="topSearch" ic-tpl="topSearch">
                    <ul class="select-list" ic-init="list=model" ic-if="list">
                        <li ic-for="i,v in list" ic-class="{{i==0?'active':''}}" ic-role-type-item="{{v.name}}">
                            <a class="inline wp-100 fc-k1" target="_blank" ic-href="/stock/profile/{{v.code}}">
                                <span class="inline search-code" ic-bind="v.code"></span>
                                <span class="inline" ic-bind="v.name"></span>
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>

```
<a href="http://julienedies.github.io/brick/static/example/typeAhead.html" target="_blank">查看example</a>

##相关选项
*  ic-type-ahead - 所属dom元素绑定输入提示行为。
*  ic-source-ajax - 定义ajax数据源url。
*  ic-source  - 定义本地数据源。

##相关dom元素选项
*  ic-role-list  - 定义所属dom元素为提示列表
*  ic-tpl="topSearch"  - 定义提示列表模板
*  ic-role-type-item  - 定义所属dom元素为输入提示项，其值会在选中后显示在输入框内。
*  ic-on-type-complete - 定义输入完成回调函数

##js接口
无。

##事件
选择一项提示之后会触发type.complate事件。
```javascript
$('[ic-type-ahead]').on('type.complate', function(e, msg){
    //msg => 对应提示列表里的某一项。
    console.log(msg);
});

```

##样式
可以通过方向键在提示列表里进行选择。选中的项会添加active类。