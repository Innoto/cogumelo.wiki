**Indentation**

Use soft tab with 4 blanks

Split lines longer than 80 characters (standard width in unix terminal)

Use {} always, even when it's only one code line. K&R style is like this:

``` 
if ($condition){
	//statement
}
``` 

**Functions**

``` 
/**
 * @param string $par1, $par2 : the parameters that receives a function
 * @return bool : what a function returns
 */
 <?php
function myFunction($par1, $apar2 = '')
{
    if (condition) {
        statement;
    }
    return $val;
}
?> 
``` 