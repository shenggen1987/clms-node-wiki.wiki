# cityselect
省市区多级选择，同样使用无线级分类选择

===调用代码
```
require("javascript/cxselect/index.js");
var cityData = require("javascript/areaData2.js");

var _this = this;
$(_this.el).find('#element_id').cxSelect({
    selects: ['province', 'city', 'area'], // 数组，请注意顺序
    jsonName: 'name',
    jsonValue: 'id',
    jsonSub: 'child',
    emptyStyle: 'none',
    data: cityData
});
```
===html 代码
```
<div class="form-group" id="element_id">
    <label class="col-sm-2 control-label"><span class="p-star">*</span>公司所在地</label>
    <div class="col-sm-3 p-province-wrap">
        <select class="form-control p-province province" name="provinceCode"></select>
    </div>
    <div class="col-sm-3 p-city-wrap">
        <select class="form-control p-city city" name="cityCode"></select>
    </div>
    <div class="col-sm-4 p-district-wrap">
        <select class="form-control p-district area" name="areaCode"></select>
    </div>
</div>
```
## 原文链接

文档请参考 [原文链接](http://code.ciaoca.com/jquery/cxSelect/)