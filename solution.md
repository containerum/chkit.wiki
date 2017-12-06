The `chkit solution` command позволяет запускать solutions на плфтформе Containerum.
При создании Solution автоматически создается deploy и service к нему.

### Command syntax
To execute `chkit solution` command, you need to specify одну из команд:

| Command | Description                                                               |
|----------|------------------------------------------------------------------------|
| list     | Вывод списка Solution |
| run    | Запуск Solution    |                                                 |

и параметры:

| Flag                | Parameter       | Description                                                         |
|---------------------|----------------|------------------------------------------------------------------|
|  |   IMAGE             | image name                                         |                     

**Optional parameters:**

| Flag                | Parameter       | Description                                                         |
|---------------------|----------------|------------------------------------------------------------------|
| `--help` or `-h`       |                | print usage info                                          |
| `--env` or `-e`        | ENV            | environment variables for a container in the *Pod*                        |
| `--debug` or `-d`          |                | print system info on command execution                   |
|  | IMAGE            | environment variables for a container in the *Pod*                        |

```
$ chkit [--debug -d ] solution list|run IMAGE
[--env -e «KEY=VALUE»]
[--help | -h]
```

### Example
Запустим Solution для front-end разработчика:
```
$ chkit containerum/webpack-3.8-ssh-solution -e USER=react -e USER_PASS=12345678 -e NAME=sol -e CPU=500m -e RAM=500Mi
```