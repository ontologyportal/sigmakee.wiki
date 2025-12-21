## Sigmakee Server Zones

1. /srv/sigmakee-software/* (Source code)

2. /opt/sigmakee-runtime/* (Executables)

3. /var/lib/sigmakee-data/* (Service Data)

4. /etc/sigmakee/* (Configuration & Versions)

5. /usr/local/bin/*.sh (Operational Scripts)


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
## Updating & Restarting Sigmakee

