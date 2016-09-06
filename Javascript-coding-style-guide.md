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

## Legacy  

## Errors  

## Styles  