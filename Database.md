# Markdown For Database Class
## Note (Make these changes first to the connectToDataBase()): 
```java
 String url="jdbc:mysql://localhost:3306/database_Name";
 ```
 ```java
  String uname="username_for_database"";
  String passwordForDB="password_for_database";
 ```
 
 # Structure and Methods of Database Class

 ## Empty Constructor
 
 Connect the Database object with the Database and query to and from.
 ## Overloaded Constructor
 ``` java
 param1: String uname
 param2: String password
 param3: String classes
 param4: String experience
 param5: String accountcreateDate 
 ```
 
 ## connectToDataBase()
 
 Connects the Database object with the database
 ``` java
 return void
 ```
 
 ## addData()
Adds data to database, makes INSERT query internally.

The data that is added is the data passed in the overloaded constructor
``` java
 return void
 ```
 
 ## deleteDataById(int id)
 Deletes the Data from the database whose id matches the id passed as the argument
 
 ``` java
 return void
 ```
 ## deleteDataByUsername(String Username)
 Deletes the Data from the database whose Username matches the Username passed as the argument
 
 ``` java
 return void
 ```
 ## getId(String Username)
 Reterives ID from the database whose Username matches the Username passed as the argument. 
 
 The database dynamically assigns a unique id to each account created.
 
 ``` java
 return int
 ```
## getPassword(String Username)
Reterives password from the database whose Username matches the Username passed as the argument
 
 ``` java
 return String
 ```
 ## getUsername(int id) 
 Reterives Username from the database whose id matches the id passed as the argument
 
 ``` java
 return String
 ```
 ## getPassword(int id)
  Reterives password from the database whose id matches the id passed as the argument
 
 ``` java
 return String
 ```
 
 ## getAccountInfo(String Username)
  Reterives all the fields of the user  from the database whose username matches the username passed as the argument and returns it as single String.
 
 ``` java
 return String
 delimiter= ", "
 ```
 ## getAllUsernames()
  Reterives all the usernames from the database whose username and returns it as single String.
 
 ``` java
 return String
 delimiter= ", "
 ```