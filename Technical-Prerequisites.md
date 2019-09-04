**Before installing any of these prerequisites, create a virtual environment.**
 Make sure python version is 3.5 by - ``` python -V ``` 

1.  Create virtual environment. refer link - https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-ubuntu-16-04

*or*
 
  * a) ``` apt-get update ```

*    b)``` apt-get install python-virtualenv ```

* c) ``` virtualenv 'environment_name' ```

Activate environment by - ``` source 'environment_name'/bin/activate ```



2. Make sure environment is active. Install  **Django version - 2.1**
```
   pip install django==2.1
```

3. Install mysqlclient - version (1.4.4 )

``` pip install mysqlclient ```

4. For creating `superuser` , go to your project dir - /village-development/code_base and execute following 
   command - 

``` python manage.py createsuperuser ```

set username (admin) and password for superuser.



