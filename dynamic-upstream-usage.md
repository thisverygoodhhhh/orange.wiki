## 由来

此插件根据rewrite 修改而来，故使用方式和rewrite 插件一样。只多出了负载一栏。

负载一栏填写 nginx.conf 配置中 upstream 对应的名字。

## 功能

1. 动态的选择配置中的 upstream 

比如对于满足下图中配置的请求： http://domain.com/good/ddd 

内部将会使用 prxoy_pass 反向代理到 名字为 default_upstream 的upstream 中。


等效于在location中配置：

```
location /{
    rewrite ^/good(.*) /$1 break;
    proxy_pass http://default_upstream;
}
```

![imgs/dynamic-upstream-1.png](imgs/dynamic-upstream-1.png)

