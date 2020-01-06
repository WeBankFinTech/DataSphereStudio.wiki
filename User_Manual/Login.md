## DSS用户登录

**管理员的用户名和密码均为部署用户名**，如部署用户为hadoop，则管理员的用户名/密码为：hadoop/hadoop。

![quick_start00](https://github.com/WeBankFinTech/DataSphereStudio/blob/master/images/zh_CN/chapter3/quickstart/quick_start00.png)

DSS目前支持以下用户登录体系：

- 接入LDAP登录

- 接入SSO单点登录

- token登录方式

- 代理用户模式

### 一、接入LDAP登录

进入linkis/linkis-gateway/conf，修改配置文件linkis.properties，增加您的LDAP服务端配置：

```shell script
vi linkis/linkis-gateway/conf/linkis.properties
```

```properties

#您的LDAP服务URL
wds.linkis.ldap.proxy.url=ldap://127.0.0.1:389/
#您的LDAP服务的配置
wds.linkis.ldap.proxy.baseDN=dc=webank,dc=com

```

重启linkis-gateway。

同时，您还需为所有DSS用户（除部署用户以外），完善用户环境信息。点我进入[为用户完善环境信息](https://github.com/WeBankFinTech/DataSphereStudio/wiki/Login#%E4%BA%94%E4%B8%BA%E7%94%A8%E6%88%B7%E5%AE%8C%E5%96%84%E7%8E%AF%E5%A2%83%E4%BF%A1%E6%81%AF)

### 二、接入SSO单点登录

接入您公司的SSO单点登录体系要复杂一些。

首先，您需要打开SSO单点验证功能，请在linkis/linkis-gateway/conf/linkis.properties指定如下参数：

```properties
    wds.linkis.gateway.conf.enable.sso=true
```

然后，您需要实现SSOInterceptor接口：

```scala
trait SSOInterceptor {

  /**
    * 如果打开SSO单点登录功能，当前端跳转SSO登录页面登录成功后，会重新跳回到DSS首页，这时DSS前端再次请求gateway，
    *     gateway会通过调用该方法获取已SSO登录的用户，然后将用户写入cookie，保证后续请求可直接放行。
    * 您需实现该方法，通过Request返回用户名。
    * @param gatewayContext
    * @return
    */
  def getUser(gatewayContext: GatewayContext): String

  /**
    * 通过DSS首页Url，用户生成一个可重定向的SSO登录页面URL。
    * 要求：需带上requestUrl，以便SSO登录成功后能跳转回来
    * @param requestUrl DSS首页URL
    * @return 例如： https://${sso_host}:${sso_port}/cas/login?redirectUrl=${requestUrl}
    */
  def redirectTo(requestUrl: URI): String

  /**
    * 用户退出登录时，gateway会调用此接口，以保证gateway清除cookie后，SSO单点登录也会把登录信息清除掉
    * @param gatewayContext
    */
  def logout(gatewayContext: GatewayContext): Unit

}
```

将您的SSO实现类，打成jar包，放入linkis/linkis-gateway/lib目录。

Linkis提供了两种加载您SSO实现类的方式：

- 将SSO实现类声明为spring bean，这种方式要求您只需在类名上面加上@Component注解即可。

- 在linkis/linkis-gateway/conf/linkis.properties指定如下参数：

```properties
    #请指定为您的SSO实现类
    wds.linkis.gateway.conf.sso.interceptor=com.webank.wedatasphere.linkis.gateway.security.sso.SSOInterceptor
```

重启linkis-gateway，SSO单点登录即可生效。

同时，您还需为所有DSS用户（除部署用户以外），完善用户环境信息。点我进入[为用户完善环境信息](https://github.com/WeBankFinTech/DataSphereStudio/wiki/Login#%E4%BA%94%E4%B8%BA%E7%94%A8%E6%88%B7%E5%AE%8C%E5%96%84%E7%8E%AF%E5%A2%83%E4%BF%A1%E6%81%AF)

### 三、token登录方式

该方式是给第三方系统访问Linkis和DSS使用的。

第三方系统调用Linkis和DSS后台接口时，只需通过token模式即可直接跳过登录。

在linkis/linkis-gateway/conf/linkis.properties指定如下参数：

```properties
    # 打开token模式
    wds.linkis.gateway.conf.enable.token.auth=true
    # 指定token配置文件
    wds.linkis.gateway.conf.token.auth.config=token.properties
```

在linkis/linkis-gateway/conf目录下，创建token.properties文件，内容如下：

```properties
    # 格式如下：
    ${TOKEN_NAME}=${USER1},${USER2}
    # 例如：
    AZKABAN=*
```

TOKEN_NAME指分配给第三方系统的tokenId，后面的value为可跳过登录的用户，如果完全信任该系统的所有请求，可直接等于*，表示全部授权。

第三方系统在请求DSS和Linkis，在request的header或cookie中，写入如下两个参数即可：

```json
{
  "Token-Code": "${TOKEN_NAME}",
  "Token-User": "${USER}"
}
```

### 四、代理用户模式

该方式允许登录用户和实际使用DSS的用户不同，主要作用：控制用户登录时必须为实名用户，但是实际使用大数据平台时，是非实名用户。

在linkis/linkis-gateway/conf/linkis.properties指定如下参数：

```properties
    # 打开代理模式
    wds.linkis.gateway.conf.enable.proxy.user=true
    # 指定代理配置文件
    wds.linkis.gateway.conf.proxy.user.config=proxy.properties
```

在linkis/linkis-gateway/conf目录下，创建proxy.properties文件，内容如下：

```properties
    # 格式如下：
    ${LOGIN_USER}=${PROXY_USER}
    # 例如：
    enjoyyin=hadoop
```

如果现有的代理模式不能满足您的需求，您也可以手动修改：com.webank.wedatasphere.linkis.gateway.security.ProxyUserUtils。

### 五、为用户完善环境信息

由于DSS & Linkis做了自上而下的多租户隔离，为了使登录的用户可正常使用DSS，还需在linux服务器上面创建对应的Linux用户，具体步骤如下：

1. 在所有Linkis & DSS 服务器上创建对应Linux用户。

2. 在Hadoop的NameNode创建对应Linux用户。

3. 保证Linkis & DSS 服务器上的Linux用户，可正常使用hdfs dfs -ls /等命令，同时该用户需要能正常使用Spark和hive任务，
如：通过spark-sql命令可以启动一个spark application，通过hive命令可以启动一个hive客户端。

4. 由于每个用户的工作空间严格隔离，您还需为该用户创建工作空间和HDFS目录，如下：

```shell script
    # 创建用户工作空间目录
    mkdir $WORKSPACE_USER_ROOT_PATH/${NEW_USER}
    chown ${NEW_USER}:${NEW_USER} $WORKSPACE_USER_ROOT_PATH/${NEW_USER}
    chmod 750 $WORKSPACE_USER_ROOT_PATH/${NEW_USER}

    # 创建用户HDFS目录
    hdfs dfs -mkdir $HDFS_USER_ROOT_PATH/${NEW_USER}
    hdfs dfs -chown ${NEW_USER}:${NEW_USER} $HDFS_USER_ROOT_PATH/${NEW_USER}
    hdfs dfs -chmod 750 $HDFS_USER_ROOT_PATH/${NEW_USER}

```

 &nbsp; &nbsp; &nbsp; WORKSPACE_USER_ROOT_PATH和HDFS_USER_ROOT_PATH是您一键安装DSS时，设置的工作空间和HDFS根路径。
 
 如果您没有设置，则默认为：
 ```shell script
  WORKSPACE_USER_ROOT_PATH=file:///tmp/linkis
  HDFS_USER_ROOT_PATH=hdfs:///tmp/linkis
```