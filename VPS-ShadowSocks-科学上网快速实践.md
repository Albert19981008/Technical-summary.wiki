  
  
## 一、购买一个VPS服务器

我用的是 www.vultr.com 这个，其他VPS按需配置也可  

1. 先用邮箱注册，然后支付宝冲个10刀，现在好像活动会送50刀，这60刀就够用一年的了，只是科学上网的话，随便买个5刀一个月的服务器就够了
2. 地点选日本或者新加坡会比较快，Server Type选的 centOS 7x64 即可，具体配置如下就可以点 deplay now了

![](images/VPS1.png)

3. 这个页面可以看到现在部署的服务器

![](images/VPS2.png)


4. 这个页面可以看到部署的服务器信息（等下会频繁的用到 IP 密码等）

![](images/VPS3.png)

## 二、服务端装 Shadowsocks 

1. 使用mac终端的ssh 连接服务器(Win 平台使用Xshell即可)，终端输入 ssh root@上面服务器的IP，并输入上图密码，下图说明连接成功

![](images/SSH1.png)



2. 服务端运行下面几行，安装 Shadowsocks

   ```
   yum install m2crypto python-setuptools
   easy_install pip
   pip install shadowsocks
   ```  

3. 配置服务器参数，服务端运行创建配置参数的json

   `vi  /etc/shadowsocks.json`  

4. 在vim里写下插入json , server字段填写之前服务器端（上面图里）的 IP Address, server_port换成后续客户端连接需要的端口号（随便写个即可）, password换成后续客户端连接需要的密码（随意换）:
   ```
     {
        "server":"x.x.x.x",
        "server_port":1998,  
        "local_port":1080, 
        "password":"password",  
        "timeout":600, 
        "method":"rc4-md5" 
     }
   ```
5. 设置防火墙，执行  
   ```
      yum install firewalld
      systemctl start firewalld
   ```

6. 开启防火墙对应的端口，(把--add-port后面的数字换成上面你设置的端口号)执行
   ```
      firewall-cmd --permanent --zone=public --add-port=1998/tcp
      firewall-cmd --reload
      firewall-cmd --permanent --add-service=ss
      firewall-cmd --reload
   ```
7. 配置启动脚本，执行
   `vi  /etc/systemd/system/shadowsocks.service` 
8. vim中写入
   ```
   [Unit]
   Description=Shadowsocks

   [Service]
   TimeoutStartSec=0
   ExecStart=/usr/bin/ssserver -c /etc/shadowsocks.json

   [Install]
   WantedBy=multi-user.target
   ```
9. 以下命令可以启动服务
   ```
   systemctl enable shadowsocks  # 启用服务
   systemctl start shadowsocks   # 启动服务
   systemctl stop shadowsocks    # 停止服务
   ```

## 三、客户端连接
1. 去 [shadowsocks](https://github.com/shadowsocks) 下载对应系统的最新客户端版本, 或者mac端有 homebrew 的可以终端直接执行  
   `brew cask install shadowsocksx-ng`  
 
2. 启动shadowsocks客户端，进入服务端配置，填写服务器IP、上面自己设定的端口号、密码、以及加密方式，如下图  

![](images/SSClient1.png)  

3. 启动shadowsocks代理即可，浏览器已经可以正确的科学上网了。后面开始，是针对科学上网的优化。

## 四、Mac终端实现科学上网
1. 利用终端安装一写东西的时候可能会比较缓慢，因为源在国外，而终端默认不会经过shadowsocks代理，首先查看shadowsocks的本地监听，如下图  

![](images/SSClient2.png)  

2. 记下端口号(我这是1086)，如果想现在生效可以终端直接运行  

   `export ALL_PROXY=socks5://127.0.0.1:1086`  

3. 如果想方便的开始和取消，则可在.zshrc或者.bashrc中添加alias，后面直接键入命令就可开启代理、取消代理、查看ip
   ```
   alias setproxy="export ALL_PROXY=socks5://127.0.0.1:1086"
   alias unsetproxy="unset ALL_PROXY"
   alias ip="curl -i http://ip.cn"
   ```  
  
## 五、maven 挂代理实现加速
下载maven依赖经常会很慢，我们同样可以通过让maven走代理实现加速(Maven 另一种加速方法是换为国内的源，这里先不讨论)，方法如下：  

1. 像（四、1）一样，查看本地的sock5监听地址端口  

2. 找到maven的 settings.xml 加入关于代理的设置(复制一份再改是比较保险的方法)，像上面一样写好端口地址，如下图  

![](images/MVN1.png)  

3. 如果使用idea 需要在preferences中配置一下，使用新改的settings.xml，如下图  

![](images/IDEAMVN1.png)  


## 六、使用google bbr加速代理  

bbr可以显著的提高代理速度，但是需要服务端内核版本 >= 4.9.0 才行，以下操作在服务端执行  

1. 使用如下命令，查看内核版本  
   `uname -r`
2. 内核版本 < 4.9.0 的需要更新内核
   ```
   rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
   rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
   yum --enablerepo=elrepo-kernel install kernel-ml -y
   ```  
3. 检查内核版本，执行 `rpm -qa | grep kernel`，观察有没有 >= 4.9.0 的  

4. 启动 >= 4.9.0 的内核并重启
   ```
   grub2-set-default 1
   shutdown -r now
   ```  
5. 重新连接服务端，并执行 `uname -r` 查看是否 >= 4.9.0 的内核已经生效  
6. 安装 google bbr 
   ```
   echo 'net.core.default_qdisc=fq' | sudo tee -a /etc/sysctl.conf
   echo 'net.ipv4.tcp_congestion_control=bbr' | sudo tee -a /etc/sysctl.conf
   sysctl -p
   ```  
7. 检查bbr是否启动成功
   ```
   sysctl net.ipv4.tcp_available_congestion_control
   sysctl -n net.ipv4.tcp_congestion_control
   lsmod | grep bbr
   ```  
   第一句应该提示 "net.ipv4.tcp_available_congestion_control = bbr cubic reno"  
   第二句应该提示 "bbr"  
   第三句返回值应该有tcp_bbr  

8. 重新执行（二、9）中的命令 客户端再去连接速度应该有提升