

## 一、下载 Ollama 软件

Ollama 是本地大模型运行工具，可以在服务器、本地电脑跑大模型（qwen、llama 等）。

- 官网获取安装包，支持 Linux / Windows / Mac
- Linux 下一般是 `ollama` 安装脚本或者二进制包
- **作用**：简化大模型部署，一键拉取、运行模型

---

## 二、FileZilla 上传 Ollama 到服务器

FileZilla 是图形化 SFTP 客户端，用来在 Windows 本机和 Linux 服务器之间传输文件。

**连接参数**

| 项目 | 说明 |
|---|---|
| 协议 | SFTP（SSH 文件传输，端口默认 22，不是 FTP 的 21） |
| 主机 | 服务器公网 IP |
| 用户 | Linux 账号（root 或普通运维账号） |
| 密码/密钥 | 和 SSH 登录一致 |

**操作**：左侧是本地电脑文件，右侧是服务器目录；选中文件拖拽上传。

**替代方案**

```bash
# scp 命令
scp ollama root@服务器IP:/tmp
```

- `rz`：服务器安装 lrzsz，直接在终端上传。

**坑点**：安全组放行 22 端口；服务器防火墙拦截、账号权限不足都会上传失败。

---

## 三、安装 Ollama 软件

### 3.1 方式一：脚本在线安装（推荐联网环境）

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

脚本自动完成：下载程序、创建 `ollama` 运行用户、生成 systemd 服务文件。

### 3.2 方式二：离线包手动安装

1. 上传二进制包到服务器
2. 添加执行权限：`chmod +x ollama`
3. 移动到系统可执行目录：`mv ollama /usr/local/bin/`
4. 手动配置服务文件

### 3.3 验证安装成功

```bash
ollama --version
```

输出版本号代表安装完成。

> **补充**：默认 ollama 服务监听 `127.0.0.1:11434`，默认只允许本机访问，外部不能直接调用。

---

## 四、配置 Ollama 的 service 并启动服务

`systemd` 托管服务，实现后台常驻、开机自启、崩溃自动重启。

- 安装脚本自动生成服务文件：`/etc/systemd/system/ollama.service`
- 如果离线手动部署，需要自己编写 service 文件，配置运行用户、环境变量。

**常用操作命令**

| 操作 | 命令 |
|---|---|
| 重新加载 systemd 配置（新增/修改服务文件后必须执行） | `systemctl daemon-reload` |
| 启动 ollama 服务 | `systemctl start ollama` |
| 设置开机自动启动 | `systemctl enable ollama` |
| 查看运行状态，看是否正常、报错信息 | `systemctl status ollama` |
| 停止服务 | `systemctl stop ollama` |
| 重启服务 | `systemctl restart ollama` |

> **拓展**：如果要允许其他机器访问 ollama API，需要修改服务环境变量 `OLLAMA_HOST=0.0.0.0`，重启服务。

---

## 五、Ollama 本地运行 qwen2 模型

Qwen2 是阿里开源大模型，轻量、适合服务器本地部署。

```bash
ollama run qwen2
```

**执行逻辑**

- 如果本地没有 qwen2 模型，自动执行 `ollama pull qwen2` 下载
- 模型加载进内存/GPU，进入交互式对话终端

**交互方式**：直接输入问题，回车等待模型返回回答；输入 `/bye` 退出对话。

**区分两个命令**

- `ollama run`：下载 + 加载 + 进入对话
- `ollama pull`：只下载，不启动对话

> **注意**：模型体积大，提前预留磁盘空间；CPU 运行速度慢，大显存 GPU 推理更快。

---

## 六、Ollama 拉取模型和运行

**拉取模型**

`ollama pull 模型名称`：仅拉取下载模型，缓存到本地，预下载给后续使用。

```bash
ollama pull qwen2
ollama pull llama3
```

**运行模型**

`ollama run 模型名称`：优先加载本地已有的模型；不存在则自动拉取，然后启动对话。

**查看本地已下载的全部模型**

```bash
ollama list
```

**模型仓库**：ollama 官方库，支持 `qwen2`、`deepseek`、`llama3`、`phi3` 等。

---

## 七、删除指定的模型

模型占用磁盘空间大，不用的时候可以删除释放空间。

1. 查看本地模型列表：`ollama list`，拿到模型名字
2. 删除命令：

```bash
ollama rm qwen2
```

**说明**：直接删除模型文件；删除后再次 run，需要重新下载。

> **补充**：`ollama prune` 清理没有被使用的旧模型、缓存文件。

---

## 八、复制本地模型

适合离线服务器，服务器不能联网，不用重复拉取。

1. 在能联网的机器 `ollama pull` 下载好模型
2. ollama 模型默认存储路径：`/usr/share/ollama/.ollama/models`（不同版本路径略有差异）
3. 把整个 models 目录打包，传到离线服务器对应目录
4. 保证文件属主、权限为 ollama 用户
5. 执行 `ollama list` 校验，识别到模型即可直接 run

> 权限不对会识别失败；版本差距太大，模型可能不兼容。

---

## 九、源码编译 Python 3.11

Linux 系统自带 Python 版本经常偏低，源码编译可以自由指定版本。

