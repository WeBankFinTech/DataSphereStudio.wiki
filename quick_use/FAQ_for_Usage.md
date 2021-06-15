# DSS使用常见问题列表

### 1. 创建工程时报错

```text
get azkaban session is null，Incorrect login.username/password not found。
```

**解决办法：**

需保证DSS与Azkaban的用户同步。如：DSS登录用户为hadoop，则需要同时在dss-server的token.properties
和azkaban的azkaban-users.xml里面添加该用户

在dss-server的token.properties添加用户

```shell script
sudo vi dss/dss-server/conf/token.properties
```

```properties
hadoop=hadoop
```

在azkaban的azkaban-users.xml里面添加用户

```shell script
sudo vi azkaban/conf/token.xml
```

```xml
<user username="hadoop" password="hadoop" />
```

Azkaban更多用户配置，请参照：https://azkaban.readthedocs.io/en/latest/userManager.html#xmlusermanager

### 2. Failed to get database(获取数据库失败)

前端提示如下错误：

```text
Failed to get database(获取数据库失败)
Failed to get allDbs and tables(获取数据全部的库表信息失败)
```

**解决办法：**

请查看linkis/linkis-metadata/logs下面的日志，一般会抛出如下异常：

- Table 'hive.DB_PRIVS' doesn't exist

您在一键安装时，配置的Hive元数据库信息错误，请去linkis/linkis-metadata/conf目录，修改以下参数：

```properties

  # 请将以下参数指定为Hive的元数据库，而不是Linkis的数据库
  hive.meta.url=
  hive.meta.user=
  hive.meta.password=
```

### 3. 脚本编辑页面的右侧数据库刷不出来任何数据库

**解决办法：**

&nbsp;&nbsp;&nbsp;&nbsp;linkis-metadata严格遵守Hive授权，只有经过grant select授权的Hive库表，才可以被前端展示。

这个功能依赖hive开启授权访问：
hive.security.authorization.enabled=true; 
可以参考：https://blog.csdn.net/yancychas/article/details/84202400

&nbsp;&nbsp;&nbsp;&nbsp;如果不想开启可以修改：com/webank/wedatasphere/linkis/metadata/hive/dao/impl/HiveMetaDao.xml的sql去掉权限控制部分。




### 5. 首次上传资源失败
首先请查看linkis-bml的日志，如果里面有该caused by的话
```
IOException: java.io.IOException: Not supported
	at org.apache.hadoop.fs.ChecksumFileSystem.append(ChecksumFileSystem.java:352) ~[hadoop-common-2.7.2.jar:?]
```
您可以进入到linkis-bml的conf目录,检查linkis.properties<br>
查看是否有hadoop.config.dir这个key<br>
如果有的话，请查看是否配置正确，如果配置错误，请修改成正确的HADOOP_CONF_DIR目录<br>
如果没有的话，请进行配置 hadoop.config.dir=${真实的hadoop conf目录}<br>

### 6. 使用邮件发送节点

邮件发送节点支持SpringJavaMail的发送方式，需要完成以下步骤：

注册支持使用SMTP发送邮件的邮箱服务，并获取服务端口、用户名和密码等信息。

打开linkis-appjoint-entrance的conf目录下的linkis.properties文件。

添加以下配置项，具体的值根据实际情况进行填充：

wds.dataworkis.appjoint.email.host={email_host}

wds.dataworkis.appjoint.email.port={email_port}

wds.dataworkis.appjoint.email.protocol=smtp

wds.dataworkis.appjoint.email.username={username}

wds.dataworkis.appjoint.email.password={password}

wds.dataworkis.appjoint.email.from.default={email_address}

重启linkis-appjoint-entrance服务。

注意：如果使用的是126邮箱服务，需要将以下配置修改为false：
wds.dataworkis.appjoint.email.smtp.starttls.enable=false
wds.dataworkis.appjoint.email.smtp.starttls.required=false


另外，请检查是否已经编译sendemail的appjoint包进行部署：
1. 在DSS安装目录下，进入dss-appjoints，检查是否有sendemail目录
2. 如果没有，可以在以下链接获取安装包后，解压部署：链接: https://pan.baidu.com/s/1QlJT8JCZnzRvxsVktgcCpA 提取码: qwgb


### 7. dss0.9.0新建工作流打开却为空的问题
**解决办法：**
这个问题是由于0.9.4的linkis的bml有一个缺陷，如果您遇到了这个问题，需要您换一下linkis-bmlserver-0.9.4.jar</br>
正确的jar包地址是
```
链接: https://pan.baidu.com/s/14G8w1nk-TKX6gSQ8D85OFg 提取码: gw9w
```
请您下载之后，替换bml-server的jar包并重启，新建工作流就可以恢复</br>

### 8. 将Azkaban替换为schedulis后报：Login in error  Error username or password
这个问题是因为0.9.0及以下的版本默认对接的是Azkaban，然后Azkaban和schedulis在登录的传参有区别导致，这个问题会在1.0的版本进行解决，支持默认对接AZ和schedulis，如果现在的版本需要将az替换为Schedulis需要将dss-azkaban-scheduler-appjoint jar 下载下来放入/dss-appjoints/schedulis/lib/ 并重启dss server
链接: https://pan.baidu.com/s/1VTMXaDBz1OivJr4aoNhJjw 提取码: nk3c</br>

### 9. Azkaban运行Linkis Job失败，异常：`Could not initalize class com.webnk.wedatasphere.linkis.httclient.dws.DWSHttpClient$`
这个是因为linkis的az的JobType中的Jackson高过az中的版本导致，需要将az和linkis-jobType中同名的jackason替换下，将linkis-jobType替换下az的，替换完后重启AZ即可。</br>

### 请问 DDS里工作流拖拽了一个qualitis控件，点开以后数据源那是空的是什么原因呢？DSS一键安装环境，qualitis_config_cluster_info 这个表没有数据，qualitis无法正常使用，应该写入什么样的数据啊？


