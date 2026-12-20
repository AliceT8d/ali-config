# 安装 Helium 浏览器

> fedora 官方仓库的 firefox 在播放B站视频的时候会有一些问题，还得是 chromium 系列。其中我个人最喜欢的是 Helium。

## 安装流程

1. 启用 [Helium COPR](https://copr.fedorainfracloud.org/coprs/imput/helium/)
  ```bash
  sudo dnf copr enable imput/helium  
  ```

2. 安装 Helium
  ```bash
  sudo dnf install helium-bin
  ```
