##limeSurvey调查系统模板修改方法
 ```
1、只能用内部样式的方法修改模板可见的HTML
2、模板不可见的HTML内容类似包含在“ {MOVENEXTBUTTON} ”中的内容，可以用JS的getElementById 或者 querySelector(s) 精确定位到CSS来修改
 ```
###一、欢迎页面修改**

第1步，在 startpage.pstpl 的 title 前面增加下方函数

 ```
<script type="text/javascript">

 function Q(s, p){
    `return (p || document).querySelector(s);
 };

</script>
 ```

###第2步，在endpage.pstpl最后增加下面代码，可以用来修改欢迎页面的受控类，但是在
 ```
 <script>

     document.getElementById("tokenmessage").innerHTML="本调查为邀请制，请输入手机号，然后点击继续。";
     Q('.col-sm-6.control-label').innerHTML = '手机号码：';
     Q('.submit.btn.btn-default.button').style.backgroundColor="#c0a269";

 </script>
 ```

**###二、问题页面修改，例如修改下方按钮颜色**
 ```
<script>
   var mychar = document.getElementById("movesubmitbtn");
       mychar.style.backgroundColor="#c0a269";
</script>
 ```
