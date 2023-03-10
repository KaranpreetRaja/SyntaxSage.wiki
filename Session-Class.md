# Session
``` java
param1:public String sessionName
param2:public int noQuestions
param3:public int curQuestion
param4:public Question[] questions
```

## Constructor
```java
 public Session() {
        this.sessionName = "Default";
        this.noQuestions = 0;
        this.curQuestion = 0;
        this.questions = new Question[0];
    }

   ```
   
 ## Overloaded Constructor
```java
 public Session(String sessionName, int noQuestions, Question[] questions) {
        this.sessionName = sessionName;
        this.noQuestions = noQuestions;
        this.curQuestion = 0;
        this.questions = questions;
    }

   ```

## public Question getNextQuestion()
Returns object of Class Question 
``` java
return Question
```