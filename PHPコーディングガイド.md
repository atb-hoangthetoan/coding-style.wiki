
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


3. クラス、プロパティ及びメソッド
-----------------------------------

Dấu mở ngoặc phải được viết cùng dòng với phần khai báo. Dấu đóng ngoặc phải được viết ở dòng sau của phần body.

### 3.1. ExtendsとImplements

extendsとimplementsは、クラス名と同じ行で定義されなけれなりません。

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

implements定義は、インデントにより揃えることで、複数行に分割しても構いません。 その際、最初の定義も次の行からはじめるものとし、１行に１つのインターフェイスを定義しなければなりません。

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

### 3.2. プロパティ

アクセス修飾子は、全てのプロパティに定義しなければなりません。

プロパティ定義に、varは使用してはいけません。

ステートメントあたりに複数のプロパティ定義があってはなりません。

プロパティ名に、protectedまたはprivateを示すためにシングルアンダースコアを使用すべきではありません。

具体的なプロパティ定義は下記のようになります。

```php
<?php
namespace Vendor\Package;

class ClassName {
    public $foo = null;
}
```

### 3.3. メソッド

メソッド名はcamelCase記法で定義しなければなりません。

アクセス修飾子は、全てのメソッドに定義しなければなりません。

メソッド名に、protectedまたはprivateを示すためにシングルアンダースコアを使用すべきではありません。

メソッド名の後ろにスペースを使用してはいけません。 開き括弧は次の行に記述しなければなりません。また閉じ括弧は本文最後の次の行に記述しなければなりません。 開き括弧の後ろや、閉じ括弧の前にスペースがあってはいけません。

メソッド定義は下記のようになります。 括弧、カンマ、スペースの位置に注意してください。

```php
<?php
namespace Vendor\Package;

class ClassName {
    public function fooBarBaz($arg1, &$arg2, $arg3 = []) {
        // method body
    }
}
```

### 3.4. メソッドの引数

引数リストでは、それぞれのカンマの前にスペースがあってはいけません。 また各カンマの後ろには１スペースおかなければなりません。

デフォルト値を持つ引数は、引数リストの最後に配置しなければなりません。

```php
<?php
namespace Vendor\Package;

class ClassName {
    public function foo($arg1, &$arg2, $arg3 = []) {
        // method body
    }
}
```

引数リストは、インデントにより揃えることで、複数行に分割しても構いません。 その際、最初の定義も次の行からはじめるものとし、１行に１つの引数を定義しなければなりません。

引数リストを複数行の分割配置としている場合、閉じ括弧と開き中括弧の間にはスペースを含め同じ行に配置する必要があります。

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

### 3.5. `abstract`, `final`, and `static`

abstractとfinalはアクセス修飾子の前に定義しなければなりません。

staticはアクセス修飾子の後に定義しなければなりません。  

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

### 3.6. メソッド及び関数の呼び出し

メソッドや関数の呼び出し時は、メソッドや関数名と開き括弧の間にスペースがあってはなりません。 また開き括弧の後や、閉じ括弧の前にスペースがあってもいけません。 引数リストの前にスペースがあってはなりませんが、各カンマの後に１スペースが必要です。

```php
<?php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
```

引数リストは、インデントにより揃えることで、複数行に分割しても構いません。 その際、最初の定義も次の行からはじめるものとし、１行に１つの引数を定義しなければなりません。


```php
<?php
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
```

### 3.7. 定数
クラス定数は総じてアンダースコア文字を区切り文字として大文字で定義しなければなりません。 例:  

```php
<?php
namespace Vendor\Model;

class Foo {
    const VERSION = '7.7';
    const DATE_APPROVED = '2016-09-05';
}
```
4. 制御構造
---------------------

制御構造の一般的なスタイルルールや下記の通りです。

* 制御構造キーワードの後には１スペースを設けなければなりません。
* 開き括弧の後にスペースを配置してはなりません。
* 閉じ括弧の前にスペースを配置すべきではありません。
* 開き括弧と閉じ中括弧の間にはスペースを挟まなければなりません。
* 構造本文は１インデント下げなければなりません。
* 閉じ括弧は構造本文の後に改行して配置しなければなりません。  
各構造本文は、中括弧で囲わなければなりません。 これは構造の見え方を標準化し、追加実装等が発生した際のエラーを抑えます。


### 4.1. `if`, `elseif`, `else`

if制御について例えば下記のようになります。 括弧、スペースの位置に注意してください。elseやelseifの前後括弧は同じ行に配置されます。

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

全てのキーワードが１単語に見えるように、else ifではなくelseifを使うべきです。  

### 4.2. `switch`, `case`

switch制御は下記のようになります。 括弧、スペースの位置に注意してください。 case文はswitchからインデントし、break（またはその他の終端キーワード）は、case内本文と同じレベルのインデントで揃えなければなりません。 また意図的に処理スルーさせる場合は「// no break」等、コメントしなければなりません。  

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

while文は下記のようになります。 括弧、スペースの位置に注意してください。


```php
<?php
while ($expr) {
    // structure body
}
```  

同様に、do while文は下記のようになります。 括弧、スペースの位置に注意してください。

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

クロージャは、functionキーワードの後にスペースを、useキーワードの前後にスペースが必要です。

開き括弧は同じ行に記述しなければなりません。また閉じ括弧は本文最後の次の行に記述しなければなりません。

引数または変数リストの開き括弧の後にスペースがあってはなりません。 また閉じ括弧の前にスペースがあってもなりません。

引数または変数リストの前にスペースがあってはなりませんが、各カンマの後に１スペースが必要です。

デフォルト値を持つ引数は、引数リストの最後に配置しなければなりません。

クロージャ定義は下記のようになります。 括弧、スペースの位置に注意してください。


```php
<?php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
```

引数または変数リストは、インデントにより揃えることで、複数行に分割しても構いません。 その際、最初の定義も次の行からはじめるものとし、１行に１つの引数または変数を定義しなければなりません。

引数または変数リストを複数行の分割配置としている場合、閉じ括弧と開き中括弧の間にはスペースを含め同じ行に配置する必要があります。

引数リストが無く、及び変数リストが複数行に渡る場合のクロージャ実装は下記のようになります。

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

引数として、クロージャが関数またはメソッドに直接使用される場合もまた、ルールが適用されることに注意してください。  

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