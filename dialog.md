# dialog
弹出对话框

===调用代码
```
Qjd.alert('这是弹出框内容');

```

```
Qjd.show({
   	title: '提示',
    message: '内容',
    buttons: [{
        id: 'btn-ok',   
        label: buttonName,
        cssClass: 'btn-primary', 
        autospin: false,
        action: function(dialogRef){    
            dialogRef.close();
        }
    }]
});
```
```
Qjd.confirm({
    title: '提示',
    message: '内容',
    btnCancelLabel: '取消',
    btnOKLabel: '知道了',
    callback: function(result) {
        if(result) {
            alert('Yup.');
        }else {
            alert('Nope.');
        }
    }
});
```
## 原文链接

文档请参考 [原文链接](https://nakupanda.github.io/bootstrap3-dialog/)