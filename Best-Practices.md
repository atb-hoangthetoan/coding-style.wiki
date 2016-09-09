### array-callback-return: 2
 Phải có `return` ở callback khi sử dụng các hàm của `Array`.  

Chú ý các hàm sau: 
 - Array.from 
 - Array.prototype.filter
 - Array.prototype.findIndex  
 - Array.prototype.map  
 - Array.prototype.reduce   
 - Array.prototype.reduceRight   
 - Array.prototype.some   
 - Array.prototype.sort  
 
 - ***incorrect***  
 
```javascript
var indexMap = myArray.reduce(function(memo, item, index) {
    memo[item] = index;
}, {});

var foo = Array.from(nodes, function(node) {
    if (node.tagName === "DIV") {
        return true;
    }
});

var bar = foo.filter(function(x) {
    if (x) {
        return true;
    } else {
        return;
    }
});
```
   
 -  ***correct***  

```javascript
var indexMap = myArray.reduce(function(memo, item, index) {
    memo[item] = index;
    return memo;
}, {});

var foo = Array.from(nodes, function(node) {
    if (node.tagName === "DIV") {
        return true;
    }
    return false;
});

var bar = foo.map(node => node.getAttribute("id"));
```

==============================
### consistent-return: 2

Gía trị sau hàm `return` phải rõ ràng và nên cùng kiểu với `return` khác ở cùng `block`.

 - ***incorrect***  
 
```javascript
function doSomething(condition) {
    if (condition) {
        return true;
    } else {
        return;
    }
}

function doSomething(condition) {
    if (condition) {
        return true;
    }
}
```
   
 -  ***correct***  

```javascript
function doSomething(condition) {
    if (condition) {
        return true;
    } else {
        return false;
    }
}

function Foo() {
    if (!(this instanceof Foo)) {
        return new Foo();
    }

    this.a = 0;
}
```

==============================
### curly: 2
Phải có mở đóng ngoặc ở các cấu trúc `if else`, `while do` dù chỉ có một dòng.  

 - ***incorrect***  
 
```javascript
if (foo) foo++;

while (bar)
    baz();

if (foo) {
    baz();
} else qux();
```
   
 -  ***correct***  

```javascript
if (foo) {
    foo++;
}

while (bar) {
    baz();
}

if (foo) {
    baz();
} else {
    qux();
}
```

==============================
### default-case: 2
Bắt buộc phải có `default` trong cấu trúc `swtich case`.  

 - ***incorrect***  
 
```javascript
switch (a) {
    case 1:
        /* code */
        break;
}
```
   
 -  ***correct***  

```javascript
switch (a) {
    case 1:
        /* code */
        break;

    default:
        /* code */
        break;
}

```

==============================
### dot-location: 2
Phải xuống dòng rồi mới sử dụng dấu `.` trong trường hợp câu lệnh qúa dài.  

 - ***incorrect***  
 
```javascript
var foo = object.
property;
```
   
 -  ***correct***  

```javascript
var foo = object
.property;
var bar = object.property;
```

==============================
### guard-for-in: 1

Nên có `if else` để lọc điều kiện trong cấu trúc `for in` . 

 - ***warning***  
 
```javascript
for (key in foo) {
    doSomething(key);
}
```
   
 -  ***correct***  

```javascript
for (key in foo) {
    if ({}.hasOwnProperty.call(foo, key)) {
        doSomething(key);
    }
}
```

==============================
### no-caller: 1

Không nên sử dụng hàm `caller` hoặc `callee`.  

 - ***incorrect***  
 
```javascript
function foo(n) {
    if (n <= 0) {
        return;
    }

    arguments.callee(n - 1);
}

[1,2,3,4,5].map(function(n) {
    return !(n > 1) ? 1 : arguments.callee(n - 1) * n;
});
```
   
 -  ***correct***  

```javascript
function foo(n) {
    if (n <= 0) {
        return;
    }

    foo(n - 1);
}

[1,2,3,4,5].map(function factorial(n) {
    return !(n > 1) ? 1 : factorial(n - 1) * n;
});
```

