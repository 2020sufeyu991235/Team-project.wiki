[TOC]

## 1.每日例会
![image](https://user-images.githubusercontent.com/113271320/200342794-3a34dae4-b8da-4a04-817c-c3773811bfed.png)

<br>

## 2.成员工作情况（需填写）
|成员|昨日完成工作|今天要完成的工作|工作遇到的困难|每日总结|
|---|---|---|---|---|
|苏温乐|在前端登录时请求获取并存储list用户权限列表、初始界面token自动登录失败时清空所存储的list权限内容，防止未登录用户可以看到无权限页面|微调初始界面、制作网站logo、实现全局异常返回异常页面|对前端知识仅是了解，实现起来比较困难。另外从昨天拦截器异常延伸出了系统全局异常反馈问题，正在理顺之间的联系。|前端想要好看还得花费很多时间打磨，或许使用现成框架和应用会节省很多时间|
|谭昭峰|后台用户管理|发帖功能的权限判断|比较顺利|加油|
|李俊辉|帖子展示|建立好帖子框架|如何从摆烂状态中回复|要多跟同伴交流，事半功倍|
|姚楚雄|修改一点点代码|继续学习相关知识|仍是对功能实现在探索阶段|继续探索，学习，观看吸取别人的经验中|
|刘远|将用户信息加密并录入数据库|掌握新的知识|部分代码理解起来有些困难|还需要继续深入学习|
|李思政|建立好评论的数据库格式|写业务实现代码|依旧是业务怎么实现懵逼|难顶，只能网上看看别人怎么做的|
|曾森淼|下拉最新进度解决冲突优化细节|写出新页面大体架子并学习如何根据后台传送的列表进行展示|学新知识、做软工作业的同时还要做其他临界作业导致进度变慢|同学建议我编写页面时对块的长度应该使用百分比，我认为他说的有道理，值得看看其他人是怎么写的|

<br>

## 3.燃尽图
![image](https://user-images.githubusercontent.com/113271320/200607898-7c3fdedc-243d-4763-bec1-b628267e0cdf.png)

<br>

## 4.代码签入记录
![image](https://user-images.githubusercontent.com/113271320/200607425-dcffa421-26a6-42d0-907f-824d482ad84b.png)

<br>

## 5.最新模块代码
```js
<script src="js/vue.js"></script>
<script src="js/axios-0.18.0.js"></script>
<script src="element-ui/lib/index.js"></script>
<link rel="stylesheet" href="element-ui/lib/theme-chalk/index.css">

<script>
    new Vue({
        el:"#app",

        methods: {
            //发帖按钮的方法
            publishButton(){
                var list=localStorage.getItem("list");
                if(list==null){
                    alert("你没有权限!");
                    return;
                }

                var listObj=JSON.parse(list);
                if(!listObj.includes("/posting")){
                    alert("你没有权限！");
                    return;
                }

                this.publishPostDialogVisible = true;
            },
            //上传图片的方法
            UploadImage(file) {
                //console.log(file);
                //判断图片满足条件
                let suffix = file.name.substring(file.name.lastIndexOf('.') + 1).toLowerCase();
                const isJPG = suffix === 'jpg';
                const isPNG = suffix === 'png';
                const isLt5M = file.size / 1024 / 1024 <= 5;
                if((isJPG||isPNG) && isLt5M)
                {
                    var user=localStorage.getItem("user");
                    var userObj=JSON.parse(user);
                    var token=userObj.string;
                    let fd = new FormData()
                    fd.append('file', file.raw) //传给后台接收的名字 file
                    axios.post('/posting/upload', fd, {headers: {'Content-Type': 'multipart/form-data','token':token}}).then(response => {
                        //上传成功后返回的数据,
                        console.log("上传图片到:" + response.data);
                        // 将图片地址给到表单.
                        this.post.path = response.data
                    })
                }else {
                    this.$refs.upload.clearFiles();
                    this.$message.error('只能上传大小不超过 5MB 的图片!');
                }

            },
            //移除图片功能
            handleRemove(file, fileList) {
                console.log(file, fileList)
                this.post.path='';
            },
            //预览图片功能
            handlePictureCardPreview(file) {
                console.log(file.url);
                this.imgDialogVisible = true
                this.dialogImageUrl = file.url

            },
            publish(formName) {
                console.log(this.post);
                this.$refs[formName].validate((valid) => {
                    if (valid) {
                        var _this = this;
                        axios({
                            method: "post",
                            url: "http://localhost:8080/posting",
                            data: _this.post
                        });
                        alert('发布成功!');
                        location.replace(location.href);
                    } else {
                        console.log('error submit!!');
                        return false;
                    }
                });
            }
        },

        data(){
            return{
                //发帖表单是否展示的标记
                publishPostDialogVisible: false,
                imgDialogVisible: false,
                dialogImageUrl: '',
                //表单数据
                post: {
                    title: '',
                    food: '',
                    canteen: '',
                    content: '',
                    shop: '',
                    price: '',
                    path: ''
                },
                rules: {
                    title: [
                        { required: true, message: '请填写标题', trigger: 'blur' }
                    ],
                    food: [
                        { required: true, message: '请填写菜品名字', trigger: 'blur' }
                    ],
                    canteen: [
                        { required: true, message: '请选择菜品所在饭堂', trigger: 'change' }
                    ],
                    shop: [
                        { required: true, message: '请填写具体店铺位置', trigger: 'blur' }
                    ],
                    content: [
                        { required: true, message: '请填写描述', trigger: 'blur' },
                        {max: 200, message: '最多200个字', trigger: 'blur' }
                    ]
                }
            };
            }
    })


</script>
```

<br>

## 6.运行结果截图
![0bb1542164df6ada6f92225b3fdc2dd](https://user-images.githubusercontent.com/113271320/200607666-bad23cf2-3df6-43e5-b7b8-dd55d11c08ec.png)
