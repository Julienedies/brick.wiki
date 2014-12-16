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
<a href="http://julienedies.github.io/brick/static/html/example/form.html" target="_blank">查看example</a>

##相关选项
ic-form @定义了一个dom元素为表单widget容器。

##相关dom元素选项
*  ic-role-field @定义了该dom元素为一个表单字段，
*  ic-field-rule @定义了表单字段的验证规则。可选的值有预设的关键字，正则，函数调用。
*  ic-field-err-tip @定义了表单字段验证失败提示文字

*  ic-role-field-err-tip  @定义了该dom元素为错误提示容器。当验证失败的时候，会显示表单字段验证失败提示文字。

*  ic-role-submit @定义了该dom元素为表单提交按钮。
*  ic-submit-action @定义了表单提交按钮的动作。可以是服务url地址，例如<code>ic-submit-action="/user/login"</code>或者是一个回调函数，例如<code>ic-submit-action="login()"</code>
*  ic-submit-method @定义了ajax表单提交的类型，如’post，get，put，delete..';默认为post。可以通过brick.config方法定义全局默认提交类型。
*  ic-submit-data-type @定义了ajax接受的响应数据类型。默认为JSON，可以通过brick.config方法修改默认值。
*  ic-submit-before @定义了ajax提交前的回调函数。可选。
*  ic-submit-on-done @定义了ajax提交成功回调函数。
*  ic-submit-on-failed @定义了ajax提交失败回调函数。
*  ic-submit-on-always @定义了ajax提交完成后的回调函数，无论ajax成功或失败。

*  ic-role-loading @定义了该dom元素为loading提示。

##js接口
有[ic-role-submit]属性的元素会有一个icVerify方法，用于表单字段校验。
校验通过返回1，失败返回0；
```javascript
var isOk = $('[ic-role-submit=login]').icVerify();
```


##事件
当一个表单字段验证通过之后，会触发‘ic-form.
```javascript

```

##样式
有ic-role-field-err-tip属性的dom元素会在相关的表单字段验证失败后添加error类。