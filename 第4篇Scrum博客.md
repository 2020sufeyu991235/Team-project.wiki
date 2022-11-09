[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|微调初始界面、制作网站logo、实现全局异常返回异常页面|完善异常页面返回，对合并后项目进行测试|课程挤占时间，无法专心于项目|尽管学猫画虎实现了功能，但有时间还是需要读取一下实现背后的源码|
|谭昭峰|完成后台管理页面|连接页面和后台|不知道多表查询返回的类型|不太熟练|
||||||
|刘远|继续完成数据的录入|完成数据库其余内容|还是对代码掌握不够熟练|编程过程中也要多和组员交流，对解决问题有很大帮助|
|姚楚雄|学习功能实现|继续学习功能怎么实现|基础薄弱，有点难|还得加强学习，跟上进度|
|李俊辉|写帖子页面|继续写帖子页面|有点脑子不够用|要加快进度了，之后还需要和其他人协调|
|曾森淼|写新页面框架|与部分组员确认本部分接口细节|新知识还未运用，git上传经常失败未解决|多与做相邻项目部分的组员交流能优化自己的思路，十分必要|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/200858525-cb4b77c4-2961-42da-b9ed-faddca1ed646.png)

<br>

## 4.代码签入记录
>今日进行的代码仍需完善，待完善后再签入

<br>

## 5.最新模块代码
>实现ErrorController接口，指定自定义错误提示页面
```java
@Controller
public class ErrorPageController extends BasicErrorController {
    Logger logger= LoggerFactory.getLogger(ErrorPageController.class);

    @Autowired
    public ErrorPageController(ErrorAttributes errorAttributes, ServerProperties serverProperties, List<ErrorViewResolver> errorViewResolvers) {
        super(errorAttributes, serverProperties.getError(), errorViewResolvers);
    }

    //返回错误提示页面
    @Override
    public ModelAndView errorHtml(HttpServletRequest request,HttpServletResponse response){
        int code=response.getStatus();
        if(403==code){
            return new ModelAndView("error/403");
        }
        //System.out.println("errorHtml()");
        return null;
    }

    //返回文字信息，暂时用不上
    public Result error(HttpServletRequest request,HttpServletResponse response){
        int code=response.getStatus();
        //System.out.println("error()");
        if(404==code){
            return new Result(ResultCode.NotFound);
        }
        else if(403==code){
            return new Result(ResultCode.Forbidden);
        }
        return new Result(ResultCode.Internal_Server_Error);
    }

}
```
<br>

## 6.运行结果截图
![image](https://user-images.githubusercontent.com/113271320/200858259-83736458-ff3b-4d5b-a2f7-b947a1cf6f6a.png)
