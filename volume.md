The `chkit volume` command prints the list of all user *Volumes*.

To get information about an volume with `chkit volume`, it is necessary to specify its name.

### Command syntax

There is no necessary parameters.

**Optional parameters:**

| Flag               | Parameter  | Description                                                                    |
|--------------------|-----------|-----------------------------------------------------------------------------|
|                    | NAME      | name of *Volume*                                                  |


```
$ chkit volume [NAME] [flags]
```
### Пример
```
$ chkit volume 
 
+----------------+------------+-----------------+ 
| LABEL          | SIZE (GIB) | STATUS          | 
+----------------+------------+-----------------+ 
| default-volume |    5       | created_success | 
+----------------+------------+-----------------+
```