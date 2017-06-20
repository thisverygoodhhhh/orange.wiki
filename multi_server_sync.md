# 多台 orange 集群之间的同步

现在的orange 同步功能，当点击同步的时候，从保存到数据库的配置同步到本台机器。


`https://github.com/sumory/orange/compare/master...thisverygoodhhhh:dissync`

依赖 resty.http。可运行 make deps 解决，也可以自行解决。

orange.conf 的相关配置，含义解释如下：

```
#本机 7777 api 接口,开启 Http Basic 请求验证
"auth_enable": true,

#Http Basic 请求验证的用户名密码，可以有多组，有一组验证通过即认为验证通过。
"credentials": [
   {
       "username":"api_username",
        "password":"api_password"
   }
 ],


"multi_server": {
             # 本台机器启用同步功能，当本台机器接收到同步请求后，先从数据库同步本机配置，然后通知 servers 列表机器进行同步  
            "enable": true,  

            "servers": [
                {
                     # 被通知的机器上 orange api的 ip 、port
                    "host":"127.0.0.1",
                    "port":7777,
                     # 如果被通知的机器 api 接口,开启 Http Basic 请求验证，则需要做如下配置。如果没有配置，则认为其验证配置和本机配置的一致。
                    "credential":{
                      "username":"api_username",
                      "password":"api_password"
                    }
                },
                {
                  "host":"192.168.110.137",
                  "port":7777
                }
            ]
        }
```
