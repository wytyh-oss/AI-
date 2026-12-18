# Day4 Linux 笔记

## 一、管道符统计行数

### wc 统计文件总行数

```bash
cat test.txt | wc -l
```

## 二、查看网卡信息

### 查看指定网卡（ens33）的单独信息

```bash
ip a show ens33
```

### 获取指定网卡 IP 所在那一行

```bash
ip a show ens33 | head -3 | tail -1
```

拆解说明：

- `ip a show ens18`：输出 ens18 网卡全部信息
- `head -3`：只保留前 3 行
- `tail -1`：在前 3 行里面拿最后 1 行，刚好是 `inet` 那一行（IP 行）

## 三、grep 文本内容搜索

### 常用选项

| 选项 | 作用 |
| ---- | ---- |
| `-i` | 忽略大小写 |
| `-n` | 显示匹配行号 |
| `-c` | 只统计匹配到的行数（不输出内容） |
| `-v` | 反向匹配，显示不匹配的行 |

### 正则小记号

- `^root`：以 root 开头
- `bash$`：以 bash 结尾

> 多个参数可以合并写，如 `-in`、`-ic`、`-iv`。

### 示例

```bash
# 1. 不区分大小写，找包含 root 的行，并且显示行号
grep -in 'root' /data/passwd

# 2. 不区分大小写，统计包含 root 的行数
grep -ic 'root' /data/passwd

# 3. 不区分大小写，找以 root 开头的行
grep -i '^root' /data/passwd

# 4. 不区分大小写，找以 bash 结尾的行
grep -i 'bash$' /data/passwd

# 5. 不区分大小写，找不包含 root 的行
grep -iv 'root' /data/passwd
```

## 四、tar 打包压缩笔记

### 为什么要打包压缩

1. 备份目录 / 多个文件
2. 批量传输多个文件
3. 节省磁盘空间（文本、代码效果明显）
4. 部署程序、配置文件

### 打包压缩

```bash
# gzip 压缩（生成 .tar.gz）
tar -czf xx.tar.gz data

# bzip2 压缩（生成 .tar.bz2）
tar -cjf xx.tar.bz2 data

# xz 压缩（生成 .tar.xz）
tar -cJf xx.tar.xz data
```

打包压缩选项说明：

| 选项 | 含义 |
| ---- | ---- |
| `-v` | 显示详细过程（verbose），一般打包/解压时不加 |
| `-c` | 创建压缩包（create） |
| `-z` | 使用 gzip 压缩，生成 `.tar.gz` |
| `-j` | 使用 bzip2 压缩，生成 `.tar.bz2` |
| `-J` | 使用 xz 压缩，生成 `.tar.xz` |
| `-f` | 指定归档文件名称（file），**必须放在所有参数最后** |

### 解压

```bash
# 自动识别格式解压
tar -xf xx.tar.gz
tar -xf xx.tar.bz2
tar -xf xx.tar.xz

# 解压到指定目录
tar -xf xx.tar.gz -C /usr/local/
```

解压选项说明：

| 选项 | 含义 |
| ---- | ---- |
| `-v` | 显示详细过程（verbose），一般不加 |
| `-x` | 解压包（extract） |
| `-f` | 指定归档文件名称（file），**必须放在所有参数最后** |
| `-z` | gzip 格式（`.tar.gz`） |
| `-j` | bzip2 格式（`.tar.bz2`） |
| `-J` | xz 格式（`.tar.xz`） |
| `-C` | 指向新的解压目录，**只能在解压时使用** |

### 查看压缩包内文件列表

```bash
tar -tf xx.tar.gz
```

| 选项 | 含义 |
| ---- | ---- |
| `-t` | 列出归档内容 |
| `-f` | 指定归档文件名称（file），**必须放在所有参数最后** |

---





## 10. 【知道】tar 对目录进行打包压缩处理

tar 可以对整个目录打包，并配合压缩参数一起使用。

```bash
# 打包并压缩目录（gzip 格式）
tar -czf dir.tar.gz /path/to/dir
```

