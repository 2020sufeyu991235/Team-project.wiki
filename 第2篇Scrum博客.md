[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况（需填写）
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|完成拦截器对无权限访问的拦截|在前端登录时请求获取并存储list用户权限列表、初始界面token自动登录失败时清空所存储的list权限内容，防止未登录用户可以看到无权限页面|不熟悉拦截器的原理，有时弹出异常会导致程序请求转向/error路径|权限应该由前后端共同限制，前端页面渲染要有权限，后端响应也要有权限|
|谭昭峰|完成具有发帖功能的按钮|点击按钮后判断权限作出不同反应|改变实体类的属性类型后，自动生成的数据库不会随之改变，需要手动删除数据库再生成|对springboot的每一层结构更加熟悉|
|李思政|写了部分评论的初始界面代码|实现具体业务代码|界面设计不太会|感觉整体思路比较懵，得看一下相关教程视频|
|姚楚雄|写了一点相关代码|继续学习并更改一部分代码内容|对相关部分不太熟悉，还在摸索|感觉还需要更多的学习|
|李俊辉|没什么进展|继续学习|没有理清开发流程|明日复明日，明日何其多|
|刘远|基本实现手机号/邮箱注册功能|将用户信息加密并录入数据库|判断用户输入格式是否正确遇到一些问题，没有连接数据库相关知识|还需要进一步学习了解更多知识，继续总结积累|
|曾森淼|完成登录后返回主页并展示登录后主页|对之前工作进行优化、写新页面的代码|昨日是知识层面困难，对应用属性不熟悉；今日份困难暂时是页面的设计，正为此与部分成员进行友好交流|昨天学到了新知识并成功运用，今天再接再厉|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/200342648-fe4e60a4-f0fe-4c9c-ad8b-67e09837abf0.png)

<br>

## 4.代码签入记录
![image](https://user-images.githubusercontent.com/113271320/200354007-01224c9a-81a7-41f4-abef-ee39c39b3857.png)

<br>

## 5.最新模块代码
>拦截器代码
```java
@Configuration
public class RequestInterceptor implements HandlerInterceptor {
    @Autowired
    TokenService tokenService;
    @Autowired
    ResourceService resourceService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        //静态资源放行
        if (!(handler instanceof HandlerMethod)) {
            return true;
        }
        //读取Token
        String string=request.getHeader("token");
        //读取url
        String url= String.valueOf(request.getRequestURI());
        //为方便开发，暂保留拦截器输出内容
        System.out.println("Request url:"+url);
        //用户id，默认为-1，表示未登录
        long userId=-1L;

        //存在Token
        if(string!=null&&!string.equals("")){
            if(tokenService.findAndDelete(string)){
                //解析Token，获取用户id
                Claims claims= JwtUtils.checkToken(string);
                //为什么是int，留个爪
                userId= (int) claims.get("id");
            }
        }
        //读取用户权限
        List<String> resourceList=resourceService.list(userId);
        System.out.println("Can be accessed:");
        resourceList.forEach(System.out::println);
        System.out.println("---------------------------");
        if(resourceList.contains(url)){
            return true;
        }
        //返回访问失败信息，后续替换成图片返回
        System.out.println("error");
        response.reset();
        response.setCharacterEncoding("UTF-8");
        response.setContentType("application/json;charset=utf-8");
        PrintWriter printWriter=response.getWriter();
        ObjectMapper objectMapper=new ObjectMapper();
        printWriter.write(objectMapper.writeValueAsString(new Result(ResultCode.Forbidden)));
        printWriter.flush();
        printWriter.close();
        return false;
    }
}
```

<br>

## 6.运行结果截图
>初始页面，拦截器不方便截图展示
![image](https://user-images.githubusercontent.com/113271320/200343676-0cb87a51-77b4-4c7c-b990-5a2d6ffe1146.png)

