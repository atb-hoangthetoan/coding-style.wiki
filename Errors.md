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
* **_incorrect_**  
* **_correct_**   
###  no-invalid-regexp: 2  
* **_incorrect_**  
* **_correct_**   
###  no-negated-in-lhs: 1  
* **_incorrect_**  
* **_correct_**   
###  no-regex-spaces: 2  
* **_incorrect_**  
* **_correct_**   
###  no-sparse-arrays: 2  
* **_incorrect_**  
* **_correct_**   
###  no-unreachable: 2  
* **_incorrect_**  
* **_correct_**   
###  use-isnan: 2  
* **_incorrect_**  
* **_correct_**   
###  valid-typeof  
* **_incorrect_**  
* **_correct_**   