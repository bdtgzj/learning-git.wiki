JavaScript编码规则
-----------------------
目的：改善协作编码、代码质量。

var
=======================
声明变量必须用var。

防止变量变为全局变量，污染全局环境。

常量
=======================
基本类型number、string、boolean是常量值。

### 命名
NAMES_LIKE_THIS

全部大写暗示着常量，相当于@const NAMES_LIKE_THIS。

```
/**
 * Request timeout in milliseconds.
 * @type {number}
 */
goog.example.TIMEOUT_IN_MILLISECONDS = 60;
```

### @const声明常量指针
@const声明的变量or属性，不可变。

@const声明的方法，不能被自雷重载。

@const声明的构造函数，不能被继承。（类似于java的final）

### @const和const
一致的，只不过IE不支持const，所以不要使用const来声明常量。

封号
=======================
语句末尾必须加封号。

防止意外错误。

### 函数和封号
函数表达式末尾需要加封号，函数声明末尾不需要加封号。

```
var foo = function() {
  return true;
};

function foo() {
  return true;
}

-1 == resultOfOperation(); || die();
```

### 易错
```
var x = {
  'i': 1,
  'j': 2
}

(function() {

})()
```

嵌套函数
=======================
很好，很强大。

代码块中声明函数
=======================
虽然大多数脚本引擎支持，但是ECMAScript标准不支持，ECMAScript支持在脚本or函数中声明函数；

```
<!-- 不推荐 -->
if (x) {
  function foo() {}
}
<!-- 推荐 -->
if (x) {
  var foo = function() {};
}
```

异常
=======================
不需要自定义异常。

注意异步函数调用后的异常捕获。

标准API
=======================
尽量使用标准API，利于移植（portability）、兼容（compatibility）。

```
<!-- 不推荐 -->
string[3]
<!-- 推荐 -->
string.charAt(3)
```

封装基本类型为对象
=======================
禁止。因为会引起混乱。

```
var x = new Boolean(false);
if (x) {
  console.log('hi'); // 会运行，跟预期不一，因为x是对象，为true。
}
```

多级原型继承
=======================
不推荐。因为容易出错，建议用第三方API，如：goog.inherits()。

```
function D() {
  goog.base(this)
}
goog.inherits(D, B);

D.prototype.method = function() {
  ...
};
```

参考引用
=======================
* [Google JavaScript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)
