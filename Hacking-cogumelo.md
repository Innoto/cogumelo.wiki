**Inline Comments**

Explain the logic flow of the code, aimed principally at people modifying, enhancing or debugging the code.

``` 
/*
* c-style comment
*/
``` 

or

``` 
// c++-style comment
``` 

**API Documentation**

A PHPDoc comment must always begin with two * for the first line, and only one * for next lines.

``` 
/**
*comentario
*/ 
``` 

The first line must be a short description, as it will act as a title.

If a longer description is needed, you should put a blank and then the description until next blank.

Tags:

- @author PHPDoc is able to receive several parameters (author etc.)

- @param string $asdf The parameters that receives a function

- @var [type] The type for the var statement following the comment

- @return bool O what a function returns

- @abstract documents an abstract class, class variable or method

- @throws documents an exception thrown by a method

- @todo documents things that need to be done to the code at a later date

- @package / @subpackage It groups contents in packages and sub-packages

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

**Method names**
- Concatenate words in multiword name and uppercase the fist letter of everyword after the first.

**Example class**

``` 
class MyClass{
  public $attr_1;     // to use it: just $attr_1
  protected $attr_2;  //to use it: $this->attr_2
  private $attr_3;    //to use it: $this->attr_3

  function classMethod($par1){
    if (condition) {
      statement;
    }
    return $val;
  }
}
``` 