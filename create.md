The chkit create command creates one of 2 types of objects:

+ *Deployment*
+ *Service*

from JSON file.
You can create JSON file using the example below.

### Command syntax

`chkit create` has to be executed with one mandatory parameter:

| Flag          | Parameter | Description       |
|---------------|----------|----------------|
| `--file` или `-f` | FILE     | JSON file name |


**Optional parameters:**

| Flag          | Parameter | Description                                        |
|---------------|----------|-------------------------------------------------|
| `--help` or `-h` |          | print usage info                         |
| `--debug` or `-d`    |          | print system info on command execution |

```
$ chkit [--debug -d ] create (-f FILE | --file FILE)[--help | -h]
```
### Example
```
$ chkit create -f MyDeploy.json

create... OK
```
To create for example nginx *Deployment* you can use this template:

```
{
    "kind": "Deployment",
    "metadata": {
        "labels": {},
        "name": "nginx"
    },
    "spec": {
        "replicas": 2,
        "template": {
            "metadata": {
                "labels": {},
                "name": "nginx"
            },
            "spec": {
                "containers": [
                    {
                        "command": [
                            "ls"
                        ],
                        "env": [
                            {
                                "name": "PORT",
                                "value": "80"
                            },
                            {
                                "name": "IP",
                                "value": "0.0.0.0"
                            },
                            {
                                "name": "testenv",
                                "value": "testval"
                            }
                        ],
                        "image": "nginx",
                        "name": "nginx",
                        "ports": [
                            {
                                "containerPort": 80
                            },
                            {
                                "containerPort": 443
                            }
                        ],
                        "resources": {
                            "requests": {
                                "cpu": "200m",
                                "memory": "256Mi"
                            }
                        },
                        "volumeMounts": [
                            {
                                "name": "default-volume",
                                "mountPath": "/var/lib/nginx",
                                "subPath": "nginx/data"
                            }
                        ]
                    }
                ],
                "volumes": [
                    {
                        "name": "default-volume"
                    }
                ]
            }
        }
    }
}	
```
To create *Service* for nginx you can use this template:

```
{
    "kind": "Service",
    "metadata": {
        "labels": {
            "37a8eec1ce19687d132fe29051dca629": "nginx",
            "external": "true"
        },
        "name": "nginx-3198"
    },
    "spec": {
        "ports": [
            {
                "targetPort": 80,
                "name": "http",
                "protocol": "TCP"
            },
            {
                "targetPort": 443,
                "name": "https",
                "protocol": "TCP"
            }
        ],
        "selector": {
            "37a8eec1ce19687d132fe29051dca629": "nginx"
        }
    }
}
```
