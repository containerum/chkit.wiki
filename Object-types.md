Containerum CLI offers access to four types of objects: **_Namespace_**, **_Deployment_**, **_Pod_**, **_Service_**.

Containerum CLI allows managing three types of objects, switching between **_Namespaces_**.

**_Namespace_** is an isolated environment that unites all objects of a user or a user group into a single space, utilizing allocated memory span and CPU resources.

**_Deployment_** is a controller that manages one or several containers, united into _Pods_.

**_Pod_** is a group, consisting of one or several containers. _Pod_ utilizes the allocated memory span and CPU resources, indicated in the _Namespace_.

**_Service_** is an object that provides shared access to _Pod_.

**_Volume_** is the external volume in which the data is stored. Volume is mounted in the container when it is started.

### List of synonyms

    * Deployment: deploy, deployment, deployments 
    * Pod: po, pod, pods 
    * Service: svc, service, services 

