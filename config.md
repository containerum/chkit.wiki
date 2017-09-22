The `chkit config` command allows setting a default CLI configuration, used by other commands.

### Синтаксис команды

To run `chkit config`, you need to specify:

| Flag                                  | Parameter      | Description                                                                                                                |
|---------------------------------------|----------------|----------------------------------------------------------------------------------------------------------------------------|
| `--set-token` or `-t`                     | TOKEN          | token,value                                                                                                                |
| `--set-default-namespace` or `-n`         | NAMESPACE      | Namespace name. Note: the default value for,NAMESPACE = default                                                            |
| `--set-http-server-address` or `-H`       | HTTPSERVERADDR | HTTP address of API server Note: the default value for,HTTPSERVERADDR = "http://sdk.containerum.io:3333" Value type:string |
| `--set-http-server-timeout`             | HTTPSERVERTIME | HTTP server timeout Note: the default value for,HTTPSERVERADDR = 10s Value type:duration                                   |
| `--set-tcp-buffer-size`                 | TCPBUFFER      | TCP buffer size Note: the default value for TCPBUFFER = 1024 Value type:int                                                |
| `--set-tcp-server-address` or `-T` | TCPSERVERADDR  | TCP address of API server Note: the default value for TCPSERVERADDR = "sdk.containerum.io:3000" Value type:string          |
| `--set-tcp-server-timeout`     | TCPSERVERTIME  | TCP server timeout Note: the default value for TCPSERVERTIME = 10s Value type:duration                                     |

### Optional parameters:

| Flag          | Parameter | Description                                        |
|---------------|----------|-------------------------------------------------|
| `--help` или `-h` |          | print usage info                        |
| `--debug` или `-d `   |          | print system info on command execution |

```
$ chkit config [--debug -d ] (--set-token -t TOKEN  | --set-default-namespace -n NAMESPACE | --set-http-server-address -H HTTPSERVERADDR | --set-http-server-timeout HTTPSERVERTIME | --set-tcp-buffer-size TCPBUFFER | --set-tcp-server-address -T TCPSERVERADDR | --set-tcp-server-timeout TCPSERVERTIME )[--help | -h]

```
**Пример**
```
$ chkit config 
 
Token:  QA0u64rOkTtCxxxxxxxxxxliUAnBnPlCbGQfpCQpzqM=
Namespace:  default
HTTP API
Server:  http://sdk.containerum.io:3333
Timeout:  10s
TCP API
Server: sdk.containerum.io:3000
Buffer size:  1024
Timeout:  10s
```