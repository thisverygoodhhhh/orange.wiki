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

-----

新增：
1. `Host` 配合`nginx.conf` 更改host header。添加此栏是遇到了30x不能正常跳转问题。当把 `www.xxxx.com/uri1/uri` 映射到 `upstrem/uri` 上的时候，如果upstream 应用中有30x跳转则需要把 `www.xxxx.com/uri1` 配置到此栏目。
2. `upstream` 选择框。程序读取配置中 所有 `upstream` 块的名字选择后，名字会自动填写到负载一栏中。
