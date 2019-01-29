# 介绍

1.其实它就是一个简单的netty聊天系统,没有什么高深的技术,你感兴趣的话,我会很开心,谢谢!

# 目前的功能展示(会不断完善):
![](https://img-blog.csdnimg.cn/20190129081202604.gif)
- 服务端维护一个随机姓名列表,客户端登录的时候随机选取(不重复)登记;
- 服务端记录聊天人员列表,并在客户端开启时推送列表;
- 客户端可更改服务器地址,发送聊天.
- 增加私聊界面,修改传送的格式

# 如何操作
## 1.启动
在IDE中的话直接可以启动server的main方法和clien端的javaFX的main方法即可
想部署服务器,在控制台mvn clean install 在target目录下找到jar包放在指定位置执行:nohup java -Dfile.encoding=utf-8 -jar server-1.0-SNAPSHOT.jar >>log.file 2>&1 &即可!
IDE无法启动多个clien端的.可以在jar所在位置,cmd进入命令行,执行 java -Dfile.encoding=utf-8 -jar client-1.0-SNAPSHOT.jar 即可启动额外的客户端.

## 2.功能
传输格式:json,协议:tcp
服务端维护一个随机的姓名列表surname.json,20多个,可以自己添加或者在网上找.clien端每次上线都会获得一个随机的姓名,所有的客户端不重复,超过姓名列表则为空!服务端会在客户端初次连接时回调客户端init方法并传送聊天人员列表,会对在线的客户端推送上线人员信息;
