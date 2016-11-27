# ajax
ajax调用

===调用代码
```
Qjd.grpc('hello', 'sayhello')
  .post({a: 111})
  .then(function(data){
    console.log(data);
  }).catch(function(e){
    console.log(e);
  })
```