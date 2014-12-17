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
                        <li ic-for="i,v in list" ic-class="{{i==0?'active':''}}" ic-role-type-item>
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


##相关dom元素选项
无。

##js接口


##事件


##样式
