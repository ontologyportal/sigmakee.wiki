[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Installation instructions for Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

Sigma is hosted on a Tomcat server. To start Tomcat, execute:

```sh
startup.sh
```
since $CATALINA_HOME/bin is on your PATH, 

or simply

```sh
$CATALINA_HOME/bin/startup.sh
```

Point your browser at http://localhost:8080/sigma/login.html
Default credentials are: admin/admin

Shutdown the server with
```sh
shutdown.sh
```

## Test run
```sh
java -Xmx10g -Xss1m -cp $SIGMA_CP com.articulate.sigma.KB -c Object Transaction
```

## Debugging
- If login.html redirects you to init.jsp that means the system is still initializing.
Wait a minute or two and try again.
- If you get an initial login error, try turning off your network card and try again.
Some intranets block server requests that are not recognized.

If you want to monitor the server's condition and if it started successfully you can run:
```sh
tail -f $CATALINA_HOME/logs/catalina.out
```