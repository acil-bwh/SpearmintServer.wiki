Amazon Linux Spearmint Server Setup Instruction:

1. Launch a new EC2 instance with minimum “small” class

2. Login to the new instance using ssh

3. sudo yum update

4. sudo yum -y groupinstall 'Development Tools'

5. sudo yum -y install atlas atlas-devel blas lapack 

6. sudo yum -y install httpd httpd-devel mod_wsgi python-pip python-devel mysql-devel 

7. sudo pip install numpy scipy pymongo

8. install mongoldb following instruction:
   http://docs.mongodb.org/manual/administration/install-on-linux/

9. sudo ./mongod --fork --logpath /var/log/mongod

10. Use Python 2.7 for Apache mod_wsgi in Amazon Linux:
    ```
    wget https://modwsgi.googlecode.com/files/mod_wsgi-3.4.tar.gz
    tar xvzf mod_wsgi-3.4.tar.gz
    cd mod_wsgi-3.4
    ./configure --with-python=/usr/bin/python
    sudo make install

    git clone https://github.com/grisha/mod_python.git
    cd mod_python
    ./configure --with-python=/usr/bin/python
    make
    sudo make install
    ```

11. sudo pip install git+http://github.com/acil-bwh/Spearmint.git@develop

12. sudo pip install git+http://github.com/acil-bwh/SpearmintServer.git

13. create secrets.json in SpearmintServer installation directory

14. modify /etc/httpd/conf/httpd.conf to add WSGI section
    ```
    SGIPassAuthorization On
    WSGIApplicationGroup %{GLOBAL}

    WSGIScriptAlias / /usr/local/lib/python2.7/site-packages/SpearmintServer/wsgi.py
    WSGIPythonPath /usr/local/lib/python2.7/site-packages

    Alias /static/admin/ /usr/local/lib/python2.7/site-packages/django/contrib/admin/static/admin/
    Alias /media/admin/ /usr/local/lib/python2.7/site-packages/django/contrib/admin/static/admin/
    Alias /static/ /usr/local/lib/python2.7/site-packages/Spearmint/app/static/

    <Directory /usr/local/lib/python2.7/site-packages/SpearmintServer>
    <Files wsgi.py>
    Order deny,allow
    Allow from all
    </Files>
    </Directory>
    ```

15. sudo service httpd start

16. go to: http://ec2-xx-xx-xx-xxx.us-west-2.compute.amazonaws.com/app/