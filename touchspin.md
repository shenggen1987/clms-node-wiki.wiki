# touchspin


===调用代码
```
require("qjd-clms-touchspin")

    var _this = this;
    $(".touchspin1", _this.el).TouchSpin({
        buttondown_class: 'btn btn-white',
        buttonup_class: 'btn btn-white'
    });

    $(".touchspin2", _this.el).TouchSpin({
        min: 0,
        max: 100,
        step: 0.1,
        decimals: 2,
        boostat: 5,
        maxboostedstep: 10,
        postfix: '%',
        buttondown_class: 'btn btn-white',
        buttonup_class: 'btn btn-white'
    });

    $(".touchspin3", _this.el).TouchSpin({
        verticalbuttons: true,
        buttondown_class: 'btn btn-white',
        buttonup_class: 'btn btn-white'
    });
```
===html 代码
```
 <div class="col-lg-12">
    <div class="ibox">
        <div class="ibox-title">
            <h5>TouchSpin <small>http://www.virtuosoft.eu/code/bootstrap-touchspin/</small></h5>
        </div>
        <div class="ibox-content">
            <p>
                A mobile and touch friendly input spinner component for Bootstrap 3. It supports the mousewheel and the up/down keys.
            </p>
            <div class="row">
                <div class="col-md-4">
                    <p class="font-bold">
                        Basic example with empty value
                    </p>
                    <input class="touchspin1" type="text" value="" name="demo1">
                </div>
                <div class="col-md-4">
                    <p class="font-bold">
                        Example with postfix
                    </p>
                    <input class="touchspin2" type="text" value="55" name="demo2">
                </div>
                <div class="col-md-4">
                    <p class="font-bold">
                        Example with vertical button alignment:
                    </p>
                    <input class="touchspin3" type="text" value="" name="demo3">
                </div>
            </div>
        </div>
    </div>
</div>
```
## 原文链接

文档请参考 [原文链接](http://www.virtuosoft.eu/code/bootstrap-touchspin/)