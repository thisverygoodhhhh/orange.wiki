# headers 插件
>功能：在做反向代理的时候，添加、修改代理请求的請求頭。

图中实现的功能简要说明：
1. 只是针对 uri 能够匹配 /good 的请求
2. 如果请求 header 中 如果存在 host1  则不覆盖，否则使用图中的值。
3. 如果请求 header 中 如果存在 good  则会覆盖，不存在则增加。
4. 如果请求 header 中 如果存在 uri  则会覆盖，不存在则增加。其次会使用变量提取式中的表达式提取出来uri，并赋值。

![imgs/headers.png](imgs/headers.png)


