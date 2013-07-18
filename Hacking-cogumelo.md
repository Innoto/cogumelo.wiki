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
* This class is a sample class for demonstrating PHPDoc
*
* Example_Class is a class that has no real actual code, but merely
* exists to help provide people with an understanding as to how the
* various PHPDoc tags are used.
*
* @author: my name
*/

class MyClass{
  private $attr_1;    
  private $attr_2;  

  /**
  * The class contructor: This sets up the class and does other random stuff, and returns always the instance of the object
  * $arg1, $arg2 attributes passed to the contructor to instanciate the class
  */
  public function__contruct($arg1, $arg2){
    $this->attr1 = $arg1; 
    $this->attr2 = $arg2; 
  }

  /**
  * @param bool|string $part1 sometimes a boolean, sometimes a string (or, could have just used "mixed")
  * @param bool|int $part2 sometimes a boolean, sometimes an int (again, could have just used "mixed")
  * @access private
  * @return mixed brief explanation about the returning value
  * @todo  what is missing in the class etc
  */  
  function classMethod($par1, $par2){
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