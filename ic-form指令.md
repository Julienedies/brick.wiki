##使用
```html
<div class="inline form" ic-ctrl="loginCtrl" ic-form="login">

                    <div class="mt-15">
                        <input type="text"
                               class="input-text-md"
                               placeholder="用户名/手机号码/电子邮箱"
                               ic-role-field="id"
                               ic-field-rule="id||phone||email"
                               ic-field-err-tip="请输入有效的用户名/手机号码/电子邮箱"
                               role="id">
                        <p class="tip hl" ic-role-field-err-tip="id" role="tip"></p>
                    </div>

                    <div class="mt-10">
                        <input type="password"
                               placeholder="密码"
                               class="input-text-md"
                               ic-role-field="password"
                               ic-field-rule="password"
                               ic-field-err-tip="请输入正确的密码"
                               role="password">
                        <p class="tip hl" ic-role-field-err-tip="password" role="tip"></p>
                    </div>

                    <div class="hr" style="margin-top:-7px;">
                        <label class="fl"><input type="checkbox"
                                                 value="1"
                                                 onclick="this.value=this.checked?1:0;"
                                                 ic-role-field="remember"
                                                 checked> 记住我</label>
                        <a href="{#$account_url#}/user/reset" class="fc-y1 lg-36">忘记密码？</a>
                    </div>
                    <div class="mt-10">
                        <button class="btn btn-1-1 btn-md-1-1"
                                ic-role-submit="login"
                                ic-submit-action="/user/dologin"
                                ic-submit-method="post"
                                ic-submit-before="before"
                                ic-submit-on-done="done"
                                ic-submit-on-failed="failed">登 录</button>
                    </div>

                </div>
```
<a href="" target="_blank">example</a>
##相关选项
*  ic-tab-select    @ jQuery选择符  #定义标签项；
*  ic-con-select   @ jQuery选择符  #定义标签项对应的内容块；
*  ic-tab-active   @布尔值  #控制默认激活标签项，默认为第一个标签项；
*  ic-tab-disabled  @布尔值   #控制标签项是否可用；

##相关dom元素选项
*  ic-role-tab   定义标签页选项；#如果有定义ic-tab-select选项，则可省略；
*  ic-role-tabc 定义标签页内容块的容器，其值会对应到 
*  ic-role-con  定义标签页内容块；#如果有定义ic-con-select选项，则可省略；
*  ic-role-tab 定义一个元素为标签项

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