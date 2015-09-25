##使用
```html
<table ic-tpl="datePicker"
           ic-date-picker="a"
           ic-date-now
           ic-date-default="2015-10-31"
           ic-date-multiple="true"
           ic-date-enabled="true"
           ic-date-format="YYYY-MM-DD"
           ic-date-week-start="7"
           ic-date-on-render="onRender">

        <caption>
            <span ic-date-prev-m>上月</span>
            <span ic-bind="vm.current"></span>
            <span ic-date-next-m>下月</span>
        </caption>

        <thead>
        <tr>
            <th>周日</th>
            <th>周一</th>
            <th>周二</th>
            <th>周三</th>
            <th>周四</th>
            <th>周五</th>
            <th>周六</th>
        </tr>
        </thead>

        <tbody>
        <tr ic-for="i, days in vm.weeks">
            <td ic-for="j, day in days"
                ic-date="{{day.date}}"
                ic-date-disabled="day.custom.disabled"
                ic-date-enabled="day.custom.enabled"
                ic-date-status="{{day.status}}"
                ic-class="{{day.selected ? 'selected' : ''}}">
                {{day.n}}
                <div>{{day.position}}</div>
                <div>{{day.custom.text}}</div>
                <div>{{day.custom.status}}</div>
            </td>
        </tr>
        </tbody>

    </table>

```
<a href="http://julienedies.github.io/brick/public/example/datepicker.html" target="_blank">查看example</a>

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