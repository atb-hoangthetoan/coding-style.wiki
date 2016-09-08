### array-bracket-spacing: 2  

Không được có khoảng trắng sau dấu mở ngoặc và trước dấu đóng ngoặc khi khai báo `array`.  

* **_incorrect_**  
```javascript
var arr = [ 'foo', 'bar' ];
var arr = ['foo', 'bar' ];
var arr = [ ['foo'], 'bar'];
var arr = [[ 'foo' ], 'bar'];
var arr = [ 'foo',
  'bar'
];
var [ x, y ] = z;
var [ x,y ] = z;
var [ x, ...y ] = z;
var [ ,,x, ] = z;
```  

* **_correct_**  
```javascript
var arr = [];
var arr = ['foo', 'bar', 'baz'];
var arr = [['foo'], 'bar', 'baz'];
var arr = [
  'foo',
  'bar',
  'baz'
];
var arr = ['foo',
  'bar'
];
var arr = [
  'foo',
  'bar'];

var [x, y] = z;
var [x,y] = z;
var [x, ...y] = z;
var [,,x,] = z;
```  
=============================
### block-spacing: 2

Nếu các `block` chỉ có 1 dòng thì phải có khoảng trắng sau dấu mở ngoặc và trước dấu đóng ngoặc.  

* **_incorrect_**  
```javascript
function foo() {return true;}
if (foo) { bar = 0;}
```  

* **_correct_**  
```javascript
function foo() { return true; }
if (foo) { bar = 0; }
```  
=============================
### brace-style: [2, '1tbs']

Sử dụng chuẩn `1tbs` khi viết các `block`.  


* **_incorrect_**  
```javascript
function foo()
{
  return true;
}

if (foo)
{
  bar();
}

try
{
  somethingRisky();
} catch(e)
{
  handleError();
}

if (foo) {
  bar();
}
else {
  baz();
}
```  

* **_correct_**  
```javascript
function foo() {
  return true;
}

if (foo) {
  bar();
}

if (foo) {
  bar();
} else {
  baz();
}

try {
  somethingRisky();
} catch(e) {
  handleError();
}

// when there are no braces, there are no problems
if (foo) bar();
else if (baz) boom();
```  
=============================

### comma-spacing: 2
Đối với các dấu phẩy ngăn cách các biến, phải có khoảng trắng phía sau nhưng không được có khoảng trắng phía trước.  

* **_incorrect_**  
```javascript
var foo = 1 ,bar = 2;
var arr = [1 , 2];
var obj = {"foo": "bar" ,"baz": "qur"};
foo(a ,b);
new Foo(a ,b);
function foo(a ,b){}
a ,b
```  

* **_correct_**  
```javascript
var foo = 1, bar = 2
    , baz = 3;
var arr = [1, 2];
var arr = [1,, 3]
var obj = {"foo": "bar", "baz": "qur"};
foo(a, b);
new Foo(a, b);
function foo(a, b){}
a, b
```  
=============================

### comma-style: [2, 'last']  

Dấu phấy phải được đặt ở cuối dòng trước khi xuống dòng.  


* **_incorrect_**  
```javascript
var foo = 1
,
bar = 2;

var foo = 1
  , bar = 2;

var foo = ["apples"
           , "oranges"];

function bar() {
    return {
        "a": 1
        ,"b:": 2
    };
}
```  

* **_correct_**  
```javascript
var foo = 1, bar = 2;

var foo = 1,
    bar = 2;

var foo = ["apples",
           "oranges"];

function bar() {
    return {
        "a": 1,
        "b:": 2
    };
}
```  
=============================  

### computed-property-spacing: [2, 'never']  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================  

### consistent-this: 2  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### eol-last: 2  

Phải có một dòng trống khi kết thúc file.  

=============================

### indent: [2, 4]  

Mỗi `ident` sử dụng 4 `spaces`.  



* **_incorrect_**  
```javascript
if (a) {
  b=c;
  function foo(d) {
    e=f;
  }
}
```  

