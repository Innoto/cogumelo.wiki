### Index
+ [Data controllers](#wiki-data_controllers)
 - [Using data](#wiki-using_data)
 - [Using cached queries] (#-using-cached-queries)

### <a name="data_controllers"/> Data controllers

This class must inherit from Datacontroller class. All basic methods are created in this abstract class. Like the VO, have included a group of data common methods:

- find($id, $key=false)
+ listItems($filters = array(), $range = false, $order = false, $cache = false) returns a [DAOResult Object](model#-daoresult-object)
 - $filters can be an multidimensional array like array('filter1'=>'value') or like array('filter1'=>array('val1', 'val2'))
 - $range range array like array(0,100)
 - $order array('col1'=> 1, 'col2' => -1)
 - $cache memcache for this query can be true or false
- listCount($filter = array())
- create($data) ($data can be a VO object or an array with col keys)
- update($data) ($data can be a VO object or an array with col keys)
- delete($id)

This file must be into ```classes/controller/```. Allways into main app or into module.
```
Cogumelo::load('c_controller/DataController');
Cogumelo::load('model/UseradminVO');

class  UseradminController extends DataController
{
        var $data;

        //
        //      class constructor, creates useradmin Facade object
        //
        function __construct()
        {       
                $this->data = new Facade("Useradmin");
                $this->voClass = 'UseradminVO';
        }
}
```

#### <a name="using_data"/> Using data
This is an example of tipical data ussage.

#####listItems:
As you see, listItems() method returns an 
```
  $cousas = $this->cousacontrol->listItems();
  while($cou = $cousas->fetch())
     var_dump($cou);
```
or fetching all at same time...
```
  $cousas = $this->cousacontrol->listItems();
  var_dump($cousas->fetchAll());
```
The below listItems call is using filters and enabling cache, but have disabled order and range.
```
  $cousas = $this->cousacontrol->listItems(
    array('age' => 16, 'search' => 'pedro'), // filters
    false, // range is disabled, all rows will be 
    false, // order is diabled, rows will came in natural order
    true // cache is enabled for this query
  );
```
#####listCount:
```
...
```
#####create:
```
 $this->cousacontrol->create(
   array('name'=> 'Cousa Adams', 'fingers' => 5,'hobby' => 'tocar o piano')
 );
```
or
```
  $cousa = new cousaVO(
    array('name'=> 'Cousa Adams', 'fingers' => 5,'hobby' => 'tocar o piano')
  ); 
  $this->cousacontrol->create($cousa);
```

#####update
```
...
```
#####delete
```
...
```


#### <a name="using_data"/> Using cached queries
Remember, if you want to use memcached to cache queries, you need to configure query cache with memcached](wiki/model/#wiki-cache). Cache option must be enabled in the $cached parameter of list/count method.

`$cousas = $this->cousacontrol->listItems(false, false, false, true ); `

`$cousas = $this->cousacontrol->count(false, true ); `