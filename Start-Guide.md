1. Before you begin using the platform, you have to create an account by registering with [containerum.com](https://containerum.com).

2. Next download and install Containerum CLI with binaries for [MacOs](https://web.api.containerum.io:5000/download/chkit?os=mac_x64), [Ubuntu x32](https://web.api.containerum.io:5000/download/chkit?os=linux_x86), [Ubuntu x64](https://web.api.containerum.io:5000/download/chkit?os=linux_x64), [Windows x32](https://web.api.containerum.io:5000/download/chkit?os=windows_x86) and [Windows x64](https://web.api.containerum.io:5000/download/chkit?os=windows_x64).

You can work with Containerum CLI through Terminal.

3. Launch Terminal on your computer.

4. Follow the [installation instructions](https://github.com/containerum/chkit/wiki/Installing-Containerum-CLI-from-binaries)

5. To access your account use the command `chkit login`, enter the username and password that you used to register with containerum.io.

6. Check the list of available _Namespaces_:
```
$ chkit get ns
```

7. Select _Namespace_.

User _Namespace_ is initially set as _default_.
If you have several _Namespaces_, you can clearly indicate the one you need by selecting it among the available ones. 

    $ chkit config --set-default-namespace NAMESPACE

where NAMESPACE is _Namespace_ name.

8. Now you can launch your first application with our tutorial [Hello, world! it’s Containerum!](https://containerum.com/fast-deploy/hello-world)