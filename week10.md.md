## map
使用map(對所有東西都做一個函數)再reduce是大數據分析很常用的方法
```
const one_through_four = list(1, 2, 3, 4);
function map(fun, items) {
    return is_null(items)
    ? null
    : pair(fun(head(items)), map(fun, tail(items)));
}
var ten = map((x)=>x*10, one_through_four)
list_print(ten)  // 10, 20, 30, 40
```

## pair
函數式表達式的價值現在有被使用出來，在雲端上最適合使用這種方式儲存

資料結構很多都只要取到容器的頭和尾就可以完成，使用pair就可以完成
```
function pair(x, y) {
    return m => m(x, y);
    // return function(m) { return m(x,y);}
}

function head(z) {
    return z((p, q) => p);
    // return z(function(p, q) {return p;})
}

function tail(z) {
    return z((p, q) => q);
}
list = pair(1, pair(2, pair(3, pair(4 , null))))
```