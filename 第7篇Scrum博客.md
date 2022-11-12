[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|主页帖子展示后台接口|在学习前端知识|纯后端的功能写的差不多，要加新功能得学下前端|充充电|
|谭昭峰|用户管理的修改和查询功能|用户管理页面的权限|||
||||||
|姚楚雄|看代码，写代码|又写了一些后端代码|不会前端，之前写的代码还没测试|多看多学多试试|
|刘远|完善代码|实现新的功能|和之前一样，还是理解问题|多看多想多写|
|李俊辉|看项目代码|继续干看|看一点，忘两点|看的东西会忘记，但写下来的不会|
|曾森淼|看昨天博客就知道了|更新读取后台传上来的列表信息，展示到页面上|操作不够熟悉，知识比较欠缺|看看别人的，多学一学，全面发展|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/201479507-2f978d65-1ab2-4336-9a7d-758577676ce4.png)

<br>

## 4.代码签入记录
>暂无代码签入

<br>

## 5.最新模块代码
>主页帖子展示
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>学校</title>
	<link rel="stylesheet" href="show.css">
</head>
<body>
	<header class="header">
		<img src="../img/logo_c.png" alt="">					<!-- 网站标志或者换成文字 -->
		<a href="/" class="home" target="_self"><ion-icon name="home"></ion-icon>主页</a>
		<a  href="http://localhost:8080/user/login/html" class="login" id="login" target="_self">登录</a>	
		<div class="colors">风格
			<select id="abc" onchange="changecolor(this.value)">
				<option value="red">温暖色</option>
				<option value="black">黑白配</option>
				<option value="blue">清凉色</option>
			</select>
		</div>	
	</header>

	<div class="banner"></div>
	<div class="body">
		<div class="left">
			<div class="dh">全部</div>
			<center><hr></center>
			<div class="dh">一饭</div>
			<center><hr></center>
			<div class="dh">二饭</div>
			<center><hr></center>
			<div class="dh">三饭</div>
			<center><hr></center>
			<div class="dh">四饭</div>
		</div>
		<div class="right" id="right">
			<div id="" class="idi">
				<div id="ptitle">标题</div>
			</div>
		</div>
	</div>
	<div class="footer"></div>
</body>
<script src="https://unpkg.com/ionicons@4.5.10-0/dist/ionicons.js"></script>
<script type="text/javascript" src="../js/jquery-3.6.1.min.js"></script>
<script>
	// 接收菜品列表
	var mealist=[{title:"鸭腿饭"},{title:"鸡腿饭"}];

	// 展示菜品
	var righ=document.getElementById("right");
	var str=''
	for (var i = 0; i < mealist; i++) {
		str += "<div id='ppost' class='idi'>"+
					"<div id=''>"+mealist[i].title+"</div>"+
				"</div>"	
	}
	righ.innerHTML=str;
</script>
</html>
```
<br>

## 6.运行结果截图
>后台用户管理
![f247dea8c0017fcdadf6564f666f13f](https://user-images.githubusercontent.com/113271320/201482527-31c8a5a0-b72a-4bc5-8106-5171570f9a71.jpg)