* **_correct_**  
```javascript
if (a) {
    b=c;
    function foo(d) {
        e=f;
    }
}
```  
=============================

### key-spacing: 1

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### keyword-spacing: 2  

Phải có khoảng trắng phía sau mỗi `keyword`.  
* **_incorrect_**  
```javascript
if(foo) {
    //...
} else if(bar) {
    //...
} else{
    //...
}
```  

* **_correct_**  
```javascript
if (foo) {
    //...
} else if (bar) {
    //...
} else {
    //...
}

```  
=============================

### max-len: [2, 120, 4]  

Mỗi dòng được phép sử dụng tối đa 120 kí tự.  
 1 `tab` bằng 4 `spaces`.

=============================

### max-statements-per-line: [2, { 'max': 1 }]  

Mỗi dòng chỉ được phép có 1 câu lệnh.  

* **_incorrect_**  
```javascript
var bar; var baz;
if (condition) { bar = 1; }
for (var i = 0; i < length; ++i) { bar = 1; }
switch (discriminant) { default: break; }
function foo() { bar = 1; }
var foo = function foo() { bar = 1; };
(function foo() { bar = 1; })();
```  

* **_correct_**  
```javascript
var bar, baz;
if (condition) bar = 1;
for (var i = 0; i < length; ++i);
switch (discriminant) { default: }
function foo() { }
var foo = function foo() { };
(function foo() { })();
```  
=============================

### new-cap: [2, { 'newIsCap': true }]  

Tên khởi tạo phải bắt đầu bằng chữ in hoa.  

* **_incorrect_**  
```javascript
var friend = new person();
```  

* **_correct_**  
```javascript
var friend = new Person();
```  
=============================

### new-parens: 2  

Phải có dấu đóng mở ngoặc lúc khởi tạo object.  

* **_incorrect_**  
```javascript
var person = new Person;
```  

* **_correct_**  
```javascript
var person = new Person();
```  
=============================

### newline-after-var: 2  

Phải có dòng trống sau khi khai báo `var`.  
* **_incorrect_**  
```javascript
var greet = "hello,",
    name = "world";
console.log(greet, name);
```  

* **_correct_**  
```javascript
var greet = "hello,",
    name = "world";

console.log(greet, name);
```  
=============================

### newline-before-return: 2  

Phải có dòng trống trước khi `return`.  
* **_incorrect_**  
```javascript
function foo(bar) {
    if (!bar) {
        return;
    }
    return bar;
}
```  

* **_correct_**  
```javascript
function foo(bar) {
    if (!bar) {
        return;
    }

    return bar;
}  
```  
============================  
  
### no-lonely-if: 2  
Không được sử dụng cấu trúc `if` lồng nhau nếu có thể sử dụng `esle if`.
* **_incorrect_**  

```javascript
  if (condition) {
    // ...
} else {
    if (anotherCondition) {
        // ...
    }
}

if (condition) {
    // ...
} else {
    if (anotherCondition) {
        // ...
    } else {
        // ...
    }
}
```  
*  **_correct_**  
```javascript
  if (condition) {
    // ...
} else if (anotherCondition) {
    // ...
}

if (condition) {
    // ...
} else if (anotherCondition) {
    // ...
} else {
    // ...
}

if (condition) {
    // ...
} else {
    if (anotherCondition) {
        // ...
    }
    doSomething();
}
```  
============================  
### no-mixed-spaces-and-tabs: 2  
Không được dùng cả `space` và `tab` cùng lúc để ident.  

* **_incorrect_**  
```javascript
  function add(x, y) {
// --->..return x + y;

      return x + y;
}

function main() {
// --->var x = 5,
// --->....y = 7;

    var x = 5,
        y = 7;
}
```  
*  **_correct_**  
```javascript
  function add(x, y) {
// --->return x + y;
    return x + y;
}
```  
============================  
### no-multiple-empty-lines: 1  
Không nên để nhiều dòng trống.  

