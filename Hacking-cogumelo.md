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
* Table Class
*
* This class provides a backend to comunicate a js-ajax table system 
* with a cogumelo data controller, selecting what cools we want to show and 
* what to do with data in special cases.
*
* @author: pablinhob
*/

class Table
{
	public $post_data;
	public $cols = array();
	public $col_opts = array();

	

	/*
	*  @param array $data  generally is the full $_POST data variable
	*/
	function __construct($data)
	{

	}

	/*
	* @param string $col_id: id of col in VO
	* @param string $col_name  col name, we can use function T() to translate that. if false it gets the VO's col description.
	* @return void
	*/
	function addCol($col_id, $col_name = false) {

	}


	/*
	* @param string $col_id: id of col added with addCol method0
	* @param mixed $value the regular expression to match col's row value
	* @param string $transform is the result that we want to provide when 
	*  variable $value matches (Usually a text). Can be too an operation with other cols
	* @return void
	*/
	function colOpt($col_id, $value, $transform) {

	}


``` 