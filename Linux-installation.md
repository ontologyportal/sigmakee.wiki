[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

# Quick Install
From any folder on a Debian/Ubuntu distribution:

```
wget https://raw.githubusercontent.com/ontologyportal/sigmakee/refs/heads/master/LinuxInstall.sh
source LinuxInstall.sh
```

LinuxInstall.sh will do a standard install with recommended settings. If you are doing something non-standard, or can't get the LinuxInstall.sh to work, then continue the steps below.

# Overview
These installation steps will create three folders in your $HOME directory:

* .sigmakee - used to store local data files.
* Programs - location of various ancillary applications.
* Workspace - where code repositories are stored and compiled.

Note: If you do not want to install in the $HOME directory, during the install process, set the desired install location with the following environment variables: $SIGMA_HOME, $ONTOLOGYPORTAL_GIT, and $CATALINA_HOME. Then do a manual install, rather than using the script.

# System preparation on Linux

Make sure that throughout the commands below that you replace "theuser" with your desired user name.

## Check that you are using Bash
The installation instructions are meant to be run in bash. If you are unsure if you are using bash, check
```
echo $SHELL
```
This should return "/bin/bash". 

If it does not, change to bash using the following.
```
chsh -s /bin/bash
```

## Create separate User Account (optional)
Though not necessary, if you want to install Sigma in a separate user account, create a new user (theuser):

create user theuser
```sh
sudo useradd theuser
```
add password for theuser
```sh
sudo passwd theuser
```
add to sudoers file
```sh
sudo usermod -aG sudo theuser
```
switch over to the new user
```sh
su theuser
cd /home
sudo mkdir theuser
sudo chown theuser theuser
cd theuser
```

## Install pre-requisites
Install unzip
```sh
sudo apt-get install unzip
sudo apt-get update
```

Install git
```sh
sudo apt-get install git
```

Install ant
```sh
sudo apt-get install ant
```

Install make
```sh
sudo apt-get install make
```

Install cmake
```sh
sudo apt-get install cmake
```

Install gcc
```sh
sudo apt-get install gcc
```

Install graphViz
```sh
sudo apt-get install graphviz
```

You may need to install build-essential to compile Vampire
```sh
sudo apt-get install build-essential
```

Update apt-get
```sh
sudo add-apt-repository universe
sudo apt-get update
```
### Java Installation
The following will install the default version of Java.
```
sudo apt-get install default-jdk
```

#### Alternate Local Java Installation
If you need multiple versions of Java on your machine, or if your default is lower than version 21, or do not want the default for whatever other reason, follow these steps to install Java in a local folder.

```sh
mkdir /home/theuser/Programs
cd Programs
```

Install a Java Development Kit (JDK) from OpenJDK, at least version 21 or greater.
** Avoid JDK 17 **

The following command line version may work but you may need to update the name of the jdk zipfile

```sh
wget https://download.java.net/java/GA/jdk23/3c5b90190c68498b986a97f276efd28a/37/GPL/openjdk-23_linux-x64_bin.tar.gz
  gunzip openjdk-23_linux-x64_bin.tar.gz
```

Copy the download link into this command.  Then you need two commands to install the new Java (check that the paths conform to the java version you downloaded)

```sh
sudo update-alternatives --install "/usr/bin/java" "java" "/home/theuser/Programs/jdk-23/bin/java" 1
sudo update-alternatives --set java /home/theuser/Programs/jdk-23/bin/java
```


then you can add the last one
```sh
echo "export JAVA_HOME=/home/theuser/Programs/jdk-23" >> .bashrc
echo "export PATH=$PATH:$JAVA_HOME/bin" >> .bashrc
source .bashrc
```

### Java verification - Important
Verify that it's installed correctly with

```sh
java -version
javac -version
```
You should see something like:

```
openjdk version "21.0.6" 2025-01-21
OpenJDK Runtime Environment (build 21.0.6+7-Ubuntu-124.04.1)
OpenJDK 64-Bit Server VM (build 21.0.6+7-Ubuntu-124.04.1, mixed mode, sharing)
javac 21.0.6
```


## .bashrc environment variables
If you do not have a $HOME/.bashrc file, create one with:
```sh
touch .bashrc
```
handy to add stuff to .bashrc
```sh
echo "alias dir='ls --color=auto --format=vertical -la'" >> .bashrc
echo "export HISTSIZE=10000 HISTFILESIZE=100000" >> .bashrc
```

mandatory additions to .bashrc
NOTE: ONTOLOGYPORTAL_GIT can be anywhere you wish to store the git repos.
      ~/workspace is the recommendation
```sh
echo "export SIGMA_HOME=~/.sigmakee" >> .bashrc
echo "export ONTOLOGYPORTAL_GIT=~/workspace" >> .bashrc
echo "export SIGMA_SRC=$ONTOLOGYPORTAL_GIT/sigmakee" >> .bashrc
echo "export CATALINA_OPTS=$CATALINA_OPTS -Xmx10g -Xss1m" >> .bashrc
echo "export CATALINA_HOME=~/Programs/apache-tomcat-9.0.97" >> .bashrc
echo "export PATH=$CATALINA_HOME/bin:$PATH" >> .bashrc
echo "export SIGMA_CP=$SIGMA_SRC/build/sigmakee.jar:$SIGMA_SRC/lib/*" >> .bashrc
```

Restart your command line interface, or load the new settings into your environment
```sh
source .bashrc
```

# Linux Installation
First, comply with System preparation on Linux above.

## Script install (recommended)
Clone SigmaKEE.
```sh
cd ~
mkdir workspace
cd workspace
git clone https://github.com/ontologyportal/sigmakee
```

```sh
cd sigmakee
ant install
ant
```

To keep this repository updated
```sh
ant update.sigmakee
```

## Manual install
The following steps are now legacy. The call to ant install above will perform these steps more efficiently, and also install Vampire.

```sh
cd ~
mkdir workspace
mkdir Programs
cd Programs
wget 'https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.97/bin/apache-tomcat-9.0.97.zip'
wget 'https://wordnetcode.princeton.edu/3.0/WordNet-3.0.tar.gz'
wget 'http://wwwlehre.dhbw-stuttgart.de/~sschulz/WORK/E_DOWNLOAD/V_3.1/E.tgz'
tar -xvzf E.tgz
unzip apache-tomcat-9.0.97.zip
rm apache-tomcat-9.0.97.zip
cd ~/Programs/apache-tomcat-9.0.97/bin
chmod 777 *
cd ../webapps
chmod 777 *
cd ~/workspace/
git clone https://github.com/ontologyportal/sigmakee
git clone https://github.com/ontologyportal/sumo
git clone https://github.com/ontologyportal/TPTP-ANTLR
git clone https://github.com/ontologyportal/SigmaUtils
cd ~
mkdir .sigmakee
cd .sigmakee
mkdir KBs
cp -R ~/workspace/sumo/* KBs
me="$(whoami)"
cp ~/workspace/sigmakee/config.xml ~/.sigmakee/KBs
sed -i "s/theuser/$me/g" KBs/config.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/config.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/unit/java/resources/config_all.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/unit/java/resources/config_topAndMid.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_all.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_topAndMid.xml
sed -i "s/theuser/$me/g" ~/workspace/sigmakee/test/integration/java/resources/config_topOnly.xml
cd ~/Programs
gunzip WordNet-3.0.tar.gz
tar -xvf WordNet-3.0.tar
cp WordNet-3.0/dict/* ~/.sigmakee/KBs/WordNetMappings/
cd ~/Programs/E
./configure
make
make install
cd ~/workspace/sigmakee
ant
```



## Test run from command line
To test building the knowledge base and loading it into memory:

```sh
java -Xmx10g -Xss1m -cp $SIGMA_CP com.articulate.sigma.KB -c Object Transaction
```

# Running Sigma
To start Tomcat, execute:
```sh
$CATALINA_HOME/bin/startup.sh
```
or simply
```sh
startup.sh
```
since $CATALINA_HOME/bin is on your PATH

Verify that you see the same Java version when you startup Apache Tomcat that you do when you run java -version. 

Point your browser at http://localhost:8080/sigma/login.html
Default credentials are: admin/admin

### Debugging tips

- If login.html redirects you to init.jsp that means the system is still initializing. Wait a minute or two and try again.
- If you get an initial login error, try turning off your network card and try again. Some intranets block server requests that are not recognized.