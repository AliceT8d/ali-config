# 编译安装 OPENSSL
> 这个部分是可选的。目前 fedora 官方打包的 openssl 在编译的时候裁剪了国密系列的算法，我本人有一些这方面的开发需求。

## 编译安装步骤
- 从 github 下载最新的打包好的 [openssl 源码](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1)，我这里编译的是 openssl 4.1.1（写文档时最新），并校验文件哈希值
  ```bash
  wget https://github.com/openssl/openssl/releases/download/openssl-4.1.1/openssl-4.1.1.tar.gz
  sha256sum openssl-4.1.1.tar.gz
  ```

- 准备路径，我希望我自己的编译的头文件和库不污染系统环境
  ```bash
  mkdir -p ~/.dev/usr
  ```

- 编译安装，注意提前安装相关的依赖
  ```bash
  tar -xf ./openssl-4.1.1.tar.gz && cd openssl-4.1.1
  ./Configure --prefix=$HOME/.dev/usr '-Wl,-rpath,$(LIBRPATH)' && make -j$(nproc) install
  ```
