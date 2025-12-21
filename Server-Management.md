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
* Give group ownership to everything under the directory
   ```bash
   sudo chgrp -R sigmaGroup /srv/sigmakee-software
   ```

## Updating & Restarting Sigmakee

