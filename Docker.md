# Running the App as a docker container
* This guide assumes that you have already deployed Docker in your environment. If not please follow the instructions here: **https://docs.docker.com/desktop/windows/install/** to get started.
* Browse to **https://github.com/pgalko/athlete_data_warehouse/blob/master/docker/athlete_data_warehouse_docker.zip** and download `athlete_data_warehouse_docker.zip`
       
* Extract to a local location of your choice maintaining the directory tree
```
.
+-- docker-compose.yml
+-- sql
|   +-- 1_create_superset_db.sql
|   +-- 2_superset_dump.sql
+-- superset
|   +-- custom_security.py
|   +-- superset_config.py  
+-- work_dir
    +-- config
    |    +--settings.ini
    +-- data
    +-- db
    +-- logs
    +-- temp
```
       
* `cd` to the location from the previous step
       
* Modify `work_dir/config/settings.ini` to reflect your environment and use scenario (If you leave `settings.ini` as is, the app will still be functional and will use the pre-populated default options). 
Sensitive information in the .ini file will get encrypted upon the apps first execution, new `encrypted_settings.ini` file will be created and the original clear text `settings.ini` will be deleted.
Detailed description of the process can be found in a header of `encrypt_ini_file.py` module
Please note that to be able to authenticate with Dropbox, Oura and Strava you wil need to setup accounts with them and register this API application under your account. The process and steps described in the wiki API section. More info about Settings & Encryption can be found here: **https://github.com/pgalko/athlete_data_warehouse/wiki/Settings-Encryption**
       
* Review the `docker-compose.yml` file, and make sure that you are happy with the default options, or modify if not.
```
version: "3"
services:
  db:
    image: postgres:13.5
    container_name: db
    command: postgres -c max_prepared_transactions=100
    environment:
      - POSTGRES_PASSWORD=postgres
    ports:
      - 5432:5432
    volumes:
      - ./work_dir/db:/var/lib/postgresql/data
      - ./sql/:/docker-entrypoint-initdb.d
  app:
    image: pgalko/athlete_data_warehouse
    container_name: athlete_data_warehouse
    command: python3 web_app_loader_flask.py 
    depends_on:
      - db
    environment:
      - ENCR_PASS=00000
      - PYTHONPATH=/usr/src/athletedataapp/superset
    ports:
      - 5000:5000
    volumes:
      - ./work_dir:/usr/src/athletedataapp/work_dir
      - ./superset:/usr/src/athletedataapp/superset
  pgweb:
    image: sosedoff/pgweb
    container_name: pgweb
    restart: always
    ports: 
      - "8081:8081" 
    links: 
      - db:db 
    environment:
      - DATABASE_URL=postgres://postgres:postgres@db:5432/postgres?sslmode=disable
    depends_on:
      - db
  superset:
    image: amancevice/superset
    container_name: superset
    restart: always
    ports: 
      - "8088:8088"
    volumes: 
      - ./superset:/etc/superset
    depends_on:
      - db
``` 
      
* Run 
```
docker-compose up
```           

* Browse to **http://127.0.0.1:5000**, create username and password and you should be able to start experimenting with different download options and settings.
       
* Upon first submit the user data DB and user role will be created. All data and settings are persistent and will be located in `work_dir/db` folder. The DB will be accessible using the usual DB management tools like "pgAdmin" or the included "pgWeb".   
           The DB role and password for user's DB are derived from user's logon username and password.
           If username = johndoe@gmail.com and password = pass123, the DB role will be created as johndoe with password pass123.
```               
The default encryption passphrase is 00000 and can be changed in the "docker-compose.yml" file.
The default postgres credentials: postgres/postgres and can be changed in "the docker-compose.yml" file
The default superset credentials: admin/admin
```
           
       
       
            