============================  
### no-nested-ternary: 2  
Không được sử dụng toán tử 3 ngôi lồng nhau. Nên sử dụng `if else` để thay thế.  

* **_incorrect_**  
```javascript
 var thing = foo ? bar : baz === qux ? quxx : foobar;

foo ? baz === qux ? quxx() : foobar() : bar();
```  
*  **_correct_**  
```javascript
var thing = foo ? bar : foobar;

var thing;

if (foo) {
  thing = bar;
} else if (baz === qux) {
  thing = quxx;
} else {
  thing = foobar;
}
```  
============================  
### no-new-object: 1  

Tránh sử dụng `Object` constructor.  

* **_incorrect_**  
```javascript
var myObject = new Object();
var myObject = new Object;
```  
*  **_correct_**  
```javascript
var myObject = new CustomObject();
var myObject = {};
```  
============================  
### no-spaced-func: 1  
Không được có khoảng trắng giữa tên hàm và dấu mở ngoặc lúc gọi hàm.  

* **_incorrect_**  
```javascript
fn ()
fn
()
```  
*  **_correct_**  
```javascript
  fn()
```  
============================  
### no-trailing-spaces: 2  
Không được có khoẳng trắng khi kết thúc file.

* **_incorrect_**  
```javascript
var foo = 0;//•••••
var baz = 5;//••
//•••••
```  
*  **_correct_**  
```javascript
var foo = 0;
var baz = 5;
```  
============================  
### no-underscore-dangle: 1  
Tránh sử dụng dấu gạch dưới `_` lúc định danh.

* **_incorrect_**  
```javascript
var foo_;
var __proto__ = {};
foo._bar();
```  
*  **_correct_**  
```javascript
var _ = require('underscore');
var obj = _.contains(items, item);
obj.__proto__ = {};
var file = __filename;
```  


============================  
### no-unneeded-ternary: 1  
Tránh sử dụng toán tử 3 ngôi nếu không cần thiết.  

* **_incorrect_**  
```javascript
// Bad
var isYes = answer === 1 ? true : false;

// Good
var isYes = answer === 1;


// Bad
var isNo = answer === 1 ? false : true;

// Good
var isNo = answer !== 1;  

// Bad
var foo = bar ? bar : 1;

// Good
var foo = bar || 1;
```  

============================  
### no-whitespace-before-property: 1  

Không nên có các khoảng trước hoặc sau các dấu chấm hay dấu mở đóng ngoặc nếu chúng ở trên cùng một dòng.  

* **_incorrect_**  
```javascript
foo [bar]

foo. bar

foo .bar

foo. bar. baz

foo. bar()
  .baz()

foo
  .bar(). baz()
```  
*  **_correct_**  
```javascript
foo.bar

foo[bar]

foo[ bar ]

foo.bar.baz

foo
  .bar().baz()

foo
  .bar()
  .baz()

foo.
  bar().
  baz()
```  

============================  
### object-curly-spacing: 2   
Không được khoảng trắng sau dấu mở ngoặc hoặc trước dấu đóng ngoặc trong các câu lệnh `import`, `export`, `array`, `object`.  

* **_incorrect_**  
```javascript
var obj = { 'foo': 'bar' };
var obj = {'foo': 'bar' };
var obj = { baz: {'foo': 'qux'}, bar};
var obj = {baz: { 'foo': 'qux'}, bar};
var {x } = y;
import { foo } from 'bar';
```  
*  **_correct_**  
```javascript
var obj = {'foo': 'bar'};
var obj = {'foo': {'bar': 'baz'}, 'qux': 'quxx'};
var obj = {
  'foo': 'bar'
};
var obj = {'foo': 'bar'
};
var obj = {
  'foo':'bar'};
var obj = {};
var {x} = y;
import {foo} from 'bar';
```  
============================  
### one-var-declaration-per-line: 2  
Các biến không được phép khởi tạo trên cùng một dòng trong câu lệnh var. Phải xuống dòng khi khai báo biến mới.

