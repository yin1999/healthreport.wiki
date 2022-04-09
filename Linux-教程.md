以下仅针对 Debian/Ubuntu 编译流程做详细说明，其它 Linux 发行版请参考并安装相关依赖。发行版提供 `Linux-amd64` 二进制文件，若是 Linux/x64 用户，可直接下载并转到[使用说明](#使用说明)。

## 配置开发环境

请安装依赖：[Golang](https://golang.google.cn/)、[git](https://git-scm.com/)、[make](https://www.gnu.org/software/make/)、[tesseract-ocr 4.x](https://github.com/tesseract-ocr/tessdoc)。因 `Golang` 依赖 17.x 及以上版本，请自行参考：[golang.google.cn/doc/install](https://golang.google.cn/doc/install)。

```bash
sudo apt install git make libtesseract-dev -y
```

## 下载源码、编译

```bash
# 配置Goproxy
go env -w GOPROXY=https://mirrors.aliyun.com/goproxy/,direct  

# 下载编译
git clone --depth 1 https://github.com/yin1999/healthreport.git
cd healthreport
make # 若没有安装make，可以使用命令: go run _script/make.go 代替
```

## 使用说明

软件使用依赖 [tesseract-ocr 4.x](https://github.com/tesseract-ocr/tessdoc)、[digists_model](https://github.com/Shreeshrii/tessdata_shreetest/blob/master/digits.traineddata)：

### 安装 `tesseract-ocr 4.x`

```bash
# 已被包含在 `libtesseract-dev` 中，源码编译安装可跳过此步
sudo apt install git make libtesseract4 -y
```

### 下载 ocr 模型并导入

```bash
# 请根据实际系统环境选择下载位置，以下下载位置仅针对 Debian 10/11
curl https://raw.githubusercontent.com/Shreeshrii/tessdata_shreetest/226419f02431675e24c9937643ce42f3675e2b56/digits.traineddata \
    -o /usr/share/tesseract-ocr/4.00/tessdata/digits.traineddata
```

### 运行/测试

```bash
# example(set punch time as 9:52)
./healthreport -u username -p password -t 9:52
# 可使用 -save 参数保存账户信息至文件，第二次启动程序时可不设置用户名、密码两个参数（仅使用: ./healthreport -t 9:52）
```

推荐使用 [systemd](https://systemd.io/)(`recommend`，支持配置开机自启，[使用说明](#systemd-使用说明))或者 [screen](https://www.gnu.org/software/screen/) 管理打卡进程。

#### systemd 使用说明

使用前，请先授予可执行权限：

```bash
chmod +x ./_script/run.sh
```

- 安装服务

	```bash
	# 
	sudo ./_script/service.sh install <username> <password> [punchTime]

	# 若已创建 account.json，可直接使用以下命令安装服务
	sudo ./_script/service.sh install [punchTime]
	```

- 卸载服务

	```bash
	sudo ./_script/service.sh uninstall
	```

- 启动服务

	```bash
	sudo systemctl start healthreport.servie
	```

- 设置开机自启

	```bash
	sudo systemctl enable healthreport.servie
	```

## 其它说明

1. 查看版本信息

	```bash
	./healthreport -v
	```

2. 帮助信息（提供程序的所有命令行参数）

	```bash
	./healthreport -h
	```
