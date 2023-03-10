# Selection Button
## This class extends JButton.
 
``` java
param1:public boolean isSelected
param2:private final Color originalColor
param3:public final Color selectedColor = Color.YELLOW
```
## Constructor (String text)
```java
public SelectionButton(String text) {
        super(text);
        originalColor = getBackground();
        addActionListener(e -> {
            switchSelected(); // runs switchSelected() every time button is clicked
        });
    }
   ```

##  public boolean isSelected()
```java 
 return isSelected
 ```

## public void setSelected(boolean selected)
Checks for the boolean with isSelected and sets background color accordingly
```java
return void
```

## public void switchSelected()
Changes the background after inverting the isSelected Parameter
```java
return void
```