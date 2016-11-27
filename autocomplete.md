# autocomplete
自动完成组件

===调用代码
```
$('#putOnPerson-name').autocomplete({
    autoFocus: true, //第一个条目自动获得焦点
    //delay: 500, //请求响应时间ms
    //minLength: 0, //最小输入字符
    serviceUrl: '/user/list',
    lookup: function(query, done) {
        model.search_user({
            keyword: $.trim(query),
            size: 1
        }, function(err, data) {
            var arr = [];
            _.each(data, function(item) {
                var va = '';
                arr.push({
                    value: item.name,
                    data: item._id
                });
            });
            var result = {
                suggestions: arr
            };
            done(result);
        });

    },
    //source: this.lookup(), //定义要使用的数据，必须指定
    onSelect: function(suggestion) {
        $("#putOnPerson-name").val(suggestion.value);
        $("#putOnPerson").val(suggestion.data);
    }
});

```

## 原文链接

文档请参考 [原文链接](https://github.com/devbridge/jQuery-Autocomplete)