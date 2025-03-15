[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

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

may need to create a .bashrc
```sh
touch .bashrc
```
handy to add stuff to .bashrc
```sh
echo "alias dir='ls --color=auto --format=vertical -la'" >> .bashrc
echo "export HISTSIZE=10000 HISTFILESIZE=100000" >> .bashrc
echo "export JAVA_HOME=/home/theuser/Programs/jdk-23" >> .bashrc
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

load the definitions into your environment
```sh
source .bashrc
```

then you can add the last one
```sh
echo "export PATH=$PATH:$JAVA_HOME/bin" >> .bashrc
source .bashrc
```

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

Copy the download link into this command.  Then you need two commands to install\
the new Java (check that the paths conform to the java version you downloaded)

```sh
sudo update-alternatives --install "/usr/bin/java" "java" "/home/theuser/Programs/jdk-23/bin/java" 1
sudo update-alternatives --set java /home/theuser/Programs/jdk-23/bin/java
```

Verify that it's installed correctly with

```sh
java -version
```
You should see something like -

```
openjdk version "23" 2024-09-17
OpenJDK Runtime Environment (build 23+37-2369)
OpenJDK 64-Bit Server VM (build 23+37-2369, mixed mode, sharing)
```

Verify that you see the same Java version when you startup Apache Tomcat that you do when you\
run java -version . It's also a good idea to run javac -version to verify that you have installed\
the full JDK and not just te JRE.

On AWS it helps to be reminded of which server you're on.  I use machine size as a reminder with

```sh
export HOST_TYPE=`curl http://169.254.169.254/latest/meta-data/instance-type`
PS1="$HOST_TYPE:"PS1
```
or on Vagrant, something like

```sh
PS1=Vagrant:$PS1
```

## Linux Installation

First, comply with System preparation on Linux above

Clone SigmaKEE. First, ensure the below exports are contained in your ~/.bashrc.
If not, then perform the exports before cloning SigmaKEE.
NOTE: ONTOLOGYPORTAL_GIT can be anywhere you wish to store the git repos.
      ~/workspace is just a default suggestion
```sh
cd ~
echo "export SIGMA_HOME=~/.sigmakee" >> .bashrc
echo "export ONTOLOGYPORTAL_GIT=~/workspace" >> .bashrc
echo "export SIGMA_SRC=$ONTOLOGYPORTAL_GIT/sigmakee" >> .bashrc
echo "export CATALINA_OPTS=$CATALINA_OPTS -Xmx10g -Xss1m" >> .bashrc
echo "export CATALINA_HOME=~/Programs/apache-tomcat-9.0.97" >> .bashrc
echo "export PATH=$CATALINA_HOME/bin:$PATH" >> .bashrc
echo "export SIGMA_CP=$SIGMA_SRC/build/sigmakee.jar:$SIGMA_SRC/lib/*" >> .bashrc
source .bashrc
mkdir workspace
cd workspace
git clone https://github.com/ontologyportal/sigmakee
```

Then,
```sh
cd sigmakee
ant install
ant
```

To keep this repository updated
```sh
ant update.sigmakee
```

The following steps are now legacy. The call to ant install above will perform\
these steps more efficiently.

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
cd ~/Programs
gunzip WordNet-3.0.tar.gz
tar -xvf WordNet-3.0.tar
cp WordNet-3.0/dict/* ~/.sigmakee/KBs/WordNetMappings/
cd ~/Programs/E
./configure
make
make install
cd ~
echo "export SIGMA_HOME=~/.sigmakee" >> .bashrc
echo "export ONTOLOGYPORTAL_GIT=~/workspace" >> .bashrc
echo "export SIGMA_SRC=$ONTOLOGYPORTAL_GIT/sigmakee" >> .bashrc
echo "export CATALINA_OPTS=\"$CATALINA_OPTS -Xmx10g -Xss1m\"" >> .bashrc
echo "export CATALINA_HOME=~/Programs/apache-tomcat-9.0.97" >> .bashrc
echo "export PATH=$CATALINA_HOME/bin:$PATH" >> .bashrc
echo "export SIGMA_CP=$SIGMA_SRC/build/sigmakee.jar:$SIGMA_SRC/lib/*" >> .bashrc
source .bashrc
cd ~/workspace/sigmakee
ant
```
End legacy Linux install

To test run

```sh
java -Xmx10g -Xss1m -cp $SIGMA_CP \
    com.articulate.sigma.KB -c Object Transaction
```
If you want to monitor the server's condition and if it started successfully you can run:
```sh
tail -f $CATALINA_HOME/logs/catalina.out
```

To start Tomcat, execute:
```sh
$CATALINA_HOME/bin/startup.sh
```
or simply
```sh
startup.sh
```
since $CATALINA_HOME/bin is on your PATH

Point your browser at http://localhost:8080/sigma/login.html\
Default credentials are: admin/admin

Debugging

- If login.html redirects you to init.jsp that means the system is still initializing.
Wait a minute or two and try again.
- If you get an initial login error, try turning off your network card and try again.
Some intranets block server requests that are not recognized.