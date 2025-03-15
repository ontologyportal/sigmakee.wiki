[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

# Windows Subsystem for Linux (WSL)
WSL is a way to run Linux on a Windows machine.

Open up CMD prompt and install WSL version 2. [Detailed instructions here.](https://learn.microsoft.com/en-us/windows/wsl/install)

```
    wsl –-install
```

Set a username and a password. After installed, to open a Linux terminal, just open WSL as you would any other windows application. Upon opening, you will see a Linux command line interface. WSL has access to a separate Linux filesystem that can be conveniently browsed in Windows explorer.


Follow Linux install instructions on:
* [Linux Install Instructions](https://github.com/ontologyportal/sigmakee/wiki/Linux-installation)


```
    .bashrc already existed in home directory. Did not update path.
    echo "alias dir='ls --color=auto --format=vertical -la'" >> .bashrc
    Manually changed with "nano .bashrc" HISTSIZE=10000 and HISTFILESIZE=100000
    mkdir /home/theuser/Programs
    cd Programs
    sudo apt-get install openjdk-23-jdk
    (This step might not be necessary, I'd try without it first) echo "export JAVA_HOME=/usr/lib/jvm/java-23-openjdk-amd64/jre" >> .bashrc
```


Modify the following files, replace "theuser" with your username
```
me="$(whoami)"
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/config.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/unit/java/resources/config_all.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/unit/java/resources/config_topAndMid.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_all.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_topAndMid.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_topOnly.xml
```