- `-c`：创建压缩包（create）
- `-z`：使用 gzip 压缩
- `-f`：指定归档文件名，必须放在所有参数最后

## 11. 【知道】tar 对文件进行打包压缩处理

```bash
# 打包压缩单个或多个文件
tar -czf files.tar.gz a.txt b.txt
```

和目录打包的语法一致，只是操作对象换成了文件列表。

## 12. 【知道】tar 实现打包压缩备份方案

适合做服务器备份：把目录和重要配置一起打包，方便迁移和恢复。

- 打包后是单个文件，传输、拷贝更方便
- 可以写进脚本配合定时任务做定期备份
- 备份完成后建议校验内容是否完整，并另存一份到其他位置

## 13. 【知道】tar 实现解压压缩处理

```bash
# 通用解压（可自动识别 gz/bz2/xz）
tar -xf xxx.tar.gz

# 解压到指定目录
tar -xf xxx.tar.gz -C /目标路径
```

- `-x`：解压（extract）
- `-C`：指定解压目录，只能在解压时使用

## 14. 【知道】zip 压缩和解压缩命令说明

zip 是 Linux 和 Windows 都通用的压缩格式。

| 命令 | 作用 |
| ---- | ---- |
| `zip` | 压缩 |
| `unzip` | 解压 |

CentOS/麒麟等系统若没有该命令，先 `dnf install zip unzip -y`。

## 15. 【知道】zip 对目录进行压缩

```bash
# -r 递归压缩整个目录
zip -r test.zip testdir/
```

- `-r`：递归，包含子目录和子文件

## 16. 【知道】zip 对文件进行压缩

```bash
zip files.zip 1.txt 2.txt
```

## 17. 【知道】unzip 进行解压处理

```bash
# 解压到当前目录
unzip test.zip

# 解压到指定目录（目录不存在会自动创建）
unzip test.zip -d /tmp/
```

- `-d`：指定解压目标目录

## 18. 【知道】Linux 中软件包管理

Linux 上安装软件一般通过包管理器，不必自己编译。

- `rpm`：底层包格式与工具，安装的是本地 `.rpm` 文件
- `dnf`：rpm 系列的高级包管理器，从软件仓库下载，能自动处理依赖
- 主要能力：安装、卸载、查询、更新软件

## 19. 【了解】rpm 安装、卸载和查询软件

```bash
# 安装 rpm 包
rpm -ivh xxx.rpm

# 查询某软件是否安装
rpm -qa | grep nginx

# 查询软件安装了哪些文件
rpm -ql nginx

# 卸载
rpm -e 软件名
```

缺点：rpm 不会自动解决依赖，缺依赖会直接报错。

## 20. 【了解】dnf 软件仓库介绍和 ping 命令检查网络

- dnf 仓库：线上的软件源，存放大量 rpm 包和依赖信息
- 仓库配置文件一般在 `/etc/yum.repos.d/` 目录下
- `ping`：测试主机间的网络连通性

```bash
ping baidu.com
```

装软件前先 ping 一下，能快速判断是不是网络问题。

## 21. 【回顾】rpm 和 dnf 仓库回顾说明

- `rpm`：底层工具，操作本地 rpm 包，不自动处理依赖
- `dnf`：基于 rpm，从仓库下载软件，自动安装依赖
- 实际工作中优先用 dnf，只有没有网络或指定本地包时才用 rpm

## 22. 【重点】dnf 安装 nginx 软件

```bash
dnf install nginx -y
```

- `-y`：全程自动确认，不用手动输入 y
- 安装完成后可用 `nginx -v` 查看版本

## 23. 【扩展】dnf 安装的软件所在路径

nginx 常见安装位置：

| 内容 | 路径 |
| ---- | ---- |
| 主程序 | `/usr/sbin/nginx` |
| 配置文件 | `/etc/nginx/nginx.conf` |
| 网站根目录 | `/usr/share/nginx/html` |
| 日志 | `/var/log/nginx/` |

查询某软件安装了哪些文件：

```bash
rpm -ql nginx
```

## 24. 【知道】dnf 卸载软件