==============================
### no-div-regex: 2
Phải có `\` ở các kí tự đặc biệt trong `regular expression`.    

 - ***incorrect***  
 
```javascript
function bar() { return /=foo/; }
```
   
 -  ***correct***  

```javascript
function bar() { return /\=foo/; }
```

==============================
### no-else-return: 1

Nếu một block `if else`  có `return`, phần `return` trong else nếu không cần thiết có thể để ra ngoài block.  

 - ***warning***  
 
```javascript
function foo() {
    if (x) {
        return y;
    } else {
        return z;
    }
}
```
   
 -  ***correct***  

```javascript
function foo() {
    if (x) {
        return y;
    }

    return z;
}
```

==============================
### no-empty-function: 1
Không nên có các funtion rỗng. Nếu có thì nên có comment rõ ràng.  

 - ***warning***  
 
```javascript
function foo() {}

var foo = function() {};

var foo = () => {};

function* foo() {}

var foo = function*() {};

var obj = {
    foo: function() {},

    foo: function*() {},

    foo() {},

    *foo() {},

    get foo() {},

    set foo(value) {}
};

class A {
    constructor() {}

    foo() {}

    *foo() {}

    get foo() {}

    set foo(value) {}

    static foo() {}

    static *foo() {}

    static get foo() {}

    static set foo(value) {}
}
```
   
 -  ***correct***  

```javascript
function foo() {
    // do nothing.
}

var foo = function() {
    // any clear comments.
};

var foo = () => {
    bar();
};

function* foo() {
    // do nothing.
}

var foo = function*() {
    // do nothing.
};

var obj = {
    foo: function() {
        // do nothing.
    },

    foo: function*() {
        // do nothing.
    },

    foo() {
        // do nothing.
    },

    *foo() {
        // do nothing.
    },

    get foo() {
        // do nothing.
    },

    set foo(value) {
        // do nothing.
    }
};

class A {
    constructor() {
        // do nothing.
    }

    foo() {
        // do nothing.
    }

    *foo() {
        // do nothing.
    }

    get foo() {
        // do nothing.
    }

    set foo(value) {
        // do nothing.
    }

    static foo() {
        // do nothing.
    }

    static *foo() {
        // do nothing.
    }

    static get foo() {
        // do nothing.
    }

    static set foo(value) {
        // do nothing.
    }
}
```

==============================
### no-empty-pattern: 2

Không được có các pattern rỗng.  

 - ***incorrect***  
 
```javascript
var {} = foo;
var [] = foo;
var {a: {}} = foo;
var {a: []} = foo;
function foo({}) {}
function foo([]) {}
function foo({a: {}}) {}
function foo({a: []}) {}
```
   
 -  ***correct***  

```javascript
var {a = {}} = foo;
var {a = []} = foo;
function foo({a = {}}) {}
function foo({a = []}) {}
```

==============================
### no-extra-label: 1
Không nên có các label không cần thiết.  


 - ***warning***  
 
```javascript
A: while (a) {
    break A;
}

B: for (let i = 0; i < 10; ++i) {
    break B;
}

C: switch (a) {
    case 0:
        break C;
}
```
   
 -  ***correct***  

```javascript
while (a) {
    break;
}

for (let i = 0; i < 10; ++i) {
    break;
}

switch (a) {
    case 0:
        break;
}

A: {
    break A;
}

B: while (a) {
    while (b) {
        break B;
    }
}

C: switch (a) {
    case 0:
        while (b) {
            break C;
        }
        break;
}
```

==============================
### no-eval: 2
Không được sử dụng hàm `eval`.  

 - ***incorrect***  
 
```javascript
var obj = { x: "foo" },
    key = "x",
    value = eval("obj." + key);

(0, eval)("var a = 0");

var foo = eval;
foo("var a = 0");

// This `this` is the global object.
this.eval("var a = 0");
```
   
 -  ***correct***  

```javascript
var obj = { x: "foo" },
    key = "x",
    value = obj[key];

class A {
    foo() {
        // This is a user-defined method.
        this.eval("var a = 0");
    }

    eval() {
    }
}
```

==============================
### no-extend-native: 1
Không nên modify  prototype được tạo trong các `object`.
 - ***incorrect***  
 
```javascript
Object.prototype.a = "a";
Object.defineProperty(Array.prototype, "times", { value: 999 });
```
   
 -  ***correct***  

```javascript
Object.prototype.a = "a";
```

==============================
### no-extra-bind: 1
Không nên sử dụng method bind() trong trường hợp không cần thiết.  

 - ***warning***  
 
```javascript
var x = function () {
    foo();
}.bind(bar);

var x = (() => {
    foo();
}).bind(bar);

var x = (() => {
    this.foo();
}).bind(bar);

