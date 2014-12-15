##使用
```html
        <div class="pagination"
             ic-pagination="companies"
             ic-source="companies"
             ic-pagination-rows="10"
             ic-pagination-total="10"
             ic-pagination-step="5" >
            <span class="prev" ic-role-pagination-prev>&lt;</span>
            <span class="ellipsis" ic-role-pagination-ellipsis>...</span>
            <span class="num" ic-role-pagination-num="{{}}">{{}}</span>
            <span class="next" ic-role-pagination-next>&gt;</span>
        </div>
```
<a href="http://julienedies.github.io/brick/static/html/example/pagination.html" target="_blank">查看example</a>
##相关选项
    ic-pagination属性表示所属元素为分页组件,当页码改变会触发'ic-pagination.change'事件,当前激活页码做为参数传入；
    譬如：<code>$('[ic-pagination="a"]').on('ic-pagination.change',function(e,param){
    console.log(param);
    });</code>
    ic-pagination-total定义总页数；
    ic-pagination-step定义步长；
    ic-pagination-current定义当前激活页码；



##相关dom元素选项
*   ic-role-pagination-prev属性表示所属元素为prev按钮；
*   ic-role-pagination-next属性表示所属元素为next按钮；
*   ic-role-pagination-ellipsis属性表示所属元素为分隔符;
*   ic-role-pagination-num属性表示所属元素为页码按钮，其中的{{}}占位符会被替换为具体的页码数;

##js接口
根据不同的配置选项，可以调整标签页widget的行为。
```javascript
$('[ic-tabs=a]').icTabs({active:1});
```
以上代码会激活第二个标签项，即‘内容2’会显示出来。

##事件
每当标签项发生改变，会触发ic-tabs.change事件。
```javascript
$('[ic-tabs=a]').on('ic-tabs.change',function(e, msg){
       //当前激活的标签
       var activeTab = msg.activeTab;
      console.log('ic-tabs.chage event');

});
```

##样式
被激活的标签项dom默认会被添加active类；












