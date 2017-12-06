The `chkit solution` command launch solutions on Containerum platform.

Command automatically creates a Deployment and Service.

### Command syntax
To execute `chkit solution` command, you need to specify одну из команд:

| Command | Description                                                               |
|----------|------------------------------------------------------------------------|
| list     | print list of Solutions |
| run    | launch Solution    |                                                 |

and parameter:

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
Let's launch Solution for a front-end developer:
```
$ chkit containerum/webpack-3.8-ssh-solution -e USER=react -e USER_PASS=12345678 -e NAME=sol -e CPU=500m -e RAM=500Mi
```