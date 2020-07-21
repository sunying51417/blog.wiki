1.将docker镜像源修改为国内的：
操作如下：
在 /etc/docker/daemon.json 文件中添加以下参数（没有该文件则新建）：

`[root@david-sever docker]# cd /etc/docker`  
`[root@david-sever docker]# ls`  
`certs.d  daemon.json  key.json  seccomp.json`  
`[root@david-sever docker]# `  
如果没有daemon.json创建一个mkdir daemon.json
`[root@david-sever docker]# vim daemon.json`  
添加:{"registry-mirrors": ["https://9cpn8tt6.mirror.aliyuncs.com"]}

操作 Esc ：wq 回车
然后输入命令生效一下刚刚添加的配置（重启 docker）

`systemctl daemon-reload`  
`systemctl restart docker`  
再次 docker pull 一下是不是 感觉开上了跑车！！！
