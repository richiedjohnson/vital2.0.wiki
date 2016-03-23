## Environment Setup : PostgreSQL

PostgreSQL is the database server which is used for Vital 1.0 & 2.0 alike. However data models for each of these applications vary drastically. This entry is to help you setup database server and migrate existing data models.

**Installation**   
1. Use this only if you know what you are doing. Doing this in development environment is OK. Check before running this in production.    

`sudo apt-get update`  

2. The below code installs and starts the database server   

`sudo apt-get install postgresql postgresql-contrib`     

**Server setup**    
On installation postgreSQL creates an account called "postgres" on the server. We need to set the password of this PostgreSQL user (role) to allow us to connect to the database from outside of the server.

Type `sudo -u postgres psql postgres` in the terminal. This connects to postgres database as postgres user.    
Then type in `\password postgres` to set a new password for postgres database account. It is advised **not** to create password for the corresponding unix account to allow login. To exit psql after this - type /q

Change /etc/postgresql/<version>/main/pg_hba.conf similar to below    

`# Database administrative login by Unix domain socket         
 local   all             postgres                                trust       
 # TYPE  DATABASE        USER            ADDRESS                 METHOD         
 local   all             all                                     trust        
 # "local" is for Unix domain socket connections only       
 local   all             all                                     peer      
 # IPv4 local connections:          
 host    all             all             127.0.0.1/32            md5         
 host    all             all             xxx.xxx.xxx.xxx/xxx     md5         
 # IPv6 local connections:         
 host    all             all             ::1/128                 md5`         