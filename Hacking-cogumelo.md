**Indentation**

- Use soft tab with 2 blanks
- Split lines longer than 80 characters (standard width in unix terminal)
- Use {} always, even when it's only one code line. K&R style is like this:

``` 
if ($condition){
  //statement
}
``` 

**Functions**

- Function names shuld be all lowercase.
- Multiword names should be separated by underscores.
- Names must be representative of the function purposes.

``` 
/**
 * @param string $par1, $par2 : the parameters that receives a function
 * @return bool : what a function returns
 */
 <?php
function my_function($par1, $apar2 = '')
{
  if (condition) {
    statement;
  }
  return $val;
}
?> 
``` 

**Class names**
- First letter of a class name should be capitalized.
- Underscores should be used to simulate nested namespaces.
- Multiword class names should be concatenated, and the first letter of each word should be capitalized.

``` 
class MyClass{}
class MyClass_Class1{}
```  

**Method names**
- Concatenate words in multiword name and uppercase the fist letter of everyword after the first.

``` 
function myMethod(){}
```  