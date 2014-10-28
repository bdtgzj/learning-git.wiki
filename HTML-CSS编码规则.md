HTML/CSS编码规则
-----------------------
目的：改善协作编码、代码质量。

HTML/CSS通用样式规则
=======================
### 忽略协议
忽略资源（图片及其他多媒体、样式表、脚本）URL的协议部分（http:, https:），变绝对URL为相对URL，好处：
* 解耦资源依赖协议类型
* 文件变小
```
<!-- 不推荐 -->
<script src="http://www.url.com/js/resource.js"></script>
<!-- 推荐 -->
<script src="//http://www.url.com/js/resource.js"></script>
```
```
/* 不推荐 */
.class {
  background: url(http://www.url.com/images/example);
}
/* 推荐 */
.class {
  background: url(//www.url.com/images/example);
}
```

HTML/CSS通用格式规则
=======================
### 缩进
使用2个空格，而不使用tab
```
<ul>
  <li>Fantastic<li>
  <li>Great<li>
</ul>
```
```
.class {
  color: blue;
}
```

### 大小写
全部使用小写，适用于HTML元素名、属性名、属性值，CSS选择器名、属性名、属性值；
```
<!-- 不推荐 -->
<A HREF="/">Home</A>
<!-- 推荐 -->
<img src="google.png" alt="Google">
```
```
/* 不推荐 */
color: #E5E5E5;
/* 推荐 */
color: #e5e5e5;
```

### 尾随空格
删除尾随空格，因为是不需要的，而且会在做diff的时候，使diff结果复杂化。
```
<!-- 不推荐 -->
<p>What?_
<!-- 推荐 -->
<p>Yes please.
```
```
/* 不推荐 */
color: #E5E5E5;__
/* 推荐 */
color: #e5e5e5;
```

HTML/CSS通用Meta规则
=======================
### 编码
* 文件字符编码采用UTF-8(no BOM)
* HTML字符集编码语义指定`<meta charset="utf-8">`
* 不要指定CSS编码方式，因为默认就是UTF-8

HTML样式规则
=======================
### 文档类型
使用HTML5文档类型：`<!DOCTYPE html>`

使用HTML(MIME内容类型text/html)，不要使用XHTML(MIME内容类型application/xhtml+xml).
```
<!-- 不推荐 -->
<br />
<!-- 推荐 -->
<br>
```

### HTML合法性
使用合法的HTML标签，不使用将废弃的HTML标签，比如：不要使用在HTML5中不支持的`<font>`标签，而使用CSS来替代。

HTML合法性测试工具：[W3C HTML validator](validator.w3.org/nu/)

### 标签语义
根据语义来使用标签，利于可访问性、复用性、高效性，比如：布局用div，不要用table；文章段落用p，不要用div等等。

```
<!-- 不推荐 -->
<div onclick="goToRecommendations();">All recommendations</div>
<!-- 推荐 -->
<a href="recommendations/">All recommendations</a>
```

### 多媒体描述内容
给多媒体添加多媒体描述内容，利于SEO、错误冗余、可访问性。
* image 提供alt属性内容
* video和audio 提供描述性元素
* canvas

```
<!-- 不推荐 -->
<img src="spreadsheet.png">
<!-- 推荐 -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

### 关注点分离
保持结构（HTML标记）、外观（CSS样式）、行为（脚本）严格分离，并最小化三者的相互作用。利于维护、扩展。
* 结构代码：全部写到HTML文件中
* 外观代码：全部写到CSS文件中
* 行为代码：全部写到JS文件中

### 实体引用（HTML转义字符）
普通字符不要使用实体引用，HTML保留字符（如：<、>、&）、不可视字符（如：空格）使用实体引用。

### 可选标签
省略可选的标签？可以减小文件尺寸、增加代码可读性。

[HTML5 specification](http://www.whatwg.org/specs/web-apps/current-work/multipage/syntax.html#syntax-tag-omission)定义了哪些标签是可以被省略的。

基于一致性和简单的原则，最好是省略所有的可选标签，而不只是一两个。

```
<!-- 不推荐 -->
<!DOCTYPE html>
<html>
  <head>
    <title>Spending money, spending bytes</title>
  </head>
  <body>
    <p>Sic.</p>
  </body>
</html>
<!-- 推荐 -->
<!DOCTYPE html>
<title>Saving money, saving bytes</title>
<p>Qed.
```

### 引用资源内容类型（type属性）
不要使用CSS、JS资源引用type属性，因为HTML5默认使用text/css和text/javascript，且对老浏览器友好。

```
<!-- 不推荐 -->
<link rel="stylesheet" href="//www.google.com/css/maia.css" type="text/css">
<!-- 推荐 -->
<link rel="stylesheet" href="//www.google.com/css/maia.css">
<!-- 不推荐 -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js" type="text/javascript"></script>
<!-- 推荐 -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js"></script>
```

HTML格式规则
=======================
### 通用格式
块元素独占一行，块元素下的子元素新起一行，且缩进2空格。

```
<blockquote>
  <p><em>Space</em>, the final frontier.</p>
</blockquote>
<ul>
  <li>Moe
  <li>Larry
  <li>Curly
</ul>
<table>
  <thead>
    <tr>
      <th scope="col">Income
      <th scope="col">Taxes
  <tbody>
    <tr>
      <td>$ 5.00
      <td>$ 4.50