* **_incorrect_**  
```javascript
var a, b;
let a, b = 0;
const a = 0, b = 0;
```  
*  **_correct_**  
```javascript
var a,
    b;

let a,
    b = 0;
```  
============================  
### padded-blocks: 1  

Không nên có dòng trắng trong các block.  

* **_incorrect_**  
```javascript
if (a) {

    b();

}

if (a)
{

    b();

}

if (a) {

    // comment
    b();

}
```  
*  **_correct_**   

```javascript
if (a) {
    b();
}

if (a) { b(); }

if (a)
{
    b();
}

if (a) {

    b();
}
```  
============================  
### quote-props: 2  

Phải có nháy kép khi khai báo `property`.

* **_incorrect_**  
```javascript
var object1 = {
    property: true
};

```  
*  **_correct_**  
```javascript
var object2 = {
    "property": true
};
```  
============================  
### semi-spacing: 2  
Phải có khoảng trắng phía sau dấu `;` nhưng không được có khoảng trắng ở phía trước.
* **_incorrect_**  
```javascript
var foo ;
var foo;var bar;
throw new Error("error") ;
while (a) { break ; }
for (i = 0 ; i < 10 ; i++) {}
for (i = 0;i < 10;i++) {}
```  
*  **_correct_**  

```javascript
var foo;
var foo; var bar;
throw new Error("error");
while (a) { break; }
for (i = 0; i < 10; i++) {}
for (;;) {}
if (true) {;}
;foo();
```  
============================  
### semi: 2  
Bắt buộc phải có dấu `;` cuối mỗi câu lệnh.  
* **_incorrect_**  
```javascript
 var name = "ESLint"

object.method = function() {
    // ...
}
```  
*  **_correct_**  
```javascript
 var name = "ESLint";

object.method = function() {
    // ...
};
```  
============================  
### space-before-blocks: 2  

Luôn phải có khoảng trắng trước mỗi `block`.
* **_incorrect_**  
```javascript
  if (a){
    b();
}

function a(){}

for (;;){
    b();
}

try{} catch(a){}

class Foo{
  constructor(){}
}
```  
*  **_correct_**  
```javascript
 if (a) {
    b();
}

function a() {}

for (;;) {
    b();
}

try {} catch(a) {}
```  
============================  
### space-before-function-paren: 2  
* **_incorrect_**  
 ```javascript
  
```  
*  **_correct_**  
 ```javascript
  
```  
============================  
### space-in-parens: 2  
Không được có khoảng trắng phía trước dấu đóng ngoặc và phía sau dấu mở ngoặc.  

* **_incorrect_**  
```javascript
foo( 'bar');
foo('bar' );
foo( 'bar' );

var foo = ( 1 + 2 ) * 3;
( function () { return 'bar'; }() );
```  
*  **_correct_**  
```javascript
foo();
foo('bar');
var foo = (1 + 2) * 3;
(function () { return 'bar'; }());
```  
============================  
### space-infix-ops: 2  
Phải có khoảng trắng giữa các toán hạng và các toán tử.   

* **_incorrect_**  
```javascript
a+b

a+ b

a +b

a?b:c

const a={b:1};

var {a=0}=bar;

function foo(a=0) { }
```  
*  **_correct_**  
```javascript
 a + b

a       + b

a ? b : c

const a = {b:1};

var {a = 0} = bar;

function foo(a = 0) { }
```  
============================  
### space-unary-ops: 2  

* **_incorrect_**  
```javascript
  
```  
*  **_correct_**  
```javascript
  
```  
============================  
### wrap-regex  
Phải có dấu `(` `)` để ngăn cách regular expression với các thành phần khác.  

* **_incorrect_**  
```javascript
 function a() {
    return /foo/.test("bar");
}
```  
*  **_correct_**  
```javascript
 function a() {
    return (/foo/).test("bar");
}
```  
============================  

