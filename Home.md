# **Spring Boot Demo**
## 1.项目初始化（使用IntelliJ IDEA软件）

（1）使用IntelliJ IDEA创建一个项目（Spring Initialer），详情在网上找了一篇博客：[创建Spring Boot项目](https://blog.csdn.net/wuyinlei/article/details/79227962)

（2）创建数据库（）

（3）使用mybatis-generator自动生成代码工具

* 在pom.xml文件中<plugins>标签中添加下面的代码

            <!-- mybatis generator 自动生成代码插件 -->
            <plugin>
                <groupId>org.mybatis.generator</groupId>
                <artifactId>mybatis-generator-maven-plugin</artifactId>
                <version>1.3.7</version>
                <configuration>
                    <configurationFile>${basedir}/src/main/resources/generator/generatorConfig.xml</configurationFile>
                    <overwrite>true</overwrite>
                    <verbose>true</verbose>
                </configuration>
            </plugin>

* 在resources目录下面创建generator一个文件夹，[generatorConfig.xml配置文件](https://github.com/javJoker/springBootDemo/wiki/generatorConfiguration.xml%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)
* 在idea中运行maven configurations,在command line行中写：mybatis-generator:generate -e

## 2.日志配置（Logback）

## 3.数据库连接池配置（Druid）

[Druid 配置](https://github.com/alibaba/druid/tree/master/druid-spring-boot-starter)

## 4.配置freemarker模板

[Freemarker配置详情](https://github.com/javJoker/springBootDemo/wiki/Freemark%E9%85%8D%E7%BD%AE)

## 5.缓存配置（这里使用Redis）

spring boot 1.x 版本和2.x版本关于redis配置是不同的 ，[Spring Boot Redis 配置](https://www.cnblogs.com/antball/p/9239663.html)
