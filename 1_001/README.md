`sudo apt update`  
`sudo apt install -y postgresql-common`  
`sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh`  
`sudo apt install postgresql-16`  
`systemctl status postgresql@*`  
`ss -tlnp | grep 5432`  
`pg_lsclusters`  
`sudo -u postgres psql`  
`SHOW data_directory;`  
`SELECT version();`  
