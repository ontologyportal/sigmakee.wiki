Create the account database with

```sh
java -Xmx4g -cp $SIGMA_CP com.articulate.sigma.PasswordService -c
```

Then create the administrator account and password

```sh
java -Xmx4g -cp $SIGMA_CP com.articulate.sigma.PasswordService -a
```

Default user/pw: admin/admin

You can use Sigma without being administrator, but you'll have limited use of
its functionality.

You'll also need to set a parameter in your config.xml file. If you chose
user "admin", then your config.xml will need this line added.

```xml
  <preference name="dbUser" value="admin" />
```

For the moderator to handle the account registration feature, you'll need to have an email account 
and supply the from email and password in the .bashrc file where your Sigma server installation is 
running.  Gmail might be convenient for this. Change the password "my_pass" to your password on Gmail 
(or other service that you specify)

```sh
export SIGMA_EMAIL_USER="my_email"
export SIGMA_EMAIL_PASS="my_pass"
export SIGMA_EMAIL_SERVER="smtp.gmail.com"
```

There are three types of user roles: "guest", "user" and "admin".  Guests are users who have not
registered. They can access read-only functions that are not computationally expensive.
Registered users are granted access to computationally more expensive features. Admin users
have access to all Sigma functions. Currently, this control is hard coded into the JSP pages
that will check for user roles. At some point in the future this may be changed to a more flexible
scheme of access rights driven from a file or database mapping roles to allowed functions.

You'll need to start the database server with

```sh
 java -jar lib/h2-2.3.232.jar -webAllowOthers -tcpAllowOthers
```
and you'll need to change JDBCstring in PasswordService.java to your path instead of /home/apease and recompile
