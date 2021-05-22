实现功能：可根据评分和人数挑选豆瓣所有分类书籍并提供下载信息
1、PyQt5
2、爬虫
3、多线程
4、qtdesigner
5、css+html

release--------- : 可运行release程序
book.py---------：定义book类和其方法
book_ui.ui-----：Qtdesinger设计的UI
book_ui.py----：通过PyQt5根据book_ui.ui生产的python文件
main.py--------：主程序，调用book类和book_ui类
sheetstyle.py-：定义html和css字符串变量的py文件
打包cmd.txt—：用pyinstaller cmd打包可执行exe文件的cmd
成品展示：
（1）qtdesigner设计的ui
 ![UI-designer](https://img-blog.csdnimg.cn/20210516160408636.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTg1MjkyMg==,size_16,color_FFFFFF,t_70#pic_center)
（2）程序运行效果：可根据评分和人数挑选豆瓣所有分类书籍
![书籍分类](https://img-blog.csdnimg.cn/20210516161804230.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTg1MjkyMg==,size_16,color_FFFFFF,t_70#pic_center)
![主界面](https://img-blog.csdnimg.cn/20210516161811934.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTg1MjkyMg==,size_16,color_FFFFFF,t_70#pic_center)
（3）下载信息
![下载信息](https://img-blog.csdnimg.cn/20210522142237846.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTg1MjkyMg==,size_16,color_FFFFFF,t_70#pic_center)