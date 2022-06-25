# HTTP(s) Proxy

> 通过设置环境变量，Golang会自动配置代理

如果你有自己的代理服务器，那就很容易了，这也是一劳永逸的方法。直接设置环境变量 http_proxy 和 https_proxy 就行了：
```
export http_proxy=http://proxyAddress:port
export https_proxy=http://proxyAddress:port
```

比如我在局域网中共享了代理 192.168.21.1:1080：
```
$ export http_proxy=http://192.168.21.1:1080
$ export https_proxy=http://192.168.21.1:1080
```

