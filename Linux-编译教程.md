以下仅针对 Debian/Ubuntu 编译流程做详细说明，其它 Linux 发行版请参考并安装相关依赖。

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
