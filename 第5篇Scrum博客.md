[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|完善异常页面返回，对合并后项目进行测试|合并初始界面修改的界面，测试+调整|测试让人提不起精神来，但又是合并后不得不做的事情|测试并不是一件简单的事，最起码得看懂别人代码才能找到问题|
|李思政|前端代码基本完成。数据库表确定下来|后端业务实现主要是自己对业务实现逻辑不清楚|边学边试着做喽|
|李俊辉|学习了前端与数据库的链接|实现数据库的传递|不知道还有多少困难|就这样|
|谭昭峰|用户管理完成数据查询所有，分页功能|完成用户管理的修改，条件查询功能|后台上传数据到前端||
|姚楚雄|学习调整|学习和写后端的代码|数据的返回不太清楚|还要加强学习|
|刘远|调用调用token生成接口|返回token给浏览器|学习新知识的同时还要兼顾其他课程，有些力不从心|遇到瓶颈可以多看看别人的代码，会很有启发|
|曾森淼|确认饭堂页面内容|组织页面菜品模块的设计|git上推下拉困难，后面删掉重新fork一次再弄弄就好了|github教训：现在弄不了的不要死磕，暂时用笨方法使一下，如果暂时成功解决问题，既能提高积极性，又不会过分影响当前工作进度|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/201123668-e8bc1024-6df7-4e2b-82ab-1176ab413762.png)

<br>

## 4.代码签入记录
![image](https://user-images.githubusercontent.com/113271320/201124835-d7e926c2-815b-46cb-8e8c-23b094a66dc6.png)

<br>

## 5.最新模块代码
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>食味</title>
	<link rel="stylesheet" type="text/css" href="/css/HomePage.css">
	<link rel="stylesheet" type="text/css" href="/css/redcolor.css" id="csscolor">
	<base target="_blank" />
</head>

<body>

		<header class="header">
		<img src="/img/logo_c3.png" alt="">					<!-- 网站标志或者换成文字 -->
		<a href="/" class="home" target="_self"><ion-icon name="home"></ion-icon>主页</a>
		<a href="/user/login/html" class="login" id="login" target="_self">登录</a>
		<div class="colors">风格
			<select id="abc" onchange="changecolor(this.value)">
				<option value="red" id="red">温暖色</option>
				<option value="black" id="black">黑白配</option>
				<option value="blue" id="blue">清凉色</option>
			</select>
		</div>	
	</header>

	
	<div class="mid">
		<div class="content">
			<img src="./img/gdutb.jpg" alt="" class="conimg">
			<div class="uname">广东工业大学</div>
			<hr style="border: none;height: 1px;" >
			<div class="zone">
				<div>
					<span>大学城校区</span></div>
				<div>
					<span>龙洞校区</span></div>
				<div>
					<span>东风路校区</span></div>
				<div>
					<span>番禺校区</span></div>
				<div>
					<span>揭阳校区</span></div>
			</div>
		</div>
	</div>
<script src="https://unpkg.com/ionicons@4.5.10-0/dist/ionicons.js"></script>
<script type="text/javascript" src="../js/jquery-3.6.1.min.js"></script>
<script>

	var username=null;
	var nn="username="
	var ccolor=null;
	var cc="colorstyle=";
	var co=document.cookie.split(";");
	for(var i=0;i<co.length;i++){
		var c=co[i].trim();
		if (c.indexOf(nn)==0) {
			username=c.substring(nn.length,c.length);
			if (username!="") {
				document.getElementById("login").href="/";
				document.getElementById("login").innerHTML=username;
			}
		}
		if (c.indexOf(cc)==0) {
			ccolor=c.substring(cc.length,c.length);
			if (ccolor!="") {
				document.getElementById(ccolor).selected="selected";
				document.getElementById("csscolor").href="/css/"+ccolor+"color.css";
			}
		}
	}

	$(function(){
            var user=localStorage.getItem("user");
			//localStorage中有user数据
			if(user!=null) {
				var userObj = JSON.parse(user);
				var token = userObj.string;
				if (token != null) {
					$.ajax({
						url: "/user/login/token",
						type: "get",
						headers: {"token": token},
						success: function (data) {
							console.log(data);
							if (data.code != 200) {
								//Token失效，清空用户权限和Token信息
								localStorage.removeItem("list");
								localStorage.removeItem("user");
							}
						},
						error: function (data) {
							console.log(error);
						}
					});
				}
			}
        });


	var ccolor=document.getElementById("csscolor");
	function changecolor(color_style){
		ccolor.href="/css/"+color_style+"color.css";
		document.cookie="colorstyle="+color_style+"; domain=localhost; path=/; http=false; "
	}

</script>	
</body>
</html>
```
<br>

## 6.运行结果截图
>以测试为主，运行结果较之前无太大差异。