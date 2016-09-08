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
###  
###  
###  
###  
###  
###  
###  
###  
###  
###  
###  
###  
###  