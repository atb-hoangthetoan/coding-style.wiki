### no-cond-assign: 2  

Không được sử dụng các điều kiện không rõ ràng trong các cấu trúc `if`, `for`, `while`, `do...while`.  
* **_incorrect_**  
```javascript
// Unintentional assignment
var x;
if (x = 0) {
    var b = 1;
}

// Practical example that is similar to an error
function setHeight(someNode) {
    "use strict";
    do {
        someNode.height = "100px";
    } while (someNode = someNode.parentNode);
}
```  

* **_correct_**  
```javascript
// Assignment replaced by comparison
var x;
if (x === 0) {
    var b = 1;
}

// Practical example that wraps the assignment in parentheses
function setHeight(someNode) {
    "use strict";
    do {
        someNode.height = "100px";
    } while ((someNode = someNode.parentNode));
}

// Practical example that wraps the assignment and tests for 'null'
function setHeight(someNode) {
    "use strict";
    do {
        someNode.height = "100px";
    } while ((someNode = someNode.parentNode) !== null);
}
```  
=====================
### no-console: 2  

Không được sử dụng hàm `console`.  
* **_incorrect_**  
```javascript
console.log("Log a debug level message.");
console.warn("Log a warn level message.");
console.error("Log an error level message.");
```  
=============================
### no-constant-condition: 2  

Không được sử dụng các biểu thức `constant` lúc kiểm tra điều kiện của các cấu trúc `if`, `for`, `while`, `do..while`.  
* **_incorrect_**  
```javascript
if (false) {
    doSomethingUnfinished();
}

if (void x) {
    doSomethingUnfinished();
}

for (;-2;) {
    doSomethingForever();
}

while (typeof x) {
    doSomethingForever();
}

do {
    doSomethingForever();
} while (x = -1);

var result = 0 ? a : b;
```  

* **_correct_**  
```javascript
if (x === 0) {
    doSomething();
}

for (;;) {
    doSomethingForever();
}

while (typeof x === "undefined") {
    doSomething();
}

do {
    doSomething();
} while (x);

var result = x !== 0 ? a : b;
```  
### no-debugger: 2  

Không được sử dụng hàm `debugger`.  
* **_incorrect_**  
```javascript
function isTruthy(x) {
    debugger;
    return Boolean(x);
}
```  
===========================
### no-dupe-keys: 2  

Các key không được lặp lại.  

* **_incorrect_**  
```javascript
var foo = {
    bar: "baz",
    bar: "qux"
};

var foo = {
    "bar": "baz",
    bar: "qux"
};

var foo = {
    0x1: "baz",
    1: "qux"
}
```  
* **_correct_**  
```javascript  
var foo = {
    bar: "baz",
    quxx: "qux"
};
```  

### no-duplicate-case: 2  

Không được có 2 điều kiện `case` giống nhau trong một cấu trúc `switch case`.  

* **_incorrect_**  

```javascript  
var a = 1,
    one = 1;

switch (a) {
    case 1:
        break;
    case 2:
        break;
    case 1:         // duplicate test expression
        break;
    default:
        break;
}

switch (a) {
    case one:
        break;
    case 2:
        break;
    case one:         // duplicate test expression
        break;
    default:
        break;
}

switch (a) {
    case "1":
        break;
    case "2":
        break;
    case "1":         // duplicate test expression
        break;
    default:
        break;
}
``` 
* **_correct_**   
```javascript  
var a = 1,
    one = 1;

switch (a) {
    case 1:
        break;
    case 2:
        break;
    case 3:
        break;
    default:
        break;
}

switch (a) {
    case one:
        break;
    case 2:
        break;
    case 3:
        break;
    default:
        break;
}

switch (a) {
    case "1":
        break;
    case "2":
        break;
    case "3":
        break;
    default:
        break;
}
```  
  
###  no-empty-character-class: 1  

Không được để trống `character classes` trong `regular expression`.  

* **_incorrect_**  
```javascript  
/^abc[]/.test("abcdefg"); // false
"abcdefg".match(/^abc[]/); // null
``` 
* **_correct_**   
```javascript  
/^abc/.test("abcdefg"); // true
"abcdefg".match(/^abc/); // ["abc"]

/^abc[a-z]/.test("abcdefg"); // true
"abcdefg".match(/^abc[a-z]/); // ["abcd"]
``` 
###  no-empty: 2  
Không được có `block` rỗng.
* **_incorrect_**  
```javascript  
if (foo) {
}

while (foo) {
}

switch(foo) {
}

try {
    doSomething();
} catch(ex) {

} finally {

}
``` 
* **_correct_**   
```javascript  
if (foo) {
    // empty
}

while (foo) {
    /* empty */
}

try {
    doSomething();
} catch (ex) {
    // continue regardless of error
}

try {
    doSomething();
} finally {
    /* continue regardless of error */
}
``` 
###  no-ex-assign: 2  

Không được gán giá trị cho tham số trong `catch` clauses.
* **_incorrect_**  
```javascript  
try {
    // code
} catch (e) {
    e = 10;
}
``` 
* **_correct_**  
```javascript  
try {
    // code
} catch (e) {
    var foo = 10;
}
```  
###  no-extra-boolean-cast: 2  
Không tử dụng các toán tử boolean không có ý nghĩa hoặc không cần thiết.  

