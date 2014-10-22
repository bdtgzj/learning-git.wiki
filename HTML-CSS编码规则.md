# HTML/CSS编码规则
目的：改善协作编码、代码质量。

## 通用样式规则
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

## 通用格式化规则

## 通用Meta规则

## 参考
* [Google HTML/CSS Style Guide](https://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml)