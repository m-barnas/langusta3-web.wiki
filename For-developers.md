To make the application work, you need to have a database filled with our morphological data and have your **datasource** configured. 

If you do not feel good in this area, follow provided steps and you will be able to use, without any change, configuration file included in the application. Otherwise, do it on your own, all data is provided in [k1.csv](https://raw.githubusercontent.com/m-barnas/langusta3-web/master/persistence/src/main/resources/cz/fi/muni/PB138/dictionary/generated/k1.csv).

#### Installation PostgreSQL:

Firstly, [download](https://www.postgresql.org/download/) PostgreSQL package according to your operating system.
It is easy to install and many tutorials are available on [Google](https://www.google.com/) or [YouTube](https://www.youtube.com/):  
 - for [Windows](https://www.youtube.com/watch?v=iBJ2Y_n6hXU)
 - for [Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)

#### User and database creation:

Open pgAdmin tool, which is included in the installation.

Then create:
- a new user named **langusta3user** with privileges to login and with password **langusta3passwd**.  
  (Login/Group Roles > Create > Login/Group Role...) 

- a new database named **langusta3db** with the langusta3user as the owner.  
  (Databases > Create > Database...)

Now, you need to fill the database with data provided in [k1.csv](https://raw.githubusercontent.com/m-barnas/langusta3-web/master/persistence/src/main/resources/cz/fi/muni/PB138/dictionary/generated/k1.csv).

My preferred sql console is [DataGrip](https://www.jetbrains.com/datagrip/) for such operations. PgAdmin is incredibly slow and gets used to not accomplish the operation. 

Download and open the DataGrip.

 - Create a new PostgreSQL datasource  
 (+ -> Data Source -> PostgresSQL)  
 Host: localhost  
 Port: 5432  
 Database: langusta3db  
 User: langusta3user  
 Password: langusta3passwd  
 URL: jdbc:postgresql://localhost:5432/langusta3db  
 Driver: PostgreSQL  

You can now test you connection by clicking on test button.

SQL statements:

- Creates **word** table in public schema:

CREATE TABLE word (  
  id BIGSERIAL PRIMARY KEY,  
  infinitive TEXT NOT NULL,  
  pattern TEXT,  
  declined_value TEXT NOT NULL,  
  word_class TEXT,  
  grammatical_gender TEXT,  
  number TEXT,  
  grammatical_case TEXT  
);

- Imports data from **path_to_k1.csv** into the **word** table:

COPY word(infinitive, pattern, declined_value, word_class, grammatical_gender, number, grammatical_case) FROM 'path_to_k1.csv' delimiter '#' csv NULL AS 'NULL_VALUE';



