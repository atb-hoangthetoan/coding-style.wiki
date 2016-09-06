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

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### indent: [2, 4, { 'SwitchCase': 1, 'VariableDeclarator': 1 }]  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### key-spacing: [1, { 'beforeColon': false, 'afterColon': true }]  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### keyword-spacing: [1, { 'before': true, 'after': true}]  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### max-len: [2, 120, 4]  
* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### max-statements-per-line: [2, { 'max': 1 }]  
* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### new-cap: [2, { 'newIsCap': true }]  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### new-parens: 2  

* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### newline-after-var: 2  
* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================

### newline-before-return: 2  
* **_incorrect_**  
```javascript

```  

* **_correct_**  
```javascript

```  
=============================
