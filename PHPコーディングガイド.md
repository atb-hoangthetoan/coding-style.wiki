
Bộ quy tắc này dựa trên và mở rộng từ [PSR-1](http://www.php-fig.org/psr/psr-1/), basic coding standard

## Mục lục
[Khái quát](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#1-kh%C3%A1i-qu%C3%A1t)  
[Namespace và Use](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#2-khai-b%C3%A1o-namespace-v%C3%A0-use)  
[Classes, Properties, Methods](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#3-classes-properties-v%C3%A0-methods)  
[Control Structures](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#4-control-structures)  
[Closures](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#5-closures)  
[Một số quy tắc khác](https://github.com/atb-hoangthetoan/coding-style/wiki/PHP-coding-style-guide#6-m%E1%BB%99t-s%E1%BB%91-quy-t%E1%BA%AFc-kh%C3%A1c)  

-------------------------------------------
1. 一般
----------

### 1.1 標準的なコーディング規約

[PSR-1](http://www.php-fig.org/psr/psr-1/) に準拠しなければなりません。

### 1.2 ファイル

全てのPHPファイルの改行コードは、LFでなければなりません。  

全てのPHPファイルは、最後に空行を入れなければなりません。  　

PHPだけが書かれたファイルについては、終了タグ「?>」を省略しなければなりません。

### 1.3. 行

行の長さに対してハードリミットがあってはいけません。

行の長さのソフトリミットは１２０文字を上限とします。 自動スタイルチェッカーはソフトリミットで警告しなければなりませんが、エラーを出してはいけません。

１行あたりの文字数が８０文字を超えるべきではありません。超えてしまう場合は８０文字以内の複数の行に分割するべきです。

行末に空白文字列を含んではいけません。

空行は読みやすさや関連するコードのまとまりを示すために適切に加えて構いません。

１行に複数のステートメントがあってはいけません。

### 1.4. インデント

インデントは４つのスペースとしなければなりません。タブによるインデントは用いてはなりません。

### 1.5. 予約語とTrue/False/Null

PHPの[予約語]は小文字で使用しなければなりません。

PHP定数であるtrue、falseそしてnullは小文字でなければなりません。

[予約語]: http://php.net/manual/en/reserved.keywords.php


2. 名前空間とuse演算子による定義
---------------------------------

名前空間の定義の後に空行が必要です。

use定義は、名前空間宣言の後でなければなりません。

定義ごとにuse演算子が必要です。

use定義のブロックの後には空行が必要です。

例:

```php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...

```


3. Classes, Properties, và Methods
-----------------------------------

Dấu mở ngoặc phải được viết cùng dòng với phần khai báo. Dấu đóng ngoặc phải được viết ở dòng sau của phần body.

### 3.1. Extends và Implements

Từ khoá `extends` và `implements` phải được viết cùng dòng với tên class.

```php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements \ArrayAccess, \Countable {
    // constants, properties, methods
}
```

Danh sách những interface được `implements` có thể được viết trên nhiều dòng, trong đó mỗi dòng theo sau được indent 1 lần.
Khi thực hiện việc đó thì tên interface đầu tiên phải được đặt trên 1 dòng mới, và mỗi dòng chỉ được phép chứa tên 1 interface.

```php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}
```

### 3.2. Properties

Tính Visibility phải được khai báo ở mọi properties.

Không được dùng từ khoá `var` để khai báo một property.

Trong một câu thì không được khai báo quá một property.

Tên property không nên được prefix bởi dấu gạch dưới `_` để biểu thị tính protected hay private.

Khai báo property giống như sau.

```php
<?php
namespace Vendor\Package;

class ClassName {
    public $foo = null;
}
```

### 3.3. Methods

Tên Method phải được viết dưới dạng `camelCase`. Tham khảo cách viết camelCase tại [camelCase](https://en.wikipedia.org/wiki/CamelCase).

Tên Method không nên được prefix bởi dấu gạch dưới `_` để biểu thị tính protected hay private.

Khi khai báo tên method thì không được để một khoảng trắng ở phía sau tên method.
Không được có khoảng trắng sau dấu mở ngoặc tròn, và không được có khoảng trắng phía trước dấu đóng ngoặc tròn.

Khai báo một hàm giống như sau. Chú ý đến vị trí của dấu ngặc đơn, dấu phẩy, khoảng trắng và dấu ngoặc nhọn.

```php
<?php
namespace Vendor\Package;

class ClassName {
    public function fooBarBaz($arg1, &$arg2, $arg3 = []) {
        // method body
    }
}
```

### 3.4. Method Arguments

Trong danh sách argument (đối số) thì không được có khoảng trắng trước mỗi dấu phẩy, và phải có một khoảng trắng
sau mỗi dấu phẩy.

Những arguments của Method mà có giá trị mặc định phải được đặt ở cuối của danh sách argument.

```php
<?php
namespace Vendor\Package;

class ClassName {
    public function foo($arg1, &$arg2, $arg3 = []) {
        // method body
    }
}
```

Danh sách argument có thể được tách thành nhiều dòng, trong đó mỗi dòng theo sau được indent một lần.
Khi làm vậy thì argument đầu tiên trong danh sách phải được đặt ở trên một dòng mới, và mỗi dòng chỉ được phép có một argument.

Khi mà danh sách argument được chia làm nhiều dòng, thì dấu đóng ngoặc tròn và dấu mở ngoặc nhọn phải được đặt cùng nhau
trên một dòng, với một khoảng trắng ở giữa.

```php
<?php
namespace Vendor\Package;

class ClassName {
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
```

### 3.5. `abstract`, `final`, và `static`

Khi được sử dụng, `abstract` và `final` phải được đặt trước phần khai báo visibility.

Khi được sử dụng, `static` phải được đặt sau phần khai báo visibility.

```php
<?php
namespace Vendor\Package;

abstract class ClassName {
    protected static $foo;

    abstract protected function zim();

    final public static function bar() {
        // method body
    }
}
```

### 3.6. Gọi Method và Function

Khi gọi một method hay một function, không được phép có khoảng trắng giữa tên của method hay function và dấu mở ngoặc tròn.
Không được phép có khoảng trắng sau dấu mở ngoặc tròn.
Và không được phép có khoảng trắng trước dấu đóng ngoặc tròn.
Trong danh sách argument, không được phép có khoảng trắng trước mỗi dấu phẩy,
và phải có một khoảng trắng sau mỗi dấu phẩy.

```php
<?php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
```

Danh sách argument có thể được tách ra thành nhiều dòng, trong đó mỗi dòng theo sau được indent một lần.
Khi làm như vậy thì argument đầu tiên phải được đặt trên một dòng mới, và mỗi dòng chỉ được phép chứa một argument.

```php
<?php
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
```

### 3.7. Constant
Constants của class phải được viết hoa toàn bộ và sử dụng gạch dưới ngăn cách giữa các từ. Ví dụ:

```php
<?php
namespace Vendor\Model;

class Foo {
    const VERSION = '7.7';
    const DATE_APPROVED = '2016-09-05';
}
```
4. Control Structures
---------------------

Những quy tắc chung khi viết Control Structures bao gồm:

- Phải có một khoảng trắng sau control structure keyword
- Không được có một khoảng trắng sau dấu mở ngoặc tròn
- Không được có một khoảng trắng trước dấu đóng ngoặc tròn
- Phải có một khoảng trắng sau đấu đóng ngoặc tròn và trước dấu mở ngoặc nhọn
- Phần thân của structure phải được indent một lần
- Dấu đóng ngoặc nhọn phải được đặt trên một dòng mới sau phần thân

Phần thân của mỗi structure phải được đặt trong dấu đóng mở ngoặc kép.

### 4.1. `if`, `elseif`, `else`

Một `if` structure được viết như sau.
Hãy chú ý đến vị trí của dấu ngoặc tròn, khoảng trắng, dấu ngoặc nhọn. `else` và `elseif` được đặt trên cùng một dòng
với dấu đóng ngoặc nhọn của phần body phía trước.

```php
<?php
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
```

Từ khoá `elseif` nên được dùng thay cho `else if`, để mọi control keywords chỉ là một từ đơn.
Chú ý, tránh sử dụng cấu trúc if else lồng nhau quá nhiều.

### 4.2. `switch`, `case`

Một `switch` structure được viết như sau.
Phần `case` phải được indent một lần so với `switch`, và `break` keyword (hay các keyword ngắt khác) phải được indent giống
với phần thân của `case`.
Phải có một comment kiểu như `// no break` nếu phần thân của `case` không trống, và được cố tình cho qua (không có break)

```php
<?php
switch ($expr) {
    case 0:
        echo 'First case, with a break';
        break;
    case 1:
        echo 'Second case, which falls through';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case, return instead of break';
        return;
    default:
        echo 'Default case';
        break;
}
```


### 4.3. `while`, `do while`

Chú ý: Hạn chế sử dụng cấu trúc `do while`, sử dụng `while do` hoặc làm cách khác nếu có thể.

Một câu lệnh `while` được viết như sau.

```php
<?php
while ($expr) {
    // structure body
}
```

Tương tự như vậy, một câu lệnh `do while` được viết như sau.
Hãy chú ý vào vị trí của dấu ngoặc tròn, khoảng trắng và dấu ngoặc nhọn.

```php
<?php
do {
    // structure body;
} while ($expr);
```

### 4.4. `for`

```php
<?php
for ($i = 0; $i < 10; $i++) {
    // for body
}
```

### 4.5. `foreach`

```php
<?php
foreach ($iterable as $key => $value) {
    // foreach body
}
```

### 4.6. `try`, `catch`

```php
<?php
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
```

5. Closures
-----------

Closures phải được định nghĩa mới một khoảng trắng phía sau keywork `function`, và một khoảng trắng ở phía trước cũng
như phía sau của keywork `use`.

Dấu mở ngoặc ngọn phải được đặt ở cùng dòng, và dấu đóng ngoặc nhọn phải được đặt ở một dòng mời phía sau phần thân.

Không được phép có một khoảng trắng ở phía sau dấu mở ngoặc tròn của phần khai báo danh sách argument hay variable,
và không được phép có một khoảng trắng ở phía trước dấu đóng ngoặc tròn của phần khai báo danh sách argument hay variable.

Trong danh sách arugment hay variable, không được phép có khoảng trắng trước mỗi dấu phẩy, và phải có một khoảng trắng
phía sau mỗi dấu phẩy.

Arguments của Closure mà có giá trị mặc định thì phải được đặt ở cuối của danh sách argument.

Cách định nghĩa một closure trông như sau.

A closure declaration looks like the following.
Hãy chú ý vào vị trí của dấu ngoặc tròn, dấu phẩy, khoảng trắng và dấu ngoặc nhọn.

```php
<?php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
```

Danh sách argument và danh sách variable có thể được tách ra làm nhiều dòng, trong đó mỗi dòng theo sau được indent
một lần. Khi làm như vậy thì argument hay variable đầu tiên phải được đặt ở trên một dòng mới, và mỗi dòng chỉ được phép
chứa một argument hay một variable.

Khi mà kết thúc của danh sách (kể cả arguments hay variables) được chia thành nhiều dòng,
thì dấu đóng ngoặc tròn và dấu mở ngoặc nhọn phải được đặt cùng nhau trên một dòng, với một khoảng trắng ở giữa.

Dưới đây là những ví dụ về các closures có và không có danh sách argument hay variable được chia thành nhiều dòng.

```php
<?php
$longArgs_noVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) {
   // body
};

$noArgs_longVars = function () use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};

$longArgs_longVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};

$longArgs_shortVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use ($var1) {
   // body
};

$shortArgs_longVars = function ($arg) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};
```

Chú ý rằng những quy tắc trên còn được áp dụng khi một closure được sử dụng trục tiếp như một argument trong một lời gọi
hàm hay method.

```php
<?php
$foo->bar(
    $arg1,
    function ($arg2) use ($var1) {
        // body
    },
    $arg3
);
```


6. Một số quy tắc khác
--------------

- Sử dụng `.` thay cho `/` để phân cách đường dẫn.

```php
<?php
AAFW::import('jp.aainc.aafw.base.aafwPOSTActionBase');

```
- câu lệnh `if` dù chỉ có một dòng vẫn phải có dấu đóng mở ngoặc và xuống dòng. Ví dụ:

```php
<?php
 if (true) {
    return true;
 }

```

- các ký tự gán `=`, `=>` nên để thẳng hàng.

```php
<?php
 $result = [
       "entries"  => $entries,
       "page"     => $this->page,
       "count"    => $this->count,
       "has_next" => $has_next,
 ];

```
- các method phức tạp, khó hiểu nên bổ sung comment.

- hạn chế sử dụng toán tử 3 ngôi `?:` mà nên thay bằng `if else`.