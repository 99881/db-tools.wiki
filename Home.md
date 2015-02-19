Welcome to the db-tools wiki!
**项目说明：**
1、根据数据库设计文档生成数据库表；
2、根据数据库中的表生成javaBean；
**使用步骤：**
step:1
制作好规范的excel文档，文档模板在db-tools\db-view\src\main\resources\dbviews.xlsx,文档名称随意，每一个sheet为一个数据库表，sheet名为数据库表的注释，表头为数据库表的表名。
step:2
修改db-tools\db-view\src\main\resources\system.properties文件，把里面的filePath改成服务器上储存文件的路径，用来临时储存上传的excel文件。
step:3
OK,编译项目，运行tomcat。
step:3.1
点击首页的右上角位置修改数据库连接。
step:3.2
点击首页左上角上传制定好的Excel文档，并点击“上传并执行SQL”按钮，之后点击刷新按钮。
step:over.
接下来看界面就会了……………………