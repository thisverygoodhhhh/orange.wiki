本repo  master 已经合并这个功能。

如需集成请合并单独的分支： 
https://github.com/thisverygoodhhhh/orange/commits/kafka-log-collect 

## 简介
将经过网关的整个请求、响应头发送到 kafka，供后续处理使用。

## 插件安装

依赖 https://github.com/doujiang24/lua-resty-kafka

在项目根目录，运行 make deps 解决相关依赖。

## 配置

在 conf/orange.conf  中添加如下配置。 

可参考 https://github.com/thisverygoodhhhh/orange/blob/bd67edc4dfcae69242b31b56592d015263b23407/conf/orange.conf.example

```
    "plugin_config":{
        "kafka":{
            "broker_list":[
                {
                    "host":"127.0.0.1",
                    "port":9092
                }
            ],
            "producer_config":{
                "producer_type":"async"
            },

            "topic":"test"
        }
    },

```

插件使用 nginx 内置变量 `server_addr` 获取当前机器 ip。

listen 需要做相关配置，一般格式为 `listen 对外ip:port bind` 。

`server_addr` 内置变量使用 具体参见文档 https://nginx.org/en/docs/http/ngx_http_core_module.html#var_server_addr 