* **_incorrect_**  
```javascript  
var foo = !!!bar;

var foo = !!bar ? baz : bat;

var foo = Boolean(!!bar);

var foo = new Boolean(!!bar);

if (!!foo) {
    // ...
}

if (Boolean(foo)) {
    // ...
}

while (!!foo) {
    // ...
}

do {
    // ...
} while (Boolean(foo));

for (; !!foo; ) {
    // ...
}
``` 
* **_correct_**  
```javascript  
var foo = !!bar;
var foo = Boolean(bar);

function foo() {
    return !!bar;
}

var foo = bar ? !!baz : !!bat;
```  
###  no-extra-semi: 2  
Không sử dụng các dấu chấm phấy không cần thiết.  

* **_incorrect_**  
```javascript  
var x = 5;;
``` 
* **_correct_**   
```javascript  
var x = 5;
``` 
###  no-func-assign: 2  

Không được gán giá trị cho các `function`.  
* **_incorrect_**  
```javascript  
function foo() {}
foo = bar;

function foo() {
    foo = bar;
}
``` 
* **_correct_**   
```javascript  
var foo = function () {}
foo = bar;

function foo(foo) { // `foo` is shadowed.
    foo = bar;
}

function foo() {
    var foo = bar;  // `foo` is shadowed.
}
``` 
###  no-inner-declarations: 2  

Không nên định nghĩa các `function` hoặc `variable` trong `nested block`.
* **_warning_**  
```javascript  
if (test) {
    function doSomething() { }
}

function doSomethingElse() {
    if (test) {
        function doAnotherThing() { }
    }
}
``` 
* **_correct_**   

```javascript  
function doSomething() { }

function doSomethingElse() {
    function doAnotherThing() { }
}

if (test) {
    asyncCall(id, function (err, data) { });
}

var fn;
if (test) {
    fn = function fnExpression() { };
}
``` 


###  no-invalid-regexp: 2  

Không được sử dụng các regular expression trong RegExp constructors.  
* **_incorrect_**  

```javascript  
RegExp('[')

RegExp('.', 'z')

new RegExp('\\')
``` 
* **_correct_**   

```javascript  
RegExp('.')

new RegExp

this.RegExp('[')
``` 
###  no-regex-spaces: 2 

Không được cách nhiều hơn 1 `space` giữa các từ trong `regular expression`. 
* **_incorrect_**  
```javascript  
var re = /foo   bar/;
var re = new RegExp("foo   bar");
``` 
* **_correct_**   

```javascript  
var re = /foo {3}bar/;
var re = new RegExp("foo {3}bar");
``` 
###  no-sparse-arrays: 2  
Không được để thừa các dấu phẩy trong mảng.  
* **_incorrect_** 

```javascript  
var items = [,];
var colors = [ "red",, "blue" ];
```  
* **_correct_**   

```javascript  
var items = [];
var items = new Array(23);

// trailing comma (after the last element) is not a problem
var colors = [ "red", "blue", ];
``` 
###  no-unreachable: 2  

Không được viết code ở sau các câu lệnh `return`, `throw`, `continue`, `break`. Vì các code này sẽ không được chạy, dễ gây lỗi.  
* **_incorrect_**  

```javascript  
function foo() {
    return true;
    console.log("done");
}

function bar() {
    throw new Error("Oops!");
    console.log("done");
}

while(value) {
    break;
    console.log("done");
}

throw new Error("Oops!");
console.log("done");

function baz() {
    if (Math.random() < 0.5) {
        return;
    } else {
        throw new Error();
    }
    console.log("done");
}

for (;;) {}
console.log("done");
``` 
* **_correct_**   

```javascript  
function foo() {
    return bar();
    function bar() {
        return 1;
    }
}

function bar() {
    return x;
    var x;
}

switch (foo) {
    case 1:
        break;
        var x;
}
``` 
###  use-isnan: 2  

Sử dụng hàm `isNaN` thay cho `NaN`.  
* **_incorrect_**  

```javascript  
if (foo == NaN) {
    // ...
}

if (foo != NaN) {
    // ...
}
``` 
* **_correct_**   

```javascript  
if (isNaN(foo)) {
    // ...
}

if (!isNaN(foo)) {
    // ...
}
``` 
###  valid-typeof  

Phải viết đúng tên các kiểu khi sử dụng `typeof`. Chú ý chính tả.
* **_incorrect_**  

```javascript  
typeof foo === "strnig"
typeof foo == "undefimed"
typeof bar != "nunber"
typeof bar !== "fucntion"
``` 
* **_correct_**   

```javascript  
typeof foo === "string"
typeof bar == "undefined"
typeof foo === baz
typeof bar === typeof qux
``` 

###  no-unexpected-multiline: 1

Tránh viết các câu lệnh trên nhiều dòng.  

**_warning_**
```javascript  
var foo = bar
(1 || 2).baz();

var hello = 'world'
[1, 2, 3].forEach(addNumber);

let x = function() {}
`hello`

let x = function() {}
x
`hello`
``` 

**_correct_**

```javascript  
var foo = bar;
(1 || 2).baz();

var foo = bar
;(1 || 2).baz()

var hello = 'world';
[1, 2, 3].forEach(addNumber);

var hello = 'world'
void [1, 2, 3].forEach(addNumber);

let x = function() {};
`hello`

let tag = function() {}
tag `hello`
``` 