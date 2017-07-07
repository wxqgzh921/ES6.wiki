**### 1.Doctype作用？严格模式与混杂模式如何区分？它们有何意义?******
doctype可声明三种DTD类型，分为严格版本，过渡版本以及基于框架的html文档。
当浏览器厂商开始创建与标准兼容的浏览器时，他们希望确保向后兼容性，为了实现这一点，他们呢创建了两种呈现模式：标准模式和混杂模式
在标准模式中，浏览器以其支持的最高标准呈现页面；在混杂模式中，页面以一种比较宽松的
向后兼容的方式显示。混杂模式通常模拟老式浏览器的行为以防止老张无法工作。
doctype 是document type文档类型的简写，是用来说明所用的xhtml或者html是什么版本。
xhtml1.0 提供了3种dtd 声明可供选择：
1.过渡的（也叫混杂模式），要求比较宽松，允许继续使用html4.01的标识
2.严格的：要求严格的dtd,不能使用任何表现层的标识和属性
3.框架的：专门针对框架页面设计使用的dtd,如果页面中包含有框架，可采用dtd。
区分的意义是为了最终能达到数据与表现相分离的目的。
4.doctype html的作用
doctype是一种标准通用标记语言的文档类型声明，他的目的是要告诉标准通用标记语言解析器，他应该用什么样的文档类型定义dtd 来解析文档

**## 2.html5中为什么只需要写<!doctype html>**
html4.01中的doctype需要对dtd进行引用，因为html4.01基于SGML. 而html5不基于SGML,不需要对dtd 进行引用。但是还是要doctype来规范浏览器的行为。SGML是标准通用标记语言，比html,xml更老的标准。html5不是由SGML发展来的。

3.行内元素有哪些？块级元素有哪些？ 空(void)元素有那些？
行内元素： span,strong,em,br,img,input,label,select,textarea,cite,
块级元素：div,p,form,ul,li,ol,dl,address,fieldset,hr,menu,table,
空元素：没有内容的html内容被称为空元素， 空元素是在开始标签中关闭的。 <br/>就是没有关闭标签的空元素，在xhtml,xml以及未来版本的html中，所有元素必须被关闭，在开始标签中添加斜杠，是关闭空元素的正确方法。

**## 4.页面导入样式时，使用link和@import有什么区别？**
<link rel="stylesheet" rev="stylesheet" href="CSS文件" type="text/css" media="all" />   
<style type="text/css" media="screen">
@import url("css文件");
</style>
区别1：link是xhtml标签，除了加载css外，还可以定义Rss等其他事务；@import 属于css范畴，只能加载css.
区别2：link引用css时，在页面载入时同时加载； @import 先加载页面再加载css；
区别3：link是xhtml标签，没有兼容问题，@import css2.1提出，低版本的浏览器不支持。
区别4：link支持使用javascript控制dom去改变样式，@import 不支持

**## 5.介绍一下你对浏览器内核的理解？**
主流浏览器内核：
1.trident内核：ie最先开发或使用的，也称ie内核
2.webkit内核：谷歌浏览器最先开发或使用，也称谷歌内核
3.Gecko内核： Netscape6开始采用的内核，后来的Mozilla FireFox (火狐浏览器) 也采用了该内核，K-Meleon浏览器也是使用这种内核；
4.presto内核：目前只有opera浏览器采用该内核（现已改用blink）
浏览器内核有两方面
a.渲染引擎  取得网页内容，并解释显示
b.js引擎 解析和执行js代码

**## 6.html5有哪些新特性、移除了那些元素？如何处理HTML5新标签的浏览器兼容问题？如何区分 HTML 和 HTML5？**