var x = function () {
    (function () {
      this.foo();
    }());
}.bind(bar);

var x = function () {
    function foo() {
      this.bar();
    }
}.bind(baz);
```
   
 -  ***correct***  

```javascript
var x = function () {
    this.foo();
}.bind(bar);

var x = function (a) {
    return a + 1;
}.bind(foo, bar);
```

==============================
### no-fallthrough: 1

Cần có `break`, `return`, `throw` trong cấu trúc `switch case`.   Nếu không có thì phải comment rõ ràng. 


 - ***incorrect***  
 
```javascript
switch(foo) {
    case 1:
        doSomething();

    case 2:
        doSomething();
}
```
   
 -  ***correct***  

```javascript
switch(foo) {
    case 1:
        doSomething();
        break;

    case 2:
        doSomething();
}

function bar(foo) {
    switch(foo) {
        case 1:
            doSomething();
            return;

        case 2:
            doSomething();
    }
}

switch(foo) {
    case 1:
        doSomething();
        throw new Error("Boo!");

    case 2:
        doSomething();
}

switch(foo) {
    case 1:
    case 2:
        doSomething();
}

switch(foo) {
    case 1:
        doSomething();
        // falls through

    case 2:
        doSomething();
}
```

==============================
### no-floating-decimal: 2
Phải viết rõ ràng các số kiểu `float`.  

 - ***incorrect***  
 
```javascript
var num = .5;
var num = 2.;
var num = -.7;
```
   
 -  ***correct***  

```javascript
var num = 0.5;
var num = 2.0;
var num = -0.7;
```

==============================
### no-implied-eval: 2
Vì trong javascript có thể impliment `eval()` qua các hàm `setTimeout()`, `setInterval()` hoặc `execScript()` nên khi sử dụng các hàm này phải chú ý.  

 - ***incorrect***  
 
```javascript
setTimeout("alert('Hi!');", 100);

setInterval("alert('Hi!');", 100);

execScript("alert('Hi!')");

window.setTimeout("count = 5", 10);

window.setInterval("foo = bar", 10);
```
   
 -  ***correct***  

```javascript
setTimeout(function() {
    alert("Hi!");
}, 100);

setInterval(function() {
    alert("Hi!");
}, 100);
```

==============================
### no-invalid-this: 1  
Không sử dụng `this` không hợp lệ.  Tham khảo [tại đây](http://eslint.org/docs/rules/no-invalid-this)

==============================
### no-iterator: 1

Không nên sử dụng `__iterator__` property.  

 - ***warning***  
 
```javascript
Foo.prototype.__iterator__ = function() {
    return new FooIterator(this);
};

foo.__iterator__ = function () {};

foo["__iterator__"] = function () {};

```
   
 -  ***correct***  

```javascript
var __iterator__ = foo; // Not using the `__iterator__` property.
```

==============================
### no-lone-blocks: 2
Không được sử dụng `nested block`.   

 - ***incorrect***  
 
```javascript
{}

if (foo) {
    bar();
    {
        baz();
    }
}

function bar() {
    {
        baz();
    }
}

{
    function foo() {}
}

{
    aLabel: {
    }
}
```
   
 -  ***correct***  

```javascript
while (foo) {
    bar();
}

if (foo) {
    if (bar) {
        baz();
    }
}

function bar() {
    baz();
}

{
    let x = 1;
}

{
    const y = 1;
}

{
    class Foo {}
}

aLabel: {
}
```

==============================
### no-loop-func: 1

Không nên viết `function` trong các vòng lặp.  

 - ***warning***  
 
```javascript
for (var i=10; i; i--) {
    (function() { return i; })();
}

while(i) {
    var a = function() { return i; };
    a();
}

do {
    function a() { return i; };
    a();
} while (i);

let foo = 0;
for (let i=10; i; i--) {
    // Bad, function is referencing block scoped variable in the outer scope.
    var a = function() { return foo; };
    a();
}
```
   
 -  ***correct***  

```javascript
var a = function() {};

for (var i=10; i; i--) {
    a();
}

for (var i=10; i; i--) {
    var a = function() {}; // OK, no references to variables in the outer scopes.
    a();
}

for (let i=10; i; i--) {
    var a = function() { return i; }; // OK, all references are referring to block scoped variables in the loop.
    a();
}

var foo = 100;
for (let i=10; i; i--) {
    var a = function() { return foo; }; // OK, all references are referring to never modified variables.
    a();
}
//... no modifications of foo after this loop ...
```

==============================
### no-magic-numbers: 2
Không được sử dụng `magic number`.  


 - ***incorrect***  
 
```javascript
var dutyFreePrice = 100,
    finalPrice = dutyFreePrice + (dutyFreePrice * 0.25);
```
   
 -  ***correct***  

```javascript
var TAX = 0.25;

var dutyFreePrice = 100,
    finalPrice = dutyFreePrice + (dutyFreePrice * TAX);
```

==============================
### no-multi-spaces: 2
Không được có nhiều hơn 1 `space` gi ữa các kí tự.  

 - ***incorrect***  
 
```javascript
var a =  1;

if(foo   === "bar") {}

a <<  b

var arr = [1,  2];

a ?  b: c
```
   
 -  ***correct***  

```javascript
var a = 1;

if(foo === "bar") {}

a << b

var arr = [1, 2];

a ? b: c
```

==============================
### no-multi-str: 2
Không được có `multiline string`. Việc này thường xảy ra khi có kí tự `\` trước khi xuống dòng.  

 - ***incorrect***  
 
```javascript
var x = "Line 1 \
         Line 2";
```
   
 -  ***correct***  

```javascript
var x = "Line 1\n" +
        "Line 2";
```

==============================
### no-native-reassign: 1

 - ***incorrect***  
 
```javascript

```
   
 -  ***correct***  

```javascript

```

==============================
### no-new: 2
 
 Lúc khởi tạo object bằng new cần phải được định nghĩa biến rõ ràng.  
 
 - ***incorrect***  
 
```javascript
new Thing();
```
   
 -  ***correct***  

```javascript
var thing = new Thing();

Thing();
```

==============================
### no-new-func: 1
Không nên sử dụng new khi khai báo function.  

 - ***incorrect***  
 
```javascript
var x = new Function("a", "b", "return a + b");
var x = Function("a", "b", "return a + b");
```
   
 -  ***correct***  

```javascript
var x = function (a, b) {
    return a + b;
};
```

==============================
### no-new-wrappers: 1

Không nên sử dụng `new` khi khởi tạo `String`, `Number`, `Boolean`.  

 - ***incorrect***  
 
```javascript
var stringObject = new String("Hello world");
var numberObject = new Number(33);
var booleanObject = new Boolean(false);

var stringObject = new String;
var numberObject = new Number;
var booleanObject = new Boolean;
```
   
 -  ***correct***  

```javascript
var text = String(someValue);
var num = Number(someValue);

var object = new MyString();
```

==============================
### no-octal: 2
Không được sử dụng hệ bát phân.  

 - ***incorrect***  
 
```javascript
var num = 071;
var result = 5 + 07;
```
   
 -  ***correct***  

```javascript
var num  = "071";
```

==============================
### no-octal-escape: 1
Không được sử dụng kí tự thoát (escape sequence) là hệ bát phân.  

 - ***incorrect***  
 
```javascript
var foo = "Copyright \251";
```
   
 -  ***correct***  

```javascript
var foo = "Copyright \u00A9";   // unicode

var foo = "Copyright \xA9";     // hexadecimal
```

==============================
### no-redeclare: 1  
Không được khởi tạo lại một biến đã được khởi tạo trước đó trong cùng 1 scope.  

 - ***incorrect***  
 
```javascript
var a = 3;
var a = 10;
```
   
 -  ***correct***  

```javascript
var a = 3;
// ...
a = 10;
```

==============================
### no-return-assign: 2


Không gán gía trị lúc `return`.  

 - ***incorrect***  
 
```javascript
function doSomething() {
    return foo = bar + 2;
}

function doSomething() {
    return foo += 2;
}

