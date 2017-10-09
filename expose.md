The `chkit expose` command creates a Service, which sets a protocol and list of all exposed ports. It also automatically creates a JSON file, which contains parameters for Service. The created file expose.json is kept in the directory `$HOME/.containerum/src/json_templates`.



### Command syntax

To execute chkit expose, you need to specify:

| Flag           | Parameter | Description                                                                                                                                                                                                                                                                                                                                                                |
|----------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                | KIND     | type of object: *Deployment*                                                                                                                                                                                                                                                                                                                                                 |
|                | NAME     | object name.<br/> _Note_: object name can only contain lower-case letters.                                                                                                                                                                                                                                                                                                   |
| `--ports` or `-p` | PORTS    | Input format:  <br/> <br/>To create an **external service**   <br/>PORTNAME:TARGETPORT[:PROTOCOL]  <br/> <br/>To create an **internal service**   <br/>PORTNAME:TARGETPORT:PORT[:PROTOCOL]     <br/><br/>PORTNAME – port name inside the service   <br/>TARGETPORT – port number inside the *Pod*  <br/>PORT – internal port number   <br/>PROTOCOL - TCP. <br/><br/>Note: The default value for PROTOCOL = TCP |

**Optional parameters:**

| Flag               | Parameter  | Description                                                         |
|--------------------|-----------|------------------------------------------------------------------|
| `--help` or   `-h`      |           | print usage info                                         |
| `--namespace` or `-n` | NAMESPACE | *Namespace*.  <br/>*Note*: the default value for NAMESPACE = default |
| `--debug` or `-d`         |           | print system info on command execution                |


```
$ chkit [--debug -d ] expose KIND NAME (-p --ports PORTS)[--namespace -n NAMESPACE][--help | -h]
```
**Example**
<br/>To create external service with TCP
```
$ chkit expose deploy myapp -p portname:2321:TCP

expose... OK
```
To create internal service with TCP
```
$ chkit expose deploy myapp -p portname:2321:2133:TCP

expose... OK
```