# Question Class

```java
param1:private int id
param2:private static int CUR_ID = 0;
param3:private String prompt;
param4:private String[] options;
param5:private String[] answers;
param6:public static int noAns = 4;
```

## Constructor
```java
public Question(String prompt, String[] options, String[] answers) {
        this.id = CUR_ID;
        CUR_ID++;
        this.prompt = prompt;
        this.options = options;
        this.answers = answers;
        
    }
 ```

 ## public int getId()
 ```java	 
 return this.id
 ```
 ## public void setId(int id)
 ```java
return void
 ```
 
## public static int getCurId()
```java	 
 return this.CUR_ID
 ```
 ##  public static void setCurId(int CUR_ID)
 ```java	 
 return void
 ```
 ##  public int getNoAns()
 ```java	 
  return this.noAns
 ```
 ## public void setNoAns(int noAns) 
  ```java
return void
 ```
 ## public String getPrompt() 
  ```java
return void
 ``` 
 ##  public void setPrompt(String prompt)
  ```java
return void
 ```
 ## public String[] getOptions()
 ```java 
 return options
 ```
 ## public void setOptions(String[] options) 
 ```java
 return void
 ```
 ## public String[] getAnswers()
 ```java
return answers;
 ```
 ## public void setAnswers(String[] answers) 
```java
return void
```
##  public boolean isAnswer(String str)
```java 

return true/false
```

## public String getStringOptions() 
``` java
return String
```