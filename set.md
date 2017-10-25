The `chkit set` command changes one of parameters in *Deployment*.

### Command syntax

To execute `chkit set`, you need to specify:

| Flag | Parameter        | Description                                                                        |
|------|-----------------|---------------------------------------------------------------------------------|
|      | KIND            | object type: *Deployment*                                                        |
|      | DEPLOY          | *Deployment*  name                                                                  |
|      | PARAMETER       | Parameter to be changed in *Deployment*. *Note*:  parameters available for changing:  image(application image);  replicas (number of application replicas);     |                                                              
|      | VALUE           | значение для PARAMETER                                                          |

**Optional parameters:**

| Flag               | Parameter  | Description                                                    |
|--------------------|-----------|-------------------------------------------------------------|
| `--help` or `-h`      |           | print usage info                                     |
| `--namespace` or `-n` | NAMESPACE | *Namespace* name. *Note*: the default value for NAMESPACE = default |
|  | CONTAINER | container name |
| `--debug` or `-d`     |           | print system info on command execution    |

```
$  chkit set KIND DEPLOY [CONTAINER] PARAMETER=VALUE [flags]
```
### Example

Set nginx image for an already running myapp application: 
```
$ chkit set deploy myapp image=nginx 
 
http://146.185.135.181:3333/namespaces/default/container/myapp 
set... OK
```