function doSomething() {
    return (foo = bar + 2);
```
   
 -  ***correct***  

```javascript
function doSomething() {
    return foo == bar + 2;
}

function doSomething() {
    return foo === bar + 2;
}
```

==============================
### no-script-url: 2
Không được sử dụng `script url` kiểu `javascript:`   

 - ***incorrect***  
 
```javascript
location.href = "javascript:void(0)";
```
   

==============================
### no-self-compare: 2
Không được tự so sánh một biến với chính nó.  

 - ***incorrect***  
 
```javascript
var x = 10;
if (x === x) {
    x = 20;
}
```
   

==============================
### no-sequences: 1  
Không sử dụng dấu phấy như một toán tử. Nếu là `expression sequence` thì phải có đóng mở ngoặc.   
Tham khảo [tại đây](http://eslint.org/docs/rules/no-sequences)

 - ***incorrect***  
 
```javascript
foo = doSomething(), val;

0, eval("doSomething();");

do {} while (doSomething(), !!test);

for (; doSomething(), !!test; );

if (doSomething(), !!test);

switch (val = foo(), val) {}

while (val = foo(), val < 42);

with (doSomething(), val) {}
```
   
 -  ***correct***  

```javascript
foo = (doSomething(), val);

(0, eval)("doSomething();");

do {} while ((doSomething(), !!test));

for (i = 0, j = 10; i < j; i++, j--);

if ((doSomething(), !!test));

switch ((val = foo(), val)) {}

while ((val = foo(), val < 42));

// with ((doSomething(), val)) {}
```

==============================
### no-throw-literal: 2

 - ***incorrect***  
 
```javascript

```
   
 -  ***correct***  

```javascript

```

==============================
### no-unmodified-loop-condition: 2

 - ***incorrect***  
 
```javascript

```
   
 -  ***correct***  

```javascript

```

==============================
### no-unsafe-finally: 2
Không được có `return`, `throw`, `break`, `continue` trong `finally`.   

 - ***incorrect***  
 
```javascript
let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        return 3;
    }
};

let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        throw new Error;
    }
};
```
   
 -  ***correct***  

```javascript
let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        console.log("hola!");
    }
};

let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        let a = function() {
            return "hola!";
        }
    }
};
```

==============================
### no-unused-expressions: 2

Không được có các biểu thức không được sử dụng. Tham khảo [tại đây](http://eslint.org/docs/rules/no-unused-expressions).

==============================
### no-unused-labels: 1

Không nên có các `label` không được sử dụng.  

 - ***incorrect***  
 
```javascript
A: var foo = 0;

B: {
    foo();
}

C:
for (let i = 0; i < 10; ++i) {
    foo();
}
```
   
 -  ***correct***  

```javascript
A: {
    if (foo()) {
        break A;
    }
    bar();
}

B:
for (let i = 0; i < 10; ++i) {
    if (foo()) {
        break B;
    }
    bar();
}
```

==============================
### no-useless-concat: 2
Không được có các phép toán qúa đơn gianr, không mang nhiều ý nghĩa.  

 - ***incorrect***  
 
```javascript
var a = `some` + `string`;
var a = '1' + '0';
var a = '1' + `0`;
var a = `1` + '0';
var a = `1` + `0`;
```
   
 -  ***correct***  

```javascript
var c = a + b;
var c = '1' + a;
var a = 1 + '1';
var c = 1 - 2;
// when the string concatenation is multiline
var c = "foo" +
    "bar";
```

==============================
### no-with: 1  
Không nên sử dụng cấu trúc `with`.

 - ***warning***  
 
```javascript
with (point) {
    r = Math.sqrt(x * x + y * y); // is r a member of point?
}
```
   
 -  ***correct***  

```javascript
const r = ({x, y}) => Math.sqrt(x * x + y * y);
```

==============================
### radix: 1

Phải chú ý cơ số khi ép kiểu.  

 - ***warning***  
 
```javascript
var num = parseInt("071");

var num = parseInt(someValue);

var num = parseInt("071", "abc");

var num = parseInt();
```
   
 -  ***correct***  

```javascript
var num = parseInt("071", 10);

var num = parseInt("071", 8);

var num = parseFloat(someValue);
```

==============================
### wrap-iife: 2
Biểu thức function phải có đóng mở ngoặc.  

 - ***incorrect***  
 
```javascript
var x = function () { return { y: 1 };}(); // unwrapped
var x = (function () { return { y: 1 };}()); // wrapped call expression
```
   
 -  ***correct***  

```javascript
var x = (function () { return { y: 1 };})(); // wrapped function expression
```

==============================
### yoda: 2
Trong biểu thức so sánh, biến phải được đặt phía trước các gía trị.  

 - ***incorrect***  
 
```javascript
if ("red" === color) {
    // ...
}

if (true == flag) {
    // ...
}

if (5 > count) {
    // ...
}

if (-1 < str.indexOf(substr)) {
    // ...
}

if (0 <= x && x < 1) {
    // ...
}
```
   
 -  ***correct***  

```javascript
if (5 & value) {
    // ...
}

if (value === "red") {
    // ...
}
```

