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