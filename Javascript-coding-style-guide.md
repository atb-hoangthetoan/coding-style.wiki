Bộ quy tắc này được viết dựa trên [Eslint5](http://eslint.org/docs/rules/)  

## Mục lục

## Variables  

#### init-declarations: 1
Nên gán luôn giá trị lúc khởi tạo các biến trừ một số trường hợp bắt buộc.  

```javascript
function foo() {
    var bar   = 1;
    let baz   = 2;
    const qux = 3;
}
```  

#### no-catch-shadow: 2
Không được đặt tên biến trong `catch` trùng với tên biến hoặc tên hàm đã tồn tại.  

* **_incorrect_**
```javascript
var err = "x";
try {
    throw "problem";
} catch (err) {

}

function err() {
    // ...
};

try {
    throw "problem";
} catch (err) {

}
```  

* **_correct_**
```javascript
var err = "x";
try {
    throw "problem";
} catch (e) {

}

function err() {
    // ...
};

try {
    throw "problem";
} catch (e) {

}
```  
#### no-delete-var: 1  
Không nên sử dụng lệnh `delete` để xóa 1 biến.  
```javascript
var x;
delete x;
```  

#### no-self-assign: 2  
Không được gán một biến với chính nó.

*  **__incorrect__**
```javascript
foo = foo;
[a, b] = [a, b];
[a, ...b] = [x, ...b];
({a, b} = {a, x});
```

#### no-shadow-restricted-names: 2

Không được đặt tên hàm hoặc tên biến trùng với `keyword`.  

* **__incorrect__**

```javascript
function NaN(){}

!function(Infinity){};

var undefined;

try {} catch(eval){}
```  

#### no-shadow: 2

Không được đặt các tên biến ở `local` trùng với tên các hàm, biến ở `global`  

* incorrect
```javascript
var a = 3;
function b() {
    var a = 10;
}

var b = function () {
    var a = 10;
}

function b(a) {
    a = 10;
}
b(a);

if (true) {
    let a = 5;
}
``` 

#### no-undef-init: 1

Không cần thiết phải gán giá trị lúc khởi tạo cho biến là `undifined`  

* warning  

```javascript
var foo = undefined;
let bar = undefined;
``` 

#### no-undefined: 2  

Không được đặt tên biến là `undefined`.  

Nếu muốn kiểm tra kiểu của biến là `undefined` thì nên sử dụng `typeof`.  

Sử dụng `void` để khởi tạo giá trị cho `undefined` nếu cần thiết.  

* incorrect  

```javascript
var foo = undefined;

var undefined = "foo";

if (foo === undefined) {
    // ...
}

function foo(undefined) {
    // ...
}
```   

* correct  
```javascript
var foo = void 0;

var Undefined = "foo";

if (typeof foo === "undefined") {
    // ...
}

global.undefined = "foo";
```  

#### no-unused-var: 2  

Không được tồn tại các biến, hàm, tham số không được dùng đến trong code.  

* incorrect  

```javascript
// It checks variables you have defined as global
some_unused_var = 42;

var x;

// Write-only variables are not considered as used.
var y = 10;
y = 5;

// A read for a modification of itself is not considered as used.
var z = 0;
z = z + 1;

// By default, unused arguments cause warnings.
(function(foo) {
    return 5;
})();

// Unused recursive functions also cause warnings.
function fact(n) {
    if (n < 2) return 1;
    return n * fact(n - 1);
}
```  
#### no-use-before-define: 2  

Không được sử dụng các hàm, biến khi chưa định nghĩa.  

* incorrect  
```javascript
 alert(a);
var a = 10;

f();
function f() {}

function g() {
    return b;
}
var b = 1;

// With blockBindings: true
{
    alert(c);
    let c = 1;
}
```  

* correct  
```javascript
var a;
a = 10;
alert(a);

function f() {}
f(1);

var b = 1;
function g() {
    return b;
}

// With blockBindings: true
{
    let C;
    c++;
}
```  

## Legacy  
#### comma-dangle: 2  

Không được có dấu phẩy ở giá trị cuối cùng trong các `object`, `array`.  

* incorrect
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

* correct  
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

#### no-bitwise: 2
Không được sử dụng các phép toán trên bit `bitwise` như `&`, `|`, `<<`, `>>`. Nên thay bằng `&&`, `||`, `<`, `>`.  

* incorrect  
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
* correct  
```javascript
var x = y || z;

var x = y && z;

var x = y > z;

var x = y < z;

x += y;
```  
## Errors  
```javascript

```  
## Styles  