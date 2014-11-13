PHP编码规则
-----------------------
目的：改善协作编码、代码质量。

文件字符编码
-----------------------
只允许：：UTF-8 without BOM

标签
-----------------------
只允许：`<?php ?>`和`<?= ?>`

只包含有PHP代码的文件，结束标签（"?>"）不允许存在。因为：
* PHP语法可以没有结束标记；
* 结束标签后面的所有内容都会输出（比如：用户不小心添加空格、换行符等），而header, setcookie, session_start这些函数动作之前是不能有输出的，否则会报“Header already sent”错误。

缩进
-----------------------
缩进由四个空格组成，禁止使用制表符TAB。

原因：避免给diffs, patches, svn history带来额外问题。

大括号
-----------------------
* 类、函数、方法：首尾大括号均独占一行。
* if、switch、closures： 首大括号非独占一行，尾大括号均独占一行。

行
-----------------------
* 每行代码少于80个字符，特殊情况下最多为120个字符。
* 行结束标志
    * 使用Unix系统的单个换行符LF（0x0A）。
    * 不要使用苹果操作系统的回车CR（0x0D）或Windows系统的回车换行CRLF（CarriageReturn LineFeed \r\n）组合（0x0D,0x0A）。
* PHP文件必须以一空行结尾。
* 非空行后面禁止尾随空格。
* 空行可用来分离代码块，以增加代码可读性。
* 一行只允许一个声明（statement）。

定义、使用
-----------------------
用文件及类分离定义和使用，不建议把两者混在一个文件中，利于代码复用。

* 定义：定义类、函数、常量等。
* 使用：输出、加载文件、修改配置文件、修改全局or静态变量、读写文件等。

```
<?php
// side effect: change ini settings
ini_set('error_reporting', E_ALL);

// side effect: loads a file
include "file.php";

// side effect: generates output
echo "<html>\n";
```

包含
-----------------------
* 无条件包含用：require_once，始终会去读取、包含文件。
* 有条件包含用：include_once，根据条件，有选择的去读取、包含文件。
* require_once和include_once是声明，不是函数，所以不需要圆括号。

命名空间（namespace）和引用（use）
-----------------------
PHP5.3以上，使用正式命名空间语法：
```
<?php
// PHP 5.3 and later:
namespace Vendor\Model;

class Foo {}
```

PHP5.2以下，使用伪命名空间方法，即以类名约定来模仿命名空间。
```
<?php
// PHP 5.2.x and earlier:
class Vendor_Model_Foo {}
```

* 命名空间声明后必须加一空行。
* 所有引用必须跟在命名空间声明后。
* 所有引用后必须加一空行。

```
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...
```

命名约定
-----------------------
### 目录名、文件名
* 目录名：Vendor/Model，依据命名空间名。
* 文件名：Foo.php，依据类名。

### 类名
首字母大写英文单词，下划线分隔符。

* PHP5.3以上：Foo
* PHP5.2以下：Vendor_Model_Foo

### 常量
全部大写英文单词，下划线分隔符。

必须在类中通过const定义为类常量，不推荐使用define定义全局常量。

PHP自带常量true、false、null，必须小写。

```
<?php
namespace Vendor\Model;

class Foo
{
    const VERSION = '1.0';
    const DATE_APPROVED = '2012-06-01';
}
```

### 函数和方法
驼峰命名法：总是以小写开头，当包含多个单词，每个单词的首字母必须大写。

* 方法约定：getFoo()、setFoo(value)、isFoo()（获取布尔值时使用）
* 全局函数：不鼓励，建议封装到静态类里。

```
function camelCase() {}
```

### 变量
驼峰命名法。

#### 普通变量
* 声明：以$开头；
* 引用：以$开头；

#### 属性
* 声明：以$开头；
* 引用：无需$；

```
protected $name; 
$this->name = "name";
```

字符串
-----------------------
* 普通字符串，用单引号声明。
* 普通字符串中含有双引号，就用单引号声明。
* 普通字符串中含有单引号，就用双引号声明。

```
$a = 'Example String';

$sql = "SELECT `id`, `name` from `people` WHERE `name`='Fred' OR `name`='Susan'";
```

含转义字符、变量替换的字符串，用双引号声明。
```
<!-- 不推荐 -->
$greeting = "Hello {$name}, welcome back!";
<!-- 推荐 -->
$greeting = "Hello $name, welcome back!";
```

字符串用 "." 操作符连接，在它的前后加上空格，可分多行写，字符串左对齐，以提高可读性。
```
$company = 'Zend' . ' ' . 'Technologies';

$sql = "SELECT `id`, `name` FROM `people` "
     . "WHERE `name` = 'Susan' "
     . "ORDER BY `name` ASC ";
```

数组
-----------------------
普通数组

```
$sampleArray = array(1, 2, 3, 'Zend', 'Studio');

$sampleArray = array(1, 2, 3, 'Zend', 'Studio',
                     $a, $b, $c,
                     56.44, $d, 500);
```

关联数组，鼓励分多行写

```
$sampleArray = array('firstKey'  => 'firstValue',
                     'secondKey' => 'secondValue');
```

extends和implements
-----------------------
* extends和implements必须跟类名在同一行上。
* 接口缩进4空格，一行1个接口名。

