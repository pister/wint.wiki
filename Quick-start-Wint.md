## Wint Framework是一个简单易用的Java Web框架。
# 1. 快速开始
* 下载wint源代码到本地： git clone https://github.com/pister/wint
* 安装到本地maven仓库：进入wint目录 mvn install
* 进入到你的项目路径，比如/Users/pister/my_projects   然后mvn wint:gen
* 在命令提示中输入 groupId和artifactId，项目的基本package名称。 比如: hello, hello, com.yourdomain.hello
* 然后再输入 mvn wint:run 这样一个基本的web工程已经启动了
* 访问一下 http://127.0.0.1:8080 开始你的wint开发之旅吧~


# 2. 环境要求
* 必须环境：jdk 1.5及以上版本，强烈建议jdk 1.6版本及以上
* 强依赖：maven2，servlet API 2.4, slf4j 1.6.4
* Spring 2.5.6 及以上版本（弱依赖），强烈建议使用
* 其他依赖（强烈建议使用）：
* Druid 数据库连接池 https://github.com/metamx/druid (工程默认是c3p0)
* Fastjson 最快的json解析生成工具 https://github.com/AlibabaTech/fastjson
* Velocity 一个apache开源组织下的文本模板库
* cglib java的class文件修改工具
* commons-fileupload 一个文件上传解析库
* ibatis 数据库映射工具

*** 不过，你只要用了maven, 直接使用maven命令，上面的依赖库自动依赖。 ***

