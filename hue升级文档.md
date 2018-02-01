### 首先，确定我们的两个安装包：

![安装包图片](https://github.com/qiangxf/HueUpgrade/blob/master/%E5%AE%89%E8%A3%85%E5%8C%85.png)

### 然后，在CDH的管理界面停止hue的服务：

1，进入hue

2，选择实例

3，选择Hue Server

4，选择“操作”-->“停止此Hue Server”

### 停止了hue服务以后，进入shell，开始安装kerberos：

1，解压huetool.zip

2，进入，打开krb5.conf

3，修改kdc，admin_server
```
[realms]
SUNMNET.COM = {
  kdc = master
  admin_server = master
 }
```
4，新增两个文件：master和slaves（这两个文件分别存储主节点的主机名和子节点的主机名）：

master输入：
```
master
```
slaves输入：
```
slave1
slave2
slave3
slave4
```
5，进入/usr/java/jdk1.7.0_71/jre/lib/security/这个路径下，将huetool中的
```
local_policy.jar  US_export_policy.jar
```
这两个jar包挪到这个路径下

6，进入huetool文件夹，执行depoly_kerberos.sh脚本（脚本只需要在主节点上执行，建议在master节点上执行）：
```
sh depoly_kerberos.sh
```
7，安装时会提示：
```
Initializing database '/var/kerberos/krb5kdc/principal' for realm 'SUNMNET.COM',
master key name 'K/M@SUNMNET.COM'
You will be prompted for the database Master Password.
It is important that you NOT FORGET this password.
Enter KDC database master key:
Re-enter KDC database master key to verify:
```
输入密码：
```
sunmnet123
```
8，在CDH中启动Kerberos：

进入CDH的管理界面-->“管理”-->“安全”-->“启用Kerberos服务”

第一个页面：

* 第一行选择：MIT KDC

* 第二行填写：master

* 第三行填写：SUNMNET.COM

* 第四行填写：aes256-cts

* 第五行选择：5天

第二个页面：

* 第一行：root/admin@SUNMNET.COM

* 第二行：sunmnet123（这里是我们刚才设置的密码，建议设置为sunmnet123）

第三个页面：

* 勾选

第四个页面：

* 全默认

第五个页面：

* 全默认

然后就完成了Kerberos的安装

### 测试Kerberos

第一次输入：
```
hadoop fs -ls /
```
会报错，然后我们输入：
```
kinit hdfs
```
会提示我们输入密码：
```
sunmnet123
```
然后再输入：
```
hadoop fs -ls /
```
这个时候就不会报错了
### 安装openLDAP

1，安装migrationtools：
```
yum install migrationtools -y
```
2，修改默认配置：
```
vim /usr/share/migrationtools/migrate_common.ph

#修改两行数据

# 第71行：

DEFAULT_MAIL_DOMAIN = "sunmnet.com";

#第74行

$DEFAULT_BASE = "dc=sunmnet,dc=com";
```
3，修改完成之后，执行脚本（只在主节点上执行，建议在master上执行）：
```
sh depoly_ldap.sh
```
### 安装相关依赖

1，yum安装依赖
```
yum install ant asciidoc cyrus-sasl-devel cyrus-sasl-gssapi cyrus-sasl-plain gcc gcc-c++ krb5-devel libffi-devel libxml2-devel libxslt-devel make mysql mysql-devel openldap-devel python-devel sqlite-devel gmp-devel
```


