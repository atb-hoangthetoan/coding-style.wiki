### comma-dangle: 2  

Không được có dấu phẩy ở giá trị cuối cùng trong các `object`, `array`.  

* **_incorrect_**
```javascript
var foo = {
    bar: "baz",
    qux: "quux",
};

var arr = [1,2,];

foo({
  bar: "baz",
  qux: "quux",
});
```   

* **_correct_**  
```javascript
var foo = {
    bar: "baz",
    qux: "quux"
};

var arr = [1,2];

foo({
  bar: "baz",
  qux: "quux"
});
``` 

=====================================
### no-bitwise: 2
Không được sử dụng các phép toán trên bit `bitwise` như `&`, `|`, `<<`, `>>`. Nên thay bằng `&&`, `||`, `<`, `>`.  

* **_incorrect_**  
```javascript
var x = y | z;

var x = y & z;

var x = y ^ z;

var x = ~ z;

var x = y << z;

var x = y >> z;

var x = y >>> z;

x |= y;

x &= y;

x ^= y;

x <<= y;

x >>= y;

x >>>= y;
```  
* **_correct_**  
```javascript
var x = y || z;

var x = y && z;

var x = y > z;

var x = y < z;

x += y;
```  