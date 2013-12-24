## Wint Framework是一个简单易用的Java Web框架。
# 快速开始
* 下载wint源代码到本地： git clone https://github.com/pister/wint
* 安装到本地maven仓库：进入wint目录 mvn install
* 进入到你的项目路径，比如/Users/pister/my_projects   然后mvn wint:gen
* 在命令提示中输入 groupId和artifactId，项目的基本package名称。 比如: hello, hello, com.yourdomain.hello
* 然后再输入 mvn wint:run 这样一个基本的web工程已经启动了
* 访问一下 http://127.0.0.1:8080 开始你的wint开发之旅吧~

# 快速开发
* 现在我们来做一个学生管理系统
* 用你喜欢的开发工具导入刚才生成的hello, 它是哥maven工程
* 找到 com.yourdomain.hello.biz.dal.domain这个package，增加一个数据类
`public class StudentDO {
 *private int id;
 *private String name;
 *private String addr;
 *private Date birth;
}`

