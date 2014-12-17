##使用
```html
<div id="indicators" ic-drag-view>

                            <table class="table-4 line" ic-role-drag-handle="a">

                                <thead class="t-12-0-a1" >
                                    <tr>
                                        <th ic-for-start="i,v in indicators"
                                            ic-if-start="active[i]&&i==4">
                                            <b ic-bind="v+'(股)'"></b>
                                            </th>

                                        <th ic-else-if="active[i]&&(i==5||i==11||i==12)">
                                            <b ic-bind="v+'(百万)'"></b>
                                        </th>

                                        <th ic-else-if="active[i]"
                                            ic-bind="v"
                                            ic-if-end
                                            ic-for-end></th>

                                        <th ic-skip>最新价</th>
                                        <th ic-skip>涨跌额</th>
                                        <th ic-skip>变动率</th>
                                        <th ic-skip>成交量</th>
                                    </tr>
                                </thead>

                                <tbody class="fc-y1">

                                    <tr data-code="000010_SZ" ic-for="i,stock in stocks">

                                        <td ic-for-start="j,v in stock.inds"
                                            ic-if-start="active[j]&&(j==0||j==6||j==7||j==8||j==9)"
                                            ic-bind="(v=='')?'--':v">
                                        </td>

                                        <td ic-else-if="active[j]&&j==1">
                                            <b ic-bind="(v==''||v*1==0)?'--':GLOBAL.util.dFormat(v)"></b>
                                        </td>

                                        <td ic-else-if="active[j]&&j==2">
                                            <span ic-if="v!=''&&v*1!=0">
                                                <b ic-class="vm t-14-0-{{v<0?'down':'up'}}" ic-bind="v"></b>
                                                <i ic-class="icon icon-md-{{v<0?'down':'up'}}"></i>
                                            </span>
                                            <span ic-if="(v==''||v*1==0)" ic-bind="'--'"></span>
                                        </td>

                                        <td ic-else-if="active[j]&&j==3">
                                            <span ic-if="v!=''&&v*1!=0">
                                                <b ic-class="vm t-14-0-{{v<0?'down':'up'}}" ic-bind="v+'%'"></b>
                                                <i ic-class="icon icon-md-{{v<0?'down':'up'}}"></i>
                                            </span>
                                            <span ic-if="(v==''||v*1==0)" ic-bind="'--'"></span>
                                        </td>

                                         <td ic-else-if="active[j]&&(j==4||j==5)">
                                             <b ic-bind="(v==''||v=='NA')?'--':GLOBAL.util.dFormat(v)"></b>
                                         </td>

                                         <td ic-else-if="active[j]&&j==13">
                                             <b ic-bind="(v==''||v=='NA')?'--':v"></b>
                                         </td>

                                         <td ic-else-if="active[j]&&j<22&&j>13">
                                             <b ic-bind="(v==''||v=='NA')?'--':GLOBAL.util.dFormat(v)+'%'"></b>
                                         </td>

                                        <td ic-else-if="active[j]"
                                            ic-bind="(v==''||v=='NA')?'--':GLOBAL.util.dFormat(v)"
                                            ic-if-end
                                            ic-for-end></td>
                                    </tr>
                                </tbody>
                            </table>
                    </div>

```
<a href="http://julienedies.github.io/brick/static/example/dragView.html" target="_blank">查看example</a>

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
