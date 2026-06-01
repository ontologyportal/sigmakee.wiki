# Ontology & FSG Servers:
## Sigmakee Server Zones

1. /srv/sigmakee-software/* (Source code)

2. /opt/sigmakee-runtime/* (Tomcat & Executables)

3. /var/lib/sigmakee-data/* (.sigmakee & Wordnet Data)


## Updating & Restarting Sigmakee
* system service file for /opt/sigmakee-runtime/apache-tomcat-9.0.105 is found at /etc/systemd/system/sigmakee-tomcat.service.

* Any user within the sigmaGroup should be able to run the following systemctl commands to control the tomcat server.
    ```bash
    systemctl stop sigmakee-tomcat.service
    ```
    ```bash
    systemctl start sigmakee-tomcat.service
    ```
    ```bash
    systemctl restart sigmakee-tomcat.service
    ```
    Complete /etc/systemd/system/sigmakee-tomcat.service file

    ```bash
    [Unit]
    Description=SigmaKEE Tomcat
    After=network.target

    [Service]
    Type=forking
    User=srose
    Group=sigmaGroup

    Environment="JAVA_HOME=/usr/lib/jvm/java-21-openjdk"
    Environment="CATALINA_HOME=/opt/sigmakee-runtime/apache-tomcat-9.0.105"
    Environment="CATALINA_BASE=/opt/sigmakee-runtime/apache-tomcat-9.0.105"
    Environment=SIGMA_HOME=/var/lib/sigmakee-data/.sigmakee
    Environment="PATH=/opt/sigmakee-runtime:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"

    # Let systemd track the PID reliably:
    Environment="CATALINA_PID=/run/sigmakee-tomcat.pid"

    # Your memory settings:
    Environment="CATALINA_OPTS=-Xmx10g -Xss1m"

    # Start/stop using catalina.sh so stop is a real shutdown
    ExecStart=/opt/sigmakee-runtime/apache-tomcat-9.0.105/bin/catalina.sh start
    ExecStop=/opt/sigmakee-runtime/apache-tomcat-9.0.105/bin/catalina.sh stop 30 -force

    # Optional: treat reload as a graceful restart
    ExecReload=/bin/kill -s HUP $MAINPID

    # Give it time to shut down cleanly
    TimeoutStopSec=45

    Restart=on-failure
    RestartSec=5

    [Install]
    WantedBy=multi-user.target
    ```

* Any user within the sigmaGroup should be able to run the following systemctl commands to update all the sigmakee software.
    ```bash
    systemctl stop sigmakee-update.service
    ```

    Complete /etc/systemd/system/sigmakee-tomcat.service file
    ```bash
    [Unit]
    Description=Update + rebuild Sigmakee and sync SUMO KBs, then restart Tomcat
    After=network.target

    [Service]
    Type=oneshot
    User=root
    Group=root
    ExecStart=/bin/bash /opt/sigmakee-runtime/update.sh update

    # Helpful logging
    StandardOutput=journal
    StandardError=journal
    ```
    
    This systemctl uses the following update.sh script, which I've stored in the directory /srv/sigmakee-software
    ```bash
    echo "Pulling sumo..."
    cd /srv/sigmakee-software/sumo
    git pull
    echo "Transferring sumo to .sigmakee/KBs..."
    cp *.kif /var/lib/sigmakee-data/.sigmakee/KBs
    cp -R Translations /var/lib/sigmakee-data/.sigmakee/KBs
    cp -R WordNetMappings /var/lib/sigmakee-data/.sigmakee/KBs
    cp -R development /var/lib/sigmakee-data/.sigmakee/KBs
    echo "Pulling SigmaUtils"
    cd /srv/sigmakee-software/SigmaUtils
    git pull
    echo "Pulling TPTP-ANTLR..."
    cd /srv/sigmakee-software/TPTP-ANTLR
    git pull
    echo "Pulling sigmaAntlr..."
    cd /srv/sigmakee-software/sigmaAntlr
    git pull
    echo "Pulling sigmakee..."
    cd /srv/sigmakee-software/sigmakee
    git pull
    echo "Rebuilding sigmakee war..."
    ant
    # Uncomment when sigmanlp is installed
    # cd /srv/sigmakee-software/sigmanlp
    # git pull
    # Uncomment when sumonlp is installed
    # cd /srv/sigmakee-software/sumonlp
    echo "Deleting serialized KBs..."
    rm $SIGMA_HOME/KBs/*.ser
    rm $SIGMA_HOME/KBs/*.tptp
    rm $SIGMA_HOME/KBs/WordNetMappings/*.ser
    echo "Restarting tomcat..."
    systemctl stop sigmakee-tomcat.service
    systemctl start sigmakee-tomcat.service
    echo "Update complete!"
    ```

## sigmaGroup Managment
* Print names of users in the sigmaGroup
   ```bash
   getent group sigmaGroup
   ```

* Print names of admin users
   ```bash
   getent group wheel
   ```

* Add user to the sigma group
   ```bash
   sudo usermod -aG sigmaGroup <username>
   ```

* Remove user from the sigmaGroup
   ```bash
   sudo gpasswd -d <username> sigmaGroup
   ```

### Modify Group Permissions
* Give group ownership to everything under the directory and make it writable
    ```bash
    sudo find /opt/sigmakee-runtime -type d -exec chmod 2775 {} \;
    sudo setfacl -R -m g:sigmaGroup:rwX /opt/sigmakee-runtime
    sudo setfacl -R -d -m g:sigmaGroup:rwX /opt/sigmakee-runtime
    ```

    ```bash
    sudo find /var/lib/sigmakee-data -type d -exec chmod 2775 {} \;
    sudo setfacl -R -m g:sigmaGroup:rwX /var/lib/sigmakee-data
    sudo setfacl -R -d -m g:sigmaGroup:rwX /var/lib/sigmakee-data
    ```

    ```bash
    sudo find /srv/sigmakee-software -type d -exec chmod 2775 {} \;
    sudo setfacl -R -m g:sigmaGroup:rwX /srv/sigmakee-software
    sudo setfacl -R -d -m g:sigmaGroup:rwX /srv/sigmakee-software
    ```

* Tell git to ignore dubious ownership rules about this repo

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/sigmakee
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/sumo
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/E
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/SigmaUtils
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/TPTP-ANTLR
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/TPTP4X
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/sigmaAntlr
    ```

    ```bash
    sudo git config --system --add safe.directory /srv/sigmakee-software/vampire
    ```

## Server config.xml
```xml
<configuration>
  <preference name="adminBrowserLimit" value="200" />
  <preference name="baseDir" value="/var/lib/sigmakee-data/.sigmakee" />
  <preference name="cache" value="yes" />
  <preference name="cacheDisjoint" value="true"/>
  <preference name="celtdir" value="" />
  <preference name="dbUser" value="srose" />
  <preference name="editDir" value="/srv/sigmakee-software/sumo" />
  <preference name="eprover" value="/opt/sigmakee-runtime/e_ltb_runner" />
  <preference name="eprover" value="/opt/sigmakee-runtime/eprover" />
  <preference name="graphVizDir" value="/usr/bin" />
  <preference name="holdsPrefix" value="no" />
  <preference name="hostname" value="fsg.nps.edu" />
  <preference name="https" value="false" />
  <preference name="imageFormat" value="png"/>
  <preference name="inferenceTestDir" value="/var/lib/sigmakee-data/.sigmakee/KBs/tests" />
  <preference name="jedit" value="/usr/share/jedit/jedit" />
  <preference name="kbDir" value="/var/lib/sigmakee-data/.sigmakee/KBs" />
  <preference name="leoExecutable" value="/opt/sigmakee-runtime/leo" />
  <preference name="lineNumberCommand" value="" />
  <preference name="loadCELT" value="no" />
  <preference name="loadFresh" value="false" />
  <preference name="logDir" value="/var/lib/sigmakee-data/.sigmakee/logs" />
  <preference name="logLevel" value="warning" />
  <preference name="port" value="" />
  <preference name="prolog" value="" />
  <preference name="reportDup" value="no" />
  <preference name="reportFnError" value="no" />
  <preference name="showcached" value="no" />
  <preference name="sumokbname" value="SUMO" />
  <preference name="systemsDir" value="/" />
  <preference name="termFormats" value="no" />
  <preference name="testOutputDir" value="/opt/sigmakee-runtime/apache-tomcat-9.0.97/webapps/sigma/tests" />
  <preference name="TPTPDisplay" value="no" />
  <preference name="tptpHomeDir" value="/opt/sigmakee-runtime" />
  <preference name="TPTP" value="yes" />
  <preference name="typePrefix" value="yes" />
  <preference name="userBrowserLimit" value="25" />
  <preference name="vampire" value="/opt/sigmakee-runtime/vampire/build/vampire" />
  <kb name="SUMO" >
    <constituent filename="english_format.kif" />
    <constituent filename="domainEnglishFormat.kif" />
    <constituent filename="ArabicCulture.kif" />
    <constituent filename="Anatomy.kif" />
    <constituent filename="arteries.kif" />
    <constituent filename="Biography.kif" />
    <constituent filename="Cars.kif" />
    <constituent filename="Catalog.kif" />
    <constituent filename="Communications.kif" />
    <constituent filename="CountriesAndRegions.kif" />
    <constituent filename="Dining.kif" />
    <constituent filename="Economy.kif" />
    <constituent filename="emotion.kif" />
    <constituent filename="engineering.kif" />
    <constituent filename="Facebook.kif" />
    <constituent filename="FinancialOntology.kif" />
    <constituent filename="Food.kif" />
    <constituent filename="Geography.kif" />
    <constituent filename="Government.kif" />
    <constituent filename="Hotel.kif" />
    <constituent filename="Justice.kif" />
    <constituent filename="Languages.kif" />
    <constituent filename="Law.kif" />
    <constituent filename="Media.kif" />
    <constituent filename="Medicine.kif" />
    <constituent filename="Merge.kif" />
    <constituent filename="Mid-level-ontology.kif" />
    <constituent filename="MilitaryDevices.kif" />
    <constituent filename="Military.kif" />
    <constituent filename="MilitaryPersons.kif" />
    <constituent filename="MilitaryProcesses.kif" />
    <constituent filename="Music.kif" />
    <constituent filename="naics.kif" />
    <constituent filename="People.kif" />
    <constituent filename="pictureList.kif" />
    <constituent filename="pictureList-ImageNet.kif" />
    <constituent filename="QoSontology.kif" />
    <constituent filename="Sports.kif" />
    <constituent filename="TransnationalIssues.kif" />
    <constituent filename="Transportation.kif" />
    <constituent filename="TransportDetail.kif" />
    <constituent filename="UXExperimentalTerms.kif" />
    <constituent filename="VirusProteinAndCellPart.kif" />
    <constituent filename="Weather.kif" />
    <constituent filename="WMD.kif" />
  </kb>
</configuration>
```

## AWS Certificate Renewal Using Certbot
* Apache httpd Site Group
    * AdamPease.org
    * ArticulateSoftware.org
    * OntologyPortal.org

* Apache Tomcat
    * Sigma.OntologyPortal.org

1. ssh into AWS server (confidential IP)

2. Check current Certbot certificates
```bash
certbot certificates
```

3. Do a test renewal first
```bash
certbot renew --dry-run
``` 

4. Do the renewal
```bash
certbot renew
```

5. Renew Apache for the httpd group
```bash
apachectl configtest
```
```bash
apachectl graceful
```

6. Copy the renewed certificate files into tomcat
```bash
cd $CATALINA_HOME/conf
```
```bash
cp /etc/letsencrypt/live/websites-2026/privkey.pem .
```
```bash
cp /etc/letsencrypt/live/websites-2026/fullchain.pem .
```
```bash
cp /etc/letsencrypt/live/websites-2026/chain.pem .
```
```bash
cp /etc/letsencrypt/live/websites-2026/cert.pem .
```

7. Restart Tomcat
```bash
$CATALINA_HOME/bin/shutdown.sh
```
```bash
$CATALINA_HOME/bin/startup.sh
```

## Catalina.out Log Size Limits
* Use logrotate to switch logs every day and rotate between only 5 of them, this deletes logs older than 5 days.
* Create a logrotate config file in the etc folder
```bash
sudo nano /etc/logrotate.d/tomcat-catalina
```

* Add the following text to the file, renaming the path to the actual tomcat log file dir on the server.
```bash
/opt/sigmakee-runtime/apache-tomcat-9.0.105/logs/catalina.out {
    daily
    rotate 5
    missingok
    notifempty
    copytruncate
    compress
    delaycompress
    dateext
}
```

* You can delete existing tomcat logs older than 5 days using this bash command, again renaming the path to match the actual tomcat logs dir on the server.
```bash
find /opt/sigmakee-runtime/apache-tomcat-9.0.105/logs -type f \( \
  -name "catalina.*.log" -o \
  -name "localhost.*.log" -o \
  -name "manager.*.log" -o \
  -name "host-manager.*.log" -o \
  -name "localhost_access_log.*.txt" -o \
  -name "catalina.out-*" \
\) -mtime +5 -delete
```

* You can also add a cron job to regularly delete log files that aren't the main console output (catalina.out)
    * catalina.out = console dump / everything that gets printed
    * catalina.*.log = Tomcat server internals
    * localhost.*.log = host/app-related errors and events
    * localhost_access_log.*.txt = every HTTP request
    * manager.* and host-manager.* = admin webapp logs

* Run the following to create a new cron job
```bash
crontab -e
```

* Select an editor and past the following to run at 2am daily and delete log files older than 5 days
```bash
0 2 * * * find /opt/sigmakee-runtime/apache-tomcat-9.0.105/logs -type f \( -name "catalina.*.log" -o -name "localhost.*.log" -o -name "manager.*.log" -o -name "host-manager.*.log" -o -name "localhost_access_log.*.txt" -o -name "catalina.out-*" \) -mtime +5 -delete
```

# AWS
## Account Creation
1. Generate a public/private ssh key pair
```bash
ssh-keygen -t ed25519
``` 

2. Request public key be added to servers ~/.ssh/authorized_keys via:
```bash
ssh-copy-id <publicKeyPath> ubuntu@13.57.62.184
```

## Certbot Certificate Renewal (Every 90 days, should be cron job)
1. Check what certificates certbot knows about
```bash
certbot certificates
```

* Resources: 
    https://medium.com/@raupach/how-to-install-lets-encrypt-with-tomcat-3db8a469e3d2
    https://certbot.eff.org/instructions?ws=other&os=pip


# Server Health Check Cron Job
Created a server health checker class that will check each of the server urls listed in the file (ontology, fsg, sigma.ontologyportal) and send an email to all admins if one or more is down.

This file is intended to be run by a cron job set up on each of the servers, so when one goes down the other will detect it.

1) Create a health checking shell script.
```bash
nano /usr/local/sbin/sigmakee-healthcheck.sh
```

Save this into that file:
```bash
#!/usr/bin/env bash
set -euo pipefail

export SIGMA_HOME="/var/lib/sigmakee-data/.sigmakee"
export CATALINA_HOME="/opt/sigmakee-runtime/apache-tomcat"

cd /srv/sigmakee-software/sigmakee

/usr/bin/java \
  -Duser.home=/var/lib/sigmakee-data \
  -DSIGMA_HOME=/var/lib/sigmakee-data/.sigmakee \
  -cp "build/classes:lib/*" \
  com.articulate.sigma.ServerHealthChecker --cron
```

2) Make it executable for all users
```bash
sudo chmod 755 /usr/local/sbin/sigmakee-healthcheck.sh
```

3) Create a cronjob to run the script every hour
```bash
sudo nano /etc/cron.d/sigmakee-healthcheck
```

```bash
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

*/60 * * * * root flock -n /var/lock/sigmakee-healthcheck.lock /usr/local/sbin/sigmakee-healthcheck.sh >> /var/log/sigmakee-healthcheck.log 2>&1

```

4) Create a log for it to print to
```bash
sudo touch /var/log/sigmakee-healthcheck.log
sudo chmod 644 /var/log/sigmakee-healthcheck.log
```

You can test it locally by running:
```bash
java -cp "build/classes:lib/*" com.articulate.sigma.ServerHealthChecker
```