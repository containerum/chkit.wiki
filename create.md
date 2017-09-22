The chkit create command creates one of 3 types of objects:

+ *Deployment*
+ *Pod*
+ *Service*

from JSON file.
You can create JSON file using templates.

### Command syntax

`chkit create` has to be executed with one mandatory parameter:

| Flag          | Parameter | Description       |
|---------------|----------|----------------|
| `--file` или `-f` | FILE     | JSON file name |


**Optional parameters:**

| Flag          | Parameter | Description                                        |
|---------------|----------|-------------------------------------------------|
| `--help` или `-h` |          | print usage info                         |
| `--debug` или `-d`    |          | print system info on command execution |

```
$ chkit [--debug -d ] create (-f FILE | --file FILE)[--help | -h]
```
### Example
```
$ chkit create -f MyDeploy.json

create... OK
```