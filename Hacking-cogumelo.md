**API Documentation**

A PHPDoc comment must always begin with two * for the first line, and only one * for next lines.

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

**Functions**
- Function names shuld be all lowercase.
- Multiword names should be separated by underscores.
- Names must be representative of the function purposes.

**Class names**
- First letter of a class name should be capitalized.
- Underscores should be used to simulate nested namespaces.
- Multiword class names should be concatenated, and the first letter of each word should be capitalized.

**Method names**
- Concatenate words in multiword name and uppercase the fist letter of everyword after the first.

**Example**

``` 
/**
* Example class
*/

class MyClass{
  public $attr_1;     // to use it: just $attr_1
  protected $attr_2;  //to use it: $this->attr_2
  private $attr_3;    //to use it: $this->attr_3

  /**
  * @param $par1: brief explanation about it if needed 
  * @return : brief explanation about the returning value
  * @todo : what is missing in the class etc.
  * @throws : the exception thrown
  */  
  function classMethod($par1){
    if (condition) {
      statement;
    }
    else{
      throw new myException();
    }
    return $val;
  }
}
``` 