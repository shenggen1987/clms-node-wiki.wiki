# jQuery Validate
表单验证

===调用代码
```
var _this = this;
$.validator.setDefaults({
    submitHandler: function() {
        _this.submit();
    }
});
var filedCheck = {
    rules: {
        companyName: {
            required: true
        }
    },
    messages: {
        companyName: {
            required: "公司名称不能为空"
        }
    },
    ignore: ''
};
$(_this.el).find(".p-form").validate(filedCheck);
```
## 原文链接

文档请参考 [原文链接](http://www.runoob.com/jquery/jquery-plugin-validate.html)