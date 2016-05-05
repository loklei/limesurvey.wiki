limeSurvey调查系统模板修改方法

1、只能用内部样式的方法修改模板可见的HTML
2、模板不可见的HTML内容类似包含在“ {MOVENEXTBUTTON} ”中的内容，可以用JS的getElementById 或者 querySelector(s) 精确定位到CSS来修改

一、欢迎页面修改

第1步，在 startpage.pstpl 的 title 前面增加下方函数

<!-- 这里的函数用来修改模板的样式和html开始 -->
<script type="text/javascript">

function Q(s, p){
    return (p || document).querySelector(s);
};
</script>
<!-- 这里的函数用来修改模板的样式和html结束 -->

第2步，在endpage.pstpl最后增加下面代码，可以用来修改欢迎页面的受控类，但是在

         <!-- 以下修改了Description的操作代码部分，将原来的操作代码改为手机号验证的文字,注意最前面还有一段querySelector函数 -->
        <script>
            document.getElementById("tokenmessage").innerHTML="本调查为邀请制，请输入手机号，然后点击继续。";
            Q('.col-sm-6.control-label').innerHTML = '手机号码：';
            Q('.submit.btn.btn-default.button').style.backgroundColor="#c0a269";
        </script>
        <!-- 以上修改了Description的操作代码部分，将原来的操作代码改为手机号验证的文字结束-->    

二、问题页面修改，例如修改下方按钮颜色

<!--控制下部提交按钮背景颜色开始，只能用js实现，css样式表会被转译-->
            <script>
       		var mychar = document.getElementById("movesubmitbtn");
   		mychar.style.backgroundColor="#c0a269";
	    </script>
 <!--控制下部提交按钮背景颜色结束-->
