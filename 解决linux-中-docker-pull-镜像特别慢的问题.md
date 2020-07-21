1.将docker镜像源修改为国内的：
操作如下：
在 /etc/docker/daemon.json 文件中添加以下参数（没有该文件则新建）：

`[root@david-sever docker]# cd /etc/docker`
`[root@david-sever docker]# ls`
`certs.d  daemon.json  key.json  seccomp.json`
`[root@david-sever docker]# `
1
2
3
4
如果没有daemon.json创建一个mkdir daemon.json

[root@david-sever docker]# vim daemon.json
1
添加

{"registry-mirrors": ["https://9cpn8tt6.mirror.aliyuncs.com"]}
1

i 操作 Esc ：wq 回车
然后输入命令生效一下刚刚添加的配置（重启 docker）

systemctl daemon-reload
systemctl restart docker
1
2
再次 docker pull 一下是不是 感觉开上了跑车！！！
————————————————
版权声明：本文为CSDN博主「略懂那么一些」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/weixin_38193704/java/article/details/104656872