[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|合并初始界面修改的界面，测试+调整|主页帖子展示后台接口|熟悉项目之后重复的操作有点提不起兴趣|再坚持下|
|李思政|就写了个连接数据库|请求响应的实现|没思路耶|菜到家了|
|谭昭峰|优化昨天的代码|完成动态条件查询和身份修改|多表连接查询||
|姚楚雄|学习一点知识|写了一些后端代码，返回相关的信息|不确定写的代码能不能用|继续努力|
|刘远|返回token给浏览器|完善代码|主要问题还是理解代码有困难|继续加油|
|李俊辉|看别人的代码|数据的传递|还有什么难的|还有很多难得|
|曾森淼|完成菜品页面展示的列表渲染的结构|写饭堂分类的样式，与组员进行项目交流|对明天的工作感到紧张|赶紧写作业|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/201370053-64926bba-8445-4ead-99e3-89e07916220e.png)

<br>

## 4.代码签入记录
![image](https://user-images.githubusercontent.com/113271320/201370181-af71b3ef-c48f-4051-b4e2-73a057d85540.png)

<br>

## 5.最新模块代码
```java
/**
     * 读取相应饭堂的帖子
     * @param canteen 饭堂字符串，如"一饭"
     * @return java.util.List 以Map<String,String>为元素的List列表，Map内装载着单个Post要传输的数据
     * @author swl
     **/
    @Override
    public List<Map<String, String>> getList(String canteen) {
        List<Map<String,String>> list = new ArrayList<>();
        List<Post> posts;
        if(!canteen.equals("all")) {
            posts = postDao.findByCanteen(canteen + "一楼", canteen + "二楼");
        }
        else{
            posts=postDao.findAll();
        }
        if (posts != null && posts.size() != 0) {
            for (Post post : posts) {
                Map<String, String> map = new HashMap<>();
                map.put("id", String.valueOf(post.getId()));
                long userId = post.getUserId();
                map.put("userId", String.valueOf(userId));
                map.put("userName", userDao.findById(userId).getUserName());
                map.put("title", post.getTitle());
                map.put("time", String.valueOf(post.getTime()));
                map.put("comments", String.valueOf(post.getComments()));
                map.put("commentTime", String.valueOf(post.getComment_time()));
                //标签
                map.put("food", post.getFood());
                map.put("price", String.valueOf(post.getPrice()));
                if(!canteen.equals("all")) {
                    map.put("shop", post.getShop());
                }
                else{
                    map.put("canteen",post.getCanteen());
                }
                list.add(map);
            }
            return list;
        }
        return null;
    }
}
```
<br>

## 6.运行结果截图
>新功能的前端页面还在实现。