**完整步骤**

**1. 安装编译依赖**

```bash
yum install -y gcc make zlib-devel bzip2-devel openssl-devel ncurses-devel readline-devel
```

**2. 官网下载 Python3.11 源码包，上传服务器解压**

```bash
tar -xf Python-3.11.x.tgz
cd Python-3.11.x
```

**3. 配置编译参数**

```bash
./configure --prefix=/usr/local/python3.11
```

`--prefix` 指定安装目录，不和系统自带 Python 冲突。

**4. 编译**

```bash
make
```

**5. 安装**

```bash
make install
```

**优缺点**：版本可控；缺点：编译时间长，依赖缺失直接报错，排错麻烦。

> **提醒**：不要随意替换系统自带 python，很多系统工具依赖自带版本。

---

## 十、配置 python3.11 软链接和安装 requests 模块

### 10.1 软链接

软链接即 `ln -s` 建立快捷方式，方便直接调用 `python3`、`pip3`。

```bash
ln -s /usr/local/python3.11/bin/python3.11 /usr/bin/python3
ln -s /usr/local/python3.11/bin/pip3.11 /usr/bin/pip3
```

验证版本：

```bash
python3 -V
```

### 10.2 requests 模块

requests 是 Python 最常用 HTTP 请求库，用来调用 ollama 提供的 API。

```bash
pip3 install requests
```

**作用**：程序发送 POST、GET 请求，对接 ollama 接口，实现代码调用大模型，脱离终端交互。

---

## 十一、Python 发起 request 请求

Ollama 自带 HTTP API，默认地址 `http://127.0.0.1:11434`。

**基础思路**：Python 用 requests 发送 POST 请求，把提示词发给 ollama，接收返回结果。

**简易流程**

1. 导入 `requests`
2. 定义请求地址、请求体（指定模型、prompt）
3. `requests.post()` 发送请求
4. 解析返回的 json，打印模型回答

**用途**：代码自动化调用大模型，做脚本、后端服务。

> 如果 ollama 只监听 127.0.0.1，外部机器访问不了。

---

## 十二、Python 获取 ollama 模型列表

Ollama 提供接口：`http://127.0.0.1:11434/api/tags`

接口返回 JSON，包含本机所有模型名称、大小、修改时间。

**Python 流程**

1. GET 请求访问这个接口
2. 使用 `.json()` 解析返回数据
3. 遍历打印模型名称、大小

**业务价值**：程序自动识别服务器有哪些模型，做下拉选择、自动调度。

---

## 十三、Python 实现命令行聊天

基于 requests 循环调用 ollama API，自己写一个简易对话程序。

**逻辑流程**

1. `while` 循环，持续读取用户输入
2. 判断输入退出词（如 `exit`）就结束程序
3. 将用户提问封装成请求发给 ollama API
4. 拿到返回结果，打印输出
5. 循环等待下一轮提问

> `ollama run` 是官方自带终端；自己写的 Python 聊天程序可以自定义逻辑、保存对话记录。

---

## 十四、Python 实现 Web 应用接口服务

一般用 Flask 或者 FastAPI 搭建后端服务。

**架构**

- 后端接收前端发来的提问
- 后端内部通过 requests 转发请求到 ollama 的 11434 接口
- 接收大模型返回结果，再返回给前端

**作用**：对外提供 Web API，网页、小程序、客户端都可以调用。

**示例流程**：前端页面 → Python 后端接口 → ollama → 返回回答。

---

## 十五、Nginx 展示前端界面

Nginx 在这里两个作用：静态资源服务 + 反向代理。

- **静态页面展示**：存放 html、css、js 前端页面，浏览器直接访问 Nginx 加载网页。
- **反向代理**：前端请求发给 Nginx，Nginx 转发给 Python 后端服务（Flask/FastAPI）。

**完整访问链路**

```
浏览器 → Nginx（80/443） → Python Web 后端 → Ollama（11434）
```

**配置要点**

- 静态站点 `root` 目录
- `proxy_pass` 转发规则，把接口请求转发到 Python 服务地址
- 安全组放行 80 端口

**优势**：Nginx 并发能力强、做负载均衡、静态资源加速、SSL 证书 https 加密。

---

## 十六、systemctl 管理服务

`systemctl` 是 systemd 系统管理器命令，Linux 主流服务管理方式，ollama、nginx、自定义 Python 后台服务都可以托管。

**常用全套命令**

| 操作 | 命令 |
|---|---|
| 启动服务 | `systemctl start 服务名` |
| 停止服务 | `systemctl stop 服务名` |
| 重启服务（修改配置后常用） | `systemctl restart 服务名` |
| 设置开机自启 | `systemctl enable 服务名` |
| 取消开机自启 | `systemctl disable 服务名` |
| 查看运行状态、报错日志 | `systemctl status 服务名` |
| 修改 service 文件后，重载配置 | `systemctl daemon-reload` |
| 查看服务日志（排查报错） | `journalctl -u 服务名 -f` |

**核心概念**：service 文件定义程序路径、运行用户、环境变量、重启策略。适合把自己写的 Python Web 程序注册成系统服务，后台跑、开机自动启动。

> （注：部分内容由豆包 AI 生成）
