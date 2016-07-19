While the TightBlog installation process will create the database tables, you'll need to have a database created to hold the tables and also a database username and password to access it.  The below provide some sample scripts that can be leveraged for this purpose (your database administrator, if you have one, can normally do this for you using whatever process normally used to create databases).

__WARNING__ These are sample scripts, for security use different usernames & passwords, and good to choose a different database name as well.

### MySQL (5.6 or more recent required)

    % sudo service mysql start
    % mysql -u root -p
    password: *****
    mysql> create database TightBlogdb DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
    mysql> grant all on TightBlogdb.* to scott@'%' identified by '?????';
    mysql> grant all on TightBlogdb.* to scott@localhost identified by '?????';
    mysql> exit;

### Apache Derby

    % ij
    ij> connect 'jdbc:derby:/path/to/new/MYTightBlogDB;create=true';
    ij> quit;

### PostgreSQL

    %sudo -u postgres psql postgres 
    postgres=# create user scott createdb; 
    postgres=# \du  (see list of users and roles) 
    postgres=# \password scott 
    Enter new password: ?????
    postgres-# \q 
    %createdb -h localhost -U scott -W pgsqlTightBlog -E UTF8 

