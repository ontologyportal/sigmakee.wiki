[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

# (Recommended) Curl Installation

The SigmaKEE installer automatically installs prerequisites, configures Java, downloads dependencies, builds the project, and verifies the installation.

run
```bash
curl -fsSL https://raw.githubusercontent.com/ontologyportal/sigmakee/refs/heads/development/scripts/installation/0_install.sh | bash
```

## The installer will automatically:

* detect your operating system
* install required packages
* install/configure Java 21
* clone/update required repositories
* install Tomcat
* install WordNet
* install E Prover
* install Vampire
* configure SigmaKEE
* build SigmaKEE
* verify the installation

## Installation Layout
* ~/.sigmakee/ (program data cache)
* ~/Programs/ (apache tomcat, Wordnet, E, Vampire)
* ~/workspace/ (sigmakee, SigmaUtils, sigmaAntlr, sumo, TPTP4X, TPTP-ANTLR)

## Running SigmaKEE
Run to start tomcat:
```bash
startup.sh
```

Open url in a browser:
```bash
http://localhost:8080/sigma/login.jsp
```

Default Login Credentials:
```bash
admin
admin
```

***

# Legacy Manual install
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
* [Running Sigma](https://github.com/ontologyportal/sigmakee/wiki/Running-Sigma)