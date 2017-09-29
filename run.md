The `chkit run` command creates a _Deployment_ and automatically generates a JSON file which contains _Deployment_ parameters. The `run.json` file is saved in the directory `$HOME/.containerum/src/json_templates`.

### Command syntax
To execute `chkit run` command, you need to specify:

| Flag                  | Parameter | Description                                                               |
|----------------------|----------|------------------------------------------------------------------------|
|                | NAME     | Object name. 
_Note_: object name can only contain lower-case letters |
| `--image` или `-i` | IMAGE    | image name                                                             |
| `--configure`    |          | option to use step-by-step input of parameters in dialogue mode                                |

**Optional parameters:**

| Flag                | Parameter       | Description                                                         |
|---------------------|----------------|------------------------------------------------------------------|
| `--help` or `-h`       |                | print usage info                                          |
| `--env` or `-e`        | ENV            | environment variables for a container in the *Pod*                        |
| `--ports` or `-p`      | PORTS          | ports to be opened                                     |
| `--replicas` or `-r`   | REPLICAS_COUNT | number of replicas for *Pod*
_Note_: the default value for REPLICAS_COUNT = 1                                       |
| `--memory or -m`     | MEMORY         | количество памяти RAM на *Pod*                                     |
| `--cpu` or `-c`        | CPU            | выделенная часть ресурсов CPU доступная *Pod*                      |
| `--commands` or `-cmd` | COMMANDS       | команды, которые будут выполнены при запуске контейнера в *Pod*    |
| `--labels` or `-ls`    | LABELS         | теги для *Deployment*. У всех *Pod* в *Deployment* одни и те же теги   |
| `--namespace` or `-n`  | NAMESPACE      | название *Namespace*. _Примечание:_ по умолчанию NAMESPACE = default |
| `--debug` or `-d`          |                | вывод системной информации о выполнении команды                  |
| `--volume` or `-v`         |                |монтирование *Volume*|

```
$ chkit [--debug -d ] run NAME
--configure |
--image -i IMAGE
[--env -e «KEY=VALUE»]
[--volume -v «volumeLabel1=mountPath1»]\ 
[--port -p PORT]
[--replicas -r REPLICAS_COUNT]
[--memory -m MEMORY]
[--cpu -c CPU]
[--command -cmd COMMAND]
[--labels -ls «KEY=VALUE»]
[--namespace -n NAMESPACE]
[--help | -h]
```

Альтернативный вариант вызова команды `chkit run`, используя флаг `--configure`:

```
$ chkit run NAME --configure
```

Далее необходимо ввести единственный обязательный параметр - имя образа приложения. Все остальные необязательные параметры, описанные выше, будут предложены для ввода в диалоговом режиме, но их можно будет пропустить.

### Единицы измерения CPU и RAM

Ресурсы CPU измеряются в cpus. Доступны для использования как целые, так и дробные значения. Используйте суффикс m (mili, мили).
Например, CPU = 100m = 100mcpu = 0.1cpu.

Ресурсы RAM измеряются в байтах. Доступны для использования как целые, так и дробные значения. Используйте суффиксы Mi(Mega, мега) и Gi(Giga, гига).
Например, RAM = 1,28e+8байт = 128Mi = 128Mb = 0,128Gi = 0,128Gb.

**Пример**
```
$ chkit run myapp --configure 
 
Enter image:
nginx 
Enter ports (8080 ... 4556):
80 
Enter labels (key=value ... key3=value3):app=nginx type=local 
Enter commands (command1 ... command3): 
Enter environ variables (key=value ... key3=value3):
Enter volumes (volumeLabel1="mountPath1" ...
volumeLabelN="mountPathN"): default-volume="/data"
Enter  CPU cores count(*m):
100m 
Enter memory size(*Mi | *Gi):
200Mi
Enter  replicas count:2 
 
run... OK
```