[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

* Installation procedures assumes that you start from your home directory and are happy with having directories created there. The sed command below attempts to modify
`~/.sigmakee/KBs/config.xml` to conform to your local paths.  If your paths
differ, then you may need to edit your config.xml manually. 
* If you are running tomcat on vagrant or another VM, you may need to change the port value from 8080. If you are running on a server, rather than your localhost you'll need to set the hostname parameter in your config.xml file. 
* E will only work if your $TMPDIR is set correctly.  
* Tomcat V9 is required. Later versions of Tomcat are not yet supported. Be sure to change `$CATALINA_HOME` and your paths to conform to the
version. 
* If you use a different mirror or version you'll need to change the wget commend below. Change "theuser" below to your user name.
* If your installation isn't working and you're getting funny "null"s in your paths try opening permissions on your `$SIGMA_HOME`, `$CATALINA_HOME` and `$SIGMA_SRC` directories.
* On some linux installations, the "ant install" and "ant" will not handle the home character '~' properly. Recommend using $HOME instead.

## AWS/Vagrant Notes
On AWS it helps to be reminded of which server you're on.  I use machine size as a reminder with

```sh
export HOST_TYPE=`curl http://169.254.169.254/latest/meta-data/instance-type`
PS1="$HOST_TYPE:"PS1
```
or on Vagrant, something like

```sh
PS1=Vagrant:$PS1
```