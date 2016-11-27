# pagination
分页控件

===引用代码

```
var Pagination = require("widgets/pagination.js");

```
===调用代码
```
var _this = this;
var pagination = new Pagination({
    model: {
    	params: ret,  ---ret 为ajax返回的值
    	onPageChange: function(num, type){
    		
    	}
    }
});
$(_this.el).find('#pagination').html(pagination.el);
```
===模板代码
```
<div id="pagination">
</div>
```