```bash
dnf remove nginx -y
```

卸载前先 `systemctl stop nginx`，避免服务还在运行。

## 25. 【了解】dnf 更新软件

```bash
# 更新指定软件
dnf update nginx

# 更新本机所有可更新的软件
dnf update
```

生产环境不建议无脑全量更新，容易引起版本兼容问题。

## 26. 【了解】dnf 查找软件包

```bash
dnf search nginx
```

不知道准确包名时，先用 search 搜关键词。

## 27. 【知道】dnf 检查软件是否已安装

```bash
# 方法一：dnf 列出已安装的包再筛选
dnf list installed | grep nginx

# 方法二：查看软件详细信息（未安装会提示错误）
dnf info nginx

# 方法三：rpm 查询（最直接）
rpm -q nginx
```

- `rpm -q 包名` 必须有输出才算已安装
- 没安装会提示 `package nginx is not installed`

## 28. 【知道】systemctl 管理 nginx 服务

```bash
# 启动服务
systemctl start nginx

# 停止服务
systemctl stop nginx

# 重启服务（先停再启，配置文件改动大时用）
systemctl restart nginx

# 重载服务（重新读取配置，不断开连接）
systemctl reload nginx

# 查看服务状态
systemctl status nginx
```

| 命令 | 作用 |
| ---- | ---- |
| `start` | 启动 |
| `stop` | 停止 |
| `restart` | 重启 |
| `reload` | 重载配置（推荐，nginx 修改配置常用） |
| `status` | 查看运行状态 |

`status` 输出里看到 `active (running)` 表示服务正常运行。

## 29. 【了解】systemctl 设置开启是否启动

开机自启指服务器重启后服务自动拉起。

```bash
# 设置开机自启
systemctl enable nginx

# 关闭开机自启
systemctl disable nginx

# 查看是否已设置开机自启
systemctl is-enabled nginx
```

> 注意：`start` 只管本次运行，`enable` 才管开机自启，两个要分别设置。

## 30. 【扩展】修改 nginx 默认首页

nginx 默认首页文件：

```bash
/usr/share/nginx/html/index.html
```

两种修改方式：

```bash
# 方式一：直接覆盖内容
echo "<h1>Hello Nginx</h1>" > /usr/share/nginx/html/index.html

# 方式二：编辑文件
vim /usr/share/nginx/html/index.html
```

改完后在浏览器访问服务器 IP 就能看到新页面。

> 如果改了没生效：清一下浏览器缓存，或 `systemctl reload nginx`。

## 31. 【了解】系统日志查询 journalctl 命令

journalctl 是 systemd 的日志查询工具，集中查看系统和服务日志。

```bash
# 查看全部日志
journalctl

# 查看 nginx 服务的日志
journalctl -u nginx

# 实时跟踪日志（类似 tail -f）
journalctl -f

# 只看最新 20 行
journalctl -n 20

# 只看本次开机以来的日志
journalctl -b
```

| 选项 | 作用 |
| ---- | ---- |
| `-u` | 指定服务（unit） |
| `-f` | 实时跟踪输出 |
| `-n` | 显示最后 N 行 |
| `-b` | 只看本次启动的日志 |

## 32. 【了解】journalctl 查看日志区间和错误级别

### 按时间区间查

```bash
# 查看今天的日志
journalctl --since today

# 查看指定时间段
journalctl --since "2026-12-18 09:00:00" --until "2026-12-18 12:00:00"

# 查看最近 30 分钟的日志
journalctl --since "30 min ago"
```

### 按错误级别查

```bash
# 只看 error 级别及以上
journalctl -p err

# 只看 warning 及以上
journalctl -p warning

# 组合：指定服务 + 严重错误
journalctl -u nginx -p err --since today
```

级别从高到低：`emerg` > `alert` > `crit` > `err` > `warning` > `notice` > `info` > `debug`，`-p err` 表示 err 及更高级别都显示。

> 提示：journalctl 默认日志不持久化，重启后可能丢失；要长期保存需在 `/etc/systemd/journald.conf` 中设置 `Storage=persistent`。

