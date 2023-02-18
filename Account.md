
 
# Account Class
The Account class is part of the CustomComponents package and is responsible for creating, retrieving, updating, and deleting user accounts from a database.

## Properties
The Account class has the following properties:
```java

ID: an integer representing the account ID 

username:   a string representing the account username

password:   a string representing the account password

courses:    a string representing the courses associated with the account

experience: a string representing the experience associated with the account


creationDate: a string representing the date the account was created
```

## Methods
The Account class has the following methods:

## public Account()
Constructor for the Account class that sets default values for all the properties.
``` java
return void
```
## public Account(int ID) throws SQLException
Constructor for the Account class that retrieves account information from the database based on the provided ID.
``` java
return void
```
## public static Account getAccount(int ID) throws SQLException
A static method that creates and returns an instance of the Account class based on the provided ID.
``` java
return void
```
## public static void createAccount(String username, String password, String courses)
A static method that creates a new account and adds it to the database.
``` java
return void
```

## public static int signIn(String username, String password) throws SQLException
A static method that checks if a username and password match any existing accounts in the database and returns the ID of the matched account.
``` java
return ID 
```

## public int signUp(String username, String password, ArrayList<String> courses) throws SQLException
A method that checks if a provided username already exists in the database and, if not, creates a new account and returns the ID of the new account.
 ``` java
return ID 
```

## public Account getAccount()
A method that returns the current instance of the Account class.
 ``` java
return this.Account 
```

## public int getID()
A method that returns the ID property of the current Account instance.
 ``` java
return ID
```

## public String getUsername()
A method that returns the username property of the current Account instance.
 ``` java
return username 
```

## public String getPassword()
A method that returns the password property of the current Account instance.
 ``` java
return password
```

## public String getCourses()
A method that returns the courses property of the current Account instance.
 ``` java
return courses 
```

## public String getExperience()
A method that returns the experience property of the current Account instance.
 ``` java
return experience
```

## public String getCreationDate()
A method that returns the creationDate property of the current Account instance.
 ``` java
return creationDate 
```

## public void setUsername(String newUsername)
A method that sets the username property of the current Account instance to a new value.
``` java
return void
```
## public void setCourses(String newCourses)
A method that sets the courses property of the current Account instance to a new value.
``` java
return void
```
## public void setExperience(String newExperience)
A method that sets the experience property of the current Account instance to a new value.
``` java
return void
```
## public void setCreationDate(String newDate)
A method that sets the creationDate property of the current Account instance to a new value
 ``` java
return void
```