```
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

属性
-----------------------
* 所有属性必须明确指明封装性。
* 禁止使用var声明属性。
* 必须一行一个属性声明。
* 不要给属性名前缀下划线，来指明protected或private封装性。
* 直接访问public属性是允许的但不鼓励，最好使用访问器（set/get/is）。

```
<?php
namespace Vendor\Package;

class ClassName
{
    public $foo = null;
}
```

方法
-----------------------
* 所有方法必须明确指明封装性。
* 方法名后，圆括号前，禁止有空格。
* 首圆括号后，尾圆括号前，禁止有空格。
* 不要给方法名前缀下划线，来指明protected或private封装性。
* 函数用类封装，尽量避免使用全局函数。

```
<?php
namespace Vendor\Package;

class ClassName
{
    public function fooBarBaz($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
```

参数
-----------------------
* 参数分隔符逗号前不能有空格，逗号后必须有一个空格。
* 参数可分行写，缩进一次，一行一个参数。
* 尾圆括号和首大括号必须在同一独立行上，并以一个空格相隔。

```
<?php
namespace Vendor\Package;

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
```

abstract, final, and static
-----------------------
* abstract和final声明必须在封装性声明前。
* static声明必须在封装性声明后。

```
<?php
namespace Vendor\Package;

abstract class ClassName
{
    protected static $foo;

    abstract protected function zim();

    final public static function bar()
    {
        // method body
    }
}
```

方法、函数调用
-----------------------
* 方法or函数名和首圆括号之间禁止有空格。
* 首圆括号后禁止有空格，尾圆括号前禁止有空格。
* 参数分隔符逗号前不能有空格，逗号后必须有一个空格。
* 参数可分行写，缩进一次，一行一个参数。

```
<?php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
```

```
<?php
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
```

控制结构（Control Structures）
-----------------------
* 关键词后必须有一个空格，以区分函数调用。
* 首圆括号后禁止有空格，尾圆括号前禁止有空格。
* 尾圆括号和首大括号之间必须有一个空格。
* Body必须缩进一次。
* 尾大括号必须独占一行。

### if, elseif, else
建议使用elseif，非else if，鼓励使用多重圆括号以提高在复杂的条件中划分逻辑组合。

```
<?php
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
```

### switch, case
no break或return的case，需要注释指明。

```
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

### while, do while

```
<?php
while ($expr) {
    // structure body
}

<?php
do {
    // structure body;
} while ($expr);
```

### for

```
<?php
for ($i = 0; $i < 10; $i++) {
    // for body
}
```

### foreach

```
<?php
foreach ($iterable as $key => $value) {
    // foreach body
}
```

### try, catch

```
<?php
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
```

Closures
-----------------------
* function后必须有一个空格，use前后必须各有一个空格。
* 首大括号不独占一行，尾大括号独占一行。
* 带默认值的闭包参数必须在参数列表的最后。
```
<?php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
```

参数列表和变量列表可以分行写。
```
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

闭包作为参数被使用的情况下，以上闭包规则同样适用。
```
<?php
$foo->bar(
    $arg1,
    function ($arg2) use ($var1) {
        // body
    },
    $arg3
);
```

注释
-----------------------
使用[phpDocumentor](http://phpdoc.org/)格式。

### 文件
```
/**
 * 文件的简短描述
 *
 * 文件的详细描述（如果有的话）... ...
 *
 * LICENSE: 一些 license 信息
 *
 * @copyright  Copyright (c) 2005-2014 Zend Technologies USA Inc. (http://www.zend.com)
 * @license    http://framework.zend.com/license/3_0.txt   BSD License
 * @version    $Id:$
 * @link       http://framework.zend.com/package/PackageName
 * @since      File available since Release 1.5.0
*/
```

### 类
```
/**
 * 类的简述
 *
 * 类的详细描述 （如果有的话）... ...
 *
 * @copyright  Copyright (c) 2005-2014 Zend Technologies USA Inc. (http://www.zend.com)
 * @license    http://framework.zend.com/license/   BSD License
 * @version    Release: @package_version@
 * @link       http://framework.zend.com/package/PackageName
 * @since      Class available since Release 1.5.0
 * @deprecated Class deprecated in Release 2.0.0
 */
```

### 函数和方法
```
/**
 * This is description for function.
 *
 * @param string $arg1 the string to quote
 * @param int    $arg2 an integer of how many problems happened.
 *                     Indent to the description's starting point
 *                     for long ones.
 *
 * @return int the integer of the set mode used. FALSE if foo
 *             foo could not be set.
 * @throws exceptionclass [description]
 */
```

参考引用
-----------------------
* [PSR-1 Basic Coding Standard](http://www.php-fig.org/psr/psr-1/)
* [PSR-2 Coding Style Guide](http://www.php-fig.org/psr/psr-2/)
* [PSR-3 Logger Interface](http://www.php-fig.org/psr/psr-3/)
* [PSR-4 Autoloader](http://www.php-fig.org/psr/psr-4/)
* PSR(PHP Standards Recommendation)是PHP Framework Interop Group建立的标准，组内包含PHP业内大部分明星成员。
* [Zend Framework的编码标准](http://framework.zend.com/manual/1.12/zh/coding-standard.html)
* [PEAR的编码标准](pear.php.net/manual/en/standards.php)