</table>
```

### HTML引号
使用双引号，而非单引号。

```
<!-- 不推荐 -->
<a class='maia-button maia-button-secondary'>Sign in</a>
<!-- 推荐 -->
<a class="maia-button maia-button-secondary">Sign in</a>
```

CSS样式规则
=======================
### CSS合法性
CSS合法性测试工具：[W3C CSS validator](http://jigsaw.w3.org/css-validator/)

### ID和class命名
ID和class命名要有通熟易懂的含义，ID的命名要具体化，class的命名要通用抽象化；

```
/* 不推荐: 无意义 */
#yee-1901 {}
/* 不推荐: 与样式相关 */
.button-green {}
.clear {}
 
/* 推荐: 特殊性 */
#gallery {}
#login {}
.video {}
 
/* 推荐: 通用性 */
.aux {}
.alt {}
```

### 命名空间(前缀)
ID和class前加唯一的、有意义的前缀（用连接符连接），在大型项目中，可以防止命名冲突，增加可维护性（方便查找替换）。

```
.adw-help {} /* AdWords */
#maia-note {} /* Maia */
```

### 命名单词连接符
命名单词间用连字符（- hyphen）连接，不要使用下划线（_ underscore）

```
/* 不推荐: 没有分离单词demo和image */
.demoimage {}
/* 不推荐: 应使用连字符代替下划线 */
.error_status {}
/* 推荐 */
#video-id {}
.ads-sample {}
```

### 选择器
不要使用如下选择器：元素名+ID名、元素名+class名。

避免使用祖先选择器，会影响性能。

```
/* 不推荐 */
ul#example {}
div.error {}
/* 推荐 */
#example {}
.error {}
```

### 属性简写
尽量使用属性简写，即使只有一个属性值需要表达的情况。可提高代码效率和可读性。

```
/* 不推荐 */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;
 
/* 推荐 */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;
```

### 0与单位
属性值0后面省略单位。

```
margin: 0;
padding: 0;
```

### 0与小数点
-1至1之间的小数点前的0省略。

```
font-size: .8em;
```

### URL中的引号
URL中的引号省略。

```
@import url(//www.google.com/css/go.css);
```

### 十六进制表示
尽量使用3字符十六进制表示。

```
/* 不推荐 */
color: #eebbcc;
/* 推荐 */
color: #ebc;
```

### hacks
请不用动不动就使用浏览器检测和CSS Hacks，先试试别的解决方法吧！考虑到代码高效率和易管理，虽然这两种方法能快速解决浏览器解析差异，但应被视为最后的手段。在长期的项目中，允许使用hack只会带来更多的hack，你越是使用它，你越是会依赖它！

CSS格式规则
=======================
### 属性声明顺序
按照定位、盒模型、其他规则的顺序来写，可提升浏览器渲染dom的性能。

私有属性：-moz-在-webkit-前面；

```
.hotel-content {
  /* 定位 */
  display: block;
  position: absolute;
  left: 0;
  top: 0;
  /* 盒模型 */
  width: 50px;
  height: 50px;
  margin: 10px;
  border: 1px solid black;
  background: #eee;
  /* 内容 */
  color: #efefef;
  font: 15px arial, sans-serif;
  line-height: 50px;
  letter-spacing: 0.5em;
  /* 其他 */
  animation: mymove 5s infinite;
  -moz-border-radius: 4px;
  -webkit-border-radius: 4px;
 }
```

### 块内容缩进
块内容2空格缩进，利于反应结构，提高可读性。

```
@media screen, projection {

  html {
    background: #fff;
    color: #444;
  }

}
```

### 声明结束符
声明最后都应带有封号，基于一致性、可扩展性原则。

```
/* 不推荐 */
.test {
  display: block;
  height: 100px
}
/* 推荐 */
.test {
  display: block;
  height: 100px;
}
```

### 属性名结束符
属性名后（即冒号后）应带有1个空格，基于一致性原则。

```
/* 不推荐 */
h3 {
  font-weight:bold;
}
/* 推荐 */
h3 {
  font-weight: bold;
}
```

### 声明块分离
最后一个选择器和声明块之间用1个空格相分离，且最后一个选择器和声明块的第一个大括号在同一行上。

```
/* 不推荐: 没有空格 */
#video{
  margin-top: 1em;
}

/* 不推荐: 不必要的换行符 */
#video
{
  margin-top: 1em;
}
/* 推荐 */
#video {
  margin-top: 1em;
}
```

### 选择器和声明分离
选择器和声明应各占一行，多个选择器的情况每个选择器独占一行。

```
/* 不推荐 */
a:focus, a:active {
  position: relative; top: 1px;
}
/* 推荐 */
h1,
h2,
h3 {
  font-weight: normal;
  line-height: 1.2;
}
```

### 规则分离
规则使用换行符（new line）分离。

```
/* 不推荐 */
html {
  background: #fff; color: #ddd;
}
/* 推荐 */
body {
  margin: auto;
  width: 50%;
}
```

### 引号
使用单引号，而非双引号。

```
/* 不推荐 */
@import url("//www.google.com/css/maia.css");

html {
  font-family: "open sans", arial, sans-serif;
}
/* 推荐 */
@import url(//www.google.com/css/maia.css);

a[href^='https'] {
  font-family: 'open sans', arial, sans-serif;
}
```

CSS的Meta规则
=======================
### 区块注释
按模块来分组CSS，并给每个分组添加注释。

```
/* Header */
 
#adw-header {}
 
/* Footer */
 
#adw-footer {}
 
/* Gallery */
 
.adw-gallery {}
```

## 参考引用
* [Google HTML/CSS Style Guide](https://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml)
* [Google HTML/CSS Style Guide 谷歌代码风格指南](www.ryanbay.com/?p=285)
* [前端编码规范之CSS](www.cnblogs.com/hustskyking/p/css-spec.html)

## 注
* 样式规则(Style)
* 格式规则(Formatting)，即代码书写规则。