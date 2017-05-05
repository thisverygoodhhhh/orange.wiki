# headers 插件

>功能：在做反向代理的时候，添加、修改代理请求的請求頭。

图中实现的功能简要说明：

1. 只是针对 `uri` 能够匹配 `/good` 的请求
2. 如果请求 `header` 中 如果存在 `host1`  则不覆盖，否则使用图中的值。
3. 如果请求 `header` 中 如果存在 `good`  则会覆盖，不存在则增加。
4. 如果请求 `header` 中 如果存在 `uri`  则会覆盖，不存在则增加。其次会使用变量提取式中的表达式提取出来uri，并赋值。

![imgs/headers.png](imgs/headers.png)

## 注意事项总结
- proxy_pass默认会重写host，在常规的proxy_pass中，可能还是需要使用proxy_set_header命令修正Host头
- 有些头域，或者应该是HOP-BY-HOP头域没办法通过ngx.req.set_header设置，比如Connection、upgrade等等。 解决方式参考 https://github.com/sumory/orange/pull/106/files



---
其他一些参考资料
- https://groups.google.com/forum/#!topic/openresty/qsSBuymjHQU
- http://www.cnblogs.com/kyrios/p/ngx_lua-httpclient-using-capture-and-proxy.html
- https://openresty.org/download/agentzh-nginx-tutorials-zhcn.html#01-NginxVariables04
- http://nginx.org/en/docs/http/websocket.html
- http://nginx.org/en/docs/http/ngx_http_map_module.html#map
- https://github.com/openresty/lua-nginx-module/issues/521