## Install components and requirements 
`apt-get install python-virtualenv rabbitmq-server mariadb-server apache2 libapache2-mod-wsgi`  
`apt-get install gcc python-dev libmysqlclient-dev libldap2-dev libsasl2-dev libssl-dev`

## Create user, group, directories, ... for Celery and httpd
```bash
groupadd sshkm
useradd -g sshkm -M -s /sbin/nologin sshkm
mkdir -p /var/run/sshkm/celery
mkdir -p /var/log/sshkm/celery
chown -R sshkm.sshkm /var/log/sshkm /var/run/sshkm
```

## Install SSHKM in virtualenv
```bash
virtualenv /usr/lib/sshkm
source /usr/lib/sshkm/bin/activate
pip install pip --upgrade
pip install django-sshkm
deactivate
```

## Configure httpd
Create config file /etc/apache2/conf-available/sshkm.conf with the following content:
```
Alias /sshkm/static/ /usr/lib/sshkm/lib/python2.7/site-packages/sshkm/static/

<Directory /usr/lib/sshkm/lib/python2.7/site-packages/sshkm/static/>
  Require all granted
</Directory>

WSGIPythonPath /usr/lib/sshkm/lib/python2.7/site-packages
WSGIScriptAlias /sshkm /usr/lib/sshkm/lib/python2.7/site-packages/sshkm/wsgi.py/
WSGIDaemonProcess sshkm user=sshkm group=sshkm python-path=/usr/lib/sshkm/lib/python2.7/site-packages home=/usr/lib/sshkm processes=4

<Directory /usr/lib/sshkm/lib/python2.7/site-packages>
  <Files wsgi.py>
    Require all granted
  </Files>
</Directory>
```
Activate the config:
`ln -s ../conf-available/sshkm.conf /etc/apache2/conf-enabled/sshkm.conf`

## Configure SSHKM
`mkdir /etc/sshkm`
/etc/sshkm/sshkm.conf
```
ALLOWED_HOSTS = ['*']

STATIC_URL = '/sshkm/static/'
LOGIN_URL = '/sshkm/login/'

CELERY_BROKER_URL = 'amqp://'
CELERY_RESULT_BACKEND = 'rpc'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'sshkm',
        'USER': 'sshkm',
        'PASSWORD': 'sshkm',
    }
}
```

## Configure Celery systemd-unit
```bash
cat >/etc/systemd/system/sshkm-celery.service << EOL
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
User=sshkm
Group=sshkm
EnvironmentFile=-/etc/default/sshkm-celery
WorkingDirectory=/usr/lib/sshkm/lib/python2.7/site-packages
ExecStart=/bin/sh -c '\${CELERY_BIN} multi start \${CELERYD_NODES} \\
  -A \${CELERY_APP} --pidfile=\${CELERYD_PID_FILE} \\
  --logfile=\${CELERYD_LOG_FILE} --loglevel=\${CELERYD_LOG_LEVEL} \${CELERYD_OPTS}'
ExecStop=/bin/sh -c '\${CELERY_BIN} multi stopwait \${CELERYD_NODES} \\
  --pidfile=\${CELERYD_PID_FILE}'
ExecReload=/bin/sh -c '\${CELERY_BIN} multi restart \${CELERYD_NODES} \\
  -A \${CELERY_APP} --pidfile=\${CELERYD_PID_FILE} \\
  --logfile=\${CELERYD_LOG_FILE} --loglevel=\${CELERYD_LOG_LEVEL} \${CELERYD_OPTS}'

[Install]
WantedBy=multi-user.target
EOL
```

```bash
cat >/etc/default/sshkm-celery << EOL
# Name of nodes to start
# here we have a single node
CELERYD_NODES="w1"
# or we could have three nodes:
#CELERYD_NODES="w1 w2 w3"

# Absolute or relative path to the 'celery' command:
CELERY_BIN="/usr/lib/sshkm/bin/celery"
#CELERY_BIN="/virtualenvs/def/bin/celery"

# App instance to use
# comment out this line if you don't use an app
CELERY_APP="sshkm"
# or fully qualified:
#CELERY_APP="proj.tasks:app"

# How to call manage.py
CELERYD_MULTI="multi"

# Extra command-line arguments to the worker
CELERYD_OPTS="--time-limit=300 --concurrency=8"

# - %n will be replaced with the first part of the nodename.
# - %I will be replaced with the current child process index
#   and is important when using the prefork pool to avoid race conditions.
CELERYD_PID_FILE="/var/run/sshkm/celery/%n.pid"
CELERYD_LOG_FILE="/var/log/sshkm/celery/%n%I.log"
CELERYD_LOG_LEVEL="INFO"
EOL
```

`systemctl daemon-reload`

## Enable and start services
```bash
systemctl enable rabbitmq-server.service
systemctl start rabbitmq-server.service

systemctl enable sshkm-celery.service
systemctl start sshkm-celery.service

systemctl enable mysql.service
systemctl start mysql.service

systemctl enable apache2.service
systemctl restart apache2.service
```

## Create Database
```bash
mysql
create database sshkm;
create user 'sshkm'@'localhost' identified by 'sshkm';
grant all on sshkm.* to 'sshkm'@'localhost';
exit
```

## Start working
Connect to http://youhost/sshkm and login as user admin (default password: admin).  
In the settings menu you can change the password and upload the master private and public key which is used later to connect to your servers to deploy all other public keys.  
Now you can define hosts, groups, keys, os-users and the permissions which are combining everything.  
In the hosts-menu you can deploy your configurations to the host/s.
