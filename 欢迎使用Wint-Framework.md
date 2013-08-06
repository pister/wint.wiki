## Wint Framework是一个简单易用的Java Web框架。
# 1. 快速开始
* 下载wint源代码到本地： git clone https://github.com/pister/wint
* 安装到本地maven仓库：进入wint目录 mvn install
* 进入到你的项目路径，比如/Users/pister/my_projects   然后mvn wint:gen
* 在命令提示中输入 groupId和artifactId，项目的基本package名称。 比如: hello, hello, com.yourdomain.hello
* 完成之后你将在当前目录下看到一个名为hello的工程，进入该工程目录 mvn war:inplace
* 然后再输入 mvn jetty:run 这样一个基本的web工程已经启动了
* 启动错误？ java.sql.SQLException: Access denied for user 'hello_user'@'localhost' (using password: YES)
* wint 默认使用的是Druid数据库连接池，但是当前生成的工程中没有可用的数据库，工程的目录下一个数据库脚本（默认是mysql），导入它即可
hello/src/main/meta-files/init-sql.txt
* 重新启动即可
* 访问一下 http://127.0.0.1:8080 开始你的wint开发之旅吧~

# 2. 环境要求
必须环境：Jdk 1.5及以上版本
强依赖：maven2，servlet API 2.4, slf4j 1.6.4
可以不依赖，但是强烈建议联合使用：Spring 2.5.6 及以上版本，
其他依赖（强烈建议使用）：
* Druid 数据库连接池 https://github.com/metamx/druid
* Fastjson 最快的json解析生成工具 https://github.com/AlibabaTech/fastjson
* Velocity 一个apache开源组织下的文本模板库
* cglib java的class文件修改工具
* commons-fileupload 一个文件上传解析库
* ibatis 数据库映射工具

*** 不过，你只要用了maven, 直接使用maven命令，上面的依赖库自动依赖。 ***


