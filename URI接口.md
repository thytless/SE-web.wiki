### 所有无需登录的URI均以/home开头
### 所有普通管理员（需要登录的）功能URI均以/manage开头
### 所有超级管理员功能URI均以/manage/critical开头

### 成功案例：Case  
返回所有 
* /home/case  

根据id查询 
* /home/case/query 

输入author,name,content，后端生成id 
* /manage/case/add   

根据id删除 
* /manage/case/delete   

根据id修改，输入editor,name,content 
* /manage/case/edit   

### 服务中心：Guidance  
* /home/guidance 
* /home/guidance/query   
* /manage/guidance/add  
* /manage/guidance/delete 
* /manage/guidance/edit  

### 解决方案：Solution  
* /home/solution 
* /home/solution/query  
* /manage/solution/add  
* /manage/solution/delete  
* /manage/solution/edit  

### 联系我们：Contact  
* /home/contact  
* /home/contact/query  
* /manage/contact/add  
* /manage/contact/delete  
* /manage/contact/edit  

### 新闻：News  
* /home/news  
* /home/news/query  
* /manage/news/add  
* /manage/news/delete  
* /manage/news/edit  

### 我：Me

