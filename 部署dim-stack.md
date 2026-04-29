# 次元栈 · Dim Stack

> 基于 Spring Boot + React 的现代化个人博客系统

![](https://img.shields.io/badge/Spring_Boot-4.0.6-green.svg)

![](https://img.shields.io/badge/React-19.1.1-%2361DAFB.svg)

![](https://img.shields.io/badge/Node.js-22.16.0-43853D.svg)

![](https://img.shields.io/badge/Database-MySQL-4479A1.svg)

![](https://img.shields.io/badge/Database-Redis-DC382D.svg)

---

## Linux部署

> 环境要求（给出版本为可用版本，其他版本请自行测试）
>
> OpenJDK版本：17+
>
> Redis版本：5+（可选）
>
> mysql版本：5.7+
>
> 演示站：[https://apilinks.cn/](https://apilinks.cn/)

### 初始化

解压下载的压缩包
然后进入到目录下执行命令：

注："--server.port=2223"选项为可选（用于强制指定服务运行端口）

```bash
java -jar dimstack-1.0-SNAPSHOT.jar --server.port=2223
```

运行后找到终端输出的地址（如不指定--server.port=2223端口号是随机的）在浏览器打开
进入站点初始化界面，格式如下（域名端口改为自己的，在终端或日志中查看）

```bash
http://localhost:2223/init/setup
```

![](./images/initialization_setup_page.png)

按照初始化向导的提示填写：管理员用户名、密码、站点运行端口、日志级别、mysql信息以及redis信息等（默认信息不懂的话不要动）

![](./images/initialization_wizard_form.png)

填写完后点击确认（系统会自动按照填写的信息完成初始化，导入sql、配置文件生成等），出现下面界面即为成功，重启即可

![](./images/initialization_success_page.png)

### 启动测试

再次运行系统

```bash
java -jar dimstack-1.0-SNAPSHOT.jar
```

运行后能看到主页正常加载即为成功

![](./images/homepage_loaded_successfully.png)

### systemd自启

#### 创建服务文件

```bash
sudo vim /etc/systemd/system/dimstack.service
```

#### 写入下面内容（请根据自己服务器情况修改）

```bash
[Unit]
Description=Dim Stack Forum Backend Service
After=network.target mysql.service redis.service
Wants=mysql.service redis.service

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/root/dimstack

Environment="JAVA_OPTS=-server -Xms512m -Xmx1g -XX:+UseG1GC -XX:+UseStringDeduplication -Dfile.encoding=UTF-8"

ExecStart=/bin/sh -c 'exec java $JAVA_OPTS -jar dimstack-1.0-SNAPSHOT.jar'

SuccessExitStatus=143

Restart=always
RestartSec=15

StartLimitInterval=600s
StartLimitBurst=5

ProtectSystem=full
# 如果需要访问用户目录下的文件，请改为"ProtectHome=false"
ProtectHome=true
PrivateTmp=true
PrivateDevices=true
NoNewPrivileges=true
RestrictSUIDSGID=true
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6

OOMPolicy=continue
LimitNOFILE=65535

StandardOutput=journal
StandardError=journal
SyslogIdentifier=dim_stack

[Install]
WantedBy=multi-user.target
```

![](./images/systemd_service_file_config.png)

#### 重载systemd配置

```bash
systemctl daemon-reload
```

![](./images/systemd_daemon_reload_command.png)

#### 启动服务

```bash
sudo systemctl start dimstack
```

![](./images/start_dimstack_service_command.png)

#### 检查状态

```bash
sudo systemctl status dimstack
```

![](./images/check_dimstack_service_status_command.png)

#### 设置开机自启

![](./images/enable_dimstack_autostart_command.png)
