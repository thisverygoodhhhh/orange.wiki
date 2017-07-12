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
1. `Host` 配合`nginx.conf` 更改host header。
2. `upstream` 选择框。程序读取配置中 所有 `upstream` 块的名字选择后，名字会自动填写到负载一栏中。
----


## Tips: 问题

#### 不能做请求-响应的双向替换。

```
location /pppppp{

    proxy_pass http://upstream/xxx
}

```

对于nginx 配置此项配置，是可以做双向替换。就是当`www.xxxx.com/pppppp`请求命中上面的 `location` 的结果的时候， `upstream` 响应结果中的 `upstream` 里面的上游服务器的地址会被替换回 `www.xxxx.com/pppppp`

此插件不能做请求-响应的双向替换。当把请求 `www.xxxx.com/uri1` 映射到 `upstrem` 的时候，不能把响应结果中的`upstream` 反过来替换为 `www.xxxx.com/uri1`。

#### 使用注意

1. 为什么添加`Host`此栏？
    实践中使用此插件遇到了30x不能正常跳转问题。当把 `www.xxxx.com/uri1/uri` 映射到 `upstrem/uri` 上的时候，如果upstream 应用中有30x跳转则需要把 `www.xxxx.com/uri1` 配置到此栏目。
2. 为什么不使用 headers 插件修改？
    headers 插件底层使用ngx.req.set_header 函数做修改`www.xxxx.com/uri1`这种格式，其不能成功设置。这里使用的proxy_set_header命令做的修改。
3. web中<a herf='/url'>绝对路径需要改成相对路径
