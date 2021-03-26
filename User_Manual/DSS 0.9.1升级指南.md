

DSS 0.9.1 是在微众银行的倾力帮助下,由 天翼云 主导完成的一个版本。
这是基于 DSS 0.9.0 的下一个发行版本。自 0.9.0 起,本次版本包含了 7 个Bug修复,改进和增强。


## 特性增强
- [[DataSphereStudio-274](https://github.com/WeBankFinTech/DataSphereStudio/issues/274)] Added account creation function. Support users to customize configuration according to their own environment,currently available to create include(LDAP,management node account,HDFS&Linux directory ,scheduling account,hive database,keytab), due  to the environments of community users are quite different, users can also add new implementations or modify scripts to adapt to their own environment.
- [DataSphereStudio - 288](https://github.com/WeBankFinTech/DataSphereStudio/issues/288) on the master machine to create user
- [DataSphereStudio - 289](https://github.com/WeBankFinTech/DataSphereStudio/issues/289) to create a new account work space (support Linux and HDFS) and HDFS
- [DataSphereStudio - 290](https://github.com/WeBankFinTech/DataSphereStudio/issues/290) in the scheduling of add user configuration, and immediately overloading.
- [DataSphereStudio - 291](https://github.com/WeBankFinTech/DataSphereStudio/issues/291) to make the user authorization of the HIVE
- [DataSphereStudio - 292](https://github.com/WeBankFinTech/DataSphereStudio/issues/292) if cluster area Kerberos can support keytab created and distributed
- [DataSphereStudio - 293](https://github.com/WeBankFinTech/DataSphereStudio/issues/293) to add user system based on Ldap

### 环境说明
1. 部署DSS的用户需要具有创建hdfs文件权限：
   1)如果hadoop集群采用kerberos认证机制,为防止票据过期,则需要在客户端执行 knit -kt命令,比如：kinit -kt /etc/security/keytabs/hdfs.keytab  yarn/xxxxxxxx
   2)如果部署dss的用户没有创建目录的权限,则可以修改脚本,脚本在安装包目录位置:dss-server/conf/default/HdfsPath.sh,修改为：
      sudo su $superUser -c "hdfs dfs -mkdir -p $dir"
      sudo su $superUser -c "hdfs dfs -chown $user:$user $dir"
   $superUser替换成具有创建hdfs文件权限的用户即可。    

2. 部署DSS的用户具有创建hive database权限问题:
   1)如果hadoop集群采用simple认证机制,可以尝试如下方式授权：
     hive>set system:user:name=$user;
     hive> grant all to user $user
   2)如果hadoop集群采用kerberos认证,需要配置hive中具有admin角色的用户名,该用户与 hive-site.xml 中hive.users.in.admin.role配置项保持一致。具体配置见kerberos配置章节。  
   
3. 必须安装有LDAP（用户认证只支持LDAP）,ldap中必须有ou=user和ou=group条目,比如：ou=user,dc=baidu,dc=com和ou=group,dc=baidu,dc=com。ldap版本支持2.4.x,其他版本的支持情况待验证

4. 安装sshpass服务,yum -y install sshpass

### 版本增量升级安装说明

 本次改动涉及的的jar包:dss-server/lib目录下: dss-application-0.9.1.jar,dss-server-0.9.1.jar,dss-user-manager-0.9.1.jar
 前端静态文件目录：web
 shell脚本文件目录：dss-server/conf/default
 创建ldap用户的python脚本目录：tools
 将以上文件替换成最新的后,然后修改下面的配置文件

### 安装及配置文件说明

1. kerberos相关
   功能说明：如果hadoop集群采用kerberos认证机制,则会给新建的用户授予kerberos权限
   配置文件路径：dss-server/conf/linkis.properties
```
  	参数：
         wds.linkis.kerberos.enable.switch --集群是否采用kerberos认证机制,0-不采用kerberos 1-采用kerberos。如果hadoop集群不采用kerberos认证机制,则下面的参数都不需要配置。
         wds.linkis.kerberos.keytab.path  --keytab在DSS安装节点上的存放位置,可以任意指定,一般指定为:/etc/security/keytabs  
         wds.linkis.kerberos.kdc.node  --部署KDC服务节点IP,比如192.168.1.1
         wds.linkis.kerberos.ssh.port  --部署KDC服务节点SSH端口号,一般都是22
         wds.linkis.kerberos.kdc.user.name --部署KDC节点上的一个linux用户名,该用用户必须有sudo权限(重要,重要！！！),用于ssh操作
         wds.linkis.kerberos.kdc.user.password  --上面提到的kdc节点用户的登录密码,用于ssh操作
         wds.linkis.kerberos.realm   --kerberos域名
         wds.linkis.kerberos.admin  --hive中具有admin角色的用户,与 hive-site.xml 中hive.users.in.admin.role配置项保持一致（如hdfs,非常重要！！！！,否则无法完成授权）
```
2. metastore相关
   功能说明：给新建用户创建hive database,并授予用户权限
   配置文件路径：dss-server/conf/linkis.properties 
```
	参数：
      wds.linkis.metastore.hive.hdfs.base.path  --hive数据存储在在hdfs上的路径,比如 /user/hive/warehouse
      wds.dss.deploy.path  --dss_linkis安装包路径,比如 /usr/local/dss_linkis
```

3.ldap相关
  功能说明：在ldap的ou=user和ou=group下新建一个Entry,用于用户登录验证
  配置文件路径：安装包下的tools/bin/ldap_user.py

```
LDAP_HOST  -- 安装ldap服务IP,比如192.168.11.11
LDAP_BASEDN  --ou=user或ou=group的上层dn,比如 dc=example,dc=com
LDAP_ADMIN  -- 登录ldap服务的用户DN,比如 'cn=admin,dc=example,dc=cn'
LDAP_PASS  --登录ldap服务的密码
ldap_user.py文件中第一行 #!/usr/local/tools/venv/bin/python,将/user/local换成dss_linkis的安装路径,比如/user/local/dss_linkis

```
4.workspace相关
  功能说明：给新建的用户创建工作空间
  配置文件路径:dss-server/conf/linkis.properties
  如果使用start-all.sh重新启动所有的服务,则在脚本中会自动给以下配置项赋值。否则需要手动配置

  ```
  wds.linkis.super.user.name --dss的安装用户名,与config.sh中的deployUser保持一致
  wds.linkis.workspace.user.root.path --user workspace,与config.sh中的WORKSPACE_USER_ROOT_PATH配置项保持一致
  wds.linkis.hdfs.user.root.path --User's root hdfs path,与config.sh中的HDFS_USER_ROOT_PATH配置项保持一致
  wds.linkis.result.set.root.path --Path to store job ResultSet,与config.sh配置项保持一致RESULT_SET_ROOT_PATH
  wds.linkis.scheduler.path --Used to store the azkaban,与config.sh配置项WDS_SCHEDULER_PATH保持一致
  wds.linkis.dss.install.dir --dss-server的工程目录,比如：/usr/local/dss_linkis/dss/dss-server
  wds.linkis.azkaban.install.dir --azkkaban的安装目录,比如/usr/local/dss_linkis/azkaban
  ```
5.其他固定配置项
  ```
  wds.linkis.metastore.script.path=default/Metastore.sh
  wds.linkis.metastore.db.tail=_default
  wds.linkis.user.path=hdfs:///user
  wds.dss.user.account.command.class=com.webank.wedatasphpere.dss.user.service.impl.LinuxUserCommand,com.webank.wedatasphpere.dss.user.service.impl.KerberosCommand,com.webank.wedatasphpere.dss.user.service.impl.LdapCommand,com.webank.wedatasphpere.dss.user.service.impl.WorkspaceCommand,com.webank.wedatasphpere.dss.user.service.impl.MetastoreCommand,com.webank.wedatasphpere.dss.user.service.impl.AzkabanCommand
  ```

### 使用说明
1. 访问地址 http://url:port/#/userManger,需要用超级用户(安装用户)登录
2. 服务器配置项说明：
   如果hadoop采用的是simple认证机制，则用户需要添加hadoop集群各服务器的ip、登录用户名（具有sudo权限）、密码。其原理是客户端ssh到hadoop集群的各节点,然后创建linux用户。
   如果hadoop集群采用的kerberos认证机制，则随便添加一个ip（比如127.0.0.1）,用户名,密码。如果不添加,接口会报异常，后续版本会修复此bug
3. workspaceRootPath、hdfsRootPath、resultRootPath、schedulerPath、DSS安装目录、Azkaban安装目录,
   其默认值和安装配置文件config.sh里配置的保持一致。其目录既可以是hdfs目录,以hdfs:///开头，也可以是linux目录，以file:///开头
4. 底层会给用户创建hive库,库名：xx_default,并赋予增删改查权限

### 存在的问题
1.在生产上hdfs,hive权限问题比较敏感,请多咨询hadoop集群运维人员。可灵活使用 sudo su $user -c "hdfs dfs xxx"的方式执行脚本命令
2.目前后台还未判断用户是否重复创建，后续版本会把已经新建的用户在后台存储下来。

## 新贡献者

DSS 0.9.1 的发布,离不开WeDataSphere社区的贡献者,他们无私地贡献自己的代码,积极地与社区伙伴进行技术交流,有了他们的助力,DSS 0.9.1 才能顺利地发布,在此感谢各位社区的贡献者! 排名不分先后:

[luxl](https://github.com/det101) ： 基础代码和工作空间模块,以及部分前端开发。
[HanTang](https://github.com/HanTang1)： LDAP模块和hadoop主节点账号创建功能
[lvjw](https://github.com/rootljw)	文档贡献
