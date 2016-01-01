## Linux Requirements

    sudo apt-get install python-dev
    sudo apt-get install libmysqlclient-dev
    sudo apt-get install gcc
    sudo apt-get install libffi-dev libssl-dev libxml2-dev
    sudo apt-get install libxslt1-dev
    sudo apt-get install zip unzip
    sudo apt-get install build-essential
    sudo apt-get install python3-dev
    sudo apt-get install python-mysqldb
    sudo apt-get install xvfb #needed for testing
    sudo apt-get install firefox #needed for testing

Make the migrations

    python manage.py makemigrations blog
    python manage.py migrate

Create super User

    python manage.py createsuperuser

Run server using

    python manage.py runserver 0.0.0.0:8000

Make sure to have an installed MySQL server and don't forget to set up the my.cnf file path.

How to make this automated in Ansible;

## Production

        wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.4.21.tar.gz
        tar -xvf 4.4.21.tar.gz
        cd mod_wsgi-4.4.21
        ./configure  --with-python=/usr/bin/python3
        make
        make install

In **francis.johnroach.info.conf**

        WSGIPythonPath /home/john/francis:/home/john/francis/seoblogger:/usr/bin/python3
        <VirtualHost *:80>
        ServerAdmin maile@gmail.com
        ServerName francis.johnroach.info
        ServerAlias francis.johnroach.info

        WSGIScriptAlias / /home/john/francis/seoblogger/wsgi.py

        Alias /static/ /var/www/html/static/
        <Directory /var/www/html/static>
        Require all granted
        </Directory>

        <Directory /home/john/francis/seoblogger>
        <Files wsgi.py>
            Require all granted
        </Files>
        </Directory>
        <Location "/static/">
            Options -Indexes
        </Location>
        </VirtualHost>

**envvars**

        export SECRET_KEY="<some_key>"
        export MYSQL_CNF=/path/to/my.cnf

Made also Debug=False