### MLFlow Security
To protect and make **MLFlow** secure we use **NGINX**. NGINX acts as a reverse proxy and enables Basic Authentication.

Username and passwords to allow access to MLFlow Web UI are stored in the file 
```
/etc/nginx/.htpasswd
```
To create the file and add a first user the command is:

```
sudo htpasswd -c /etc/nginx/.htpasswd <username>
```

To add any additional user the command to use is:
```
sudo htpasswd /etc/nginx/.htpasswd <new user>
```

