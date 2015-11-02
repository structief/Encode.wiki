# Database connection (DBConnection)
The Database class provides you with safe, secure and simple database connections. Make sure you are using the right database settings in the config file and off you go!
Creating a database connection is as easy as this:
```
$db = new DBConnection(true/false);
```
The parameter provided here determines if you want all queries called with this connection to be printed on the screen (*true*) or not(*false* or leave empty).
When the object is destroyed, the connection automatically closes.

## Functions 
! All chain-able, call functions one after the other, like this: `$db->select('*')->from()->execute();`
##### Setup a database
```
public function createTable($tableName, $tableOptions, $keys, $ifNotExist);
/**
* Creates a table in the database
*
* @param 	String $tableName: 	Name of the table
* @param 	Array $tableOptions: 	Array with the columns. Structure: array("COLUMN_NAME"=>array("TYPE", LENGTH, DEFAULT_VALUE, CAN_BE_NULL, IS_PRIMARY)) eg ("id"=>array("int", 32, null, false, true))
* @param 	$keys: 	Array with keys, both primary and unique. Structure: array("primary"=>array("COLUMN_NAME, "COLUMN_NAME"), "unique"=>array("COLUMN_NAME"))
* @param 	Boolean $ifNotExist: Only create table if it does not exist
* @return 	Object $db
*/
```
##### Type of the query
```
public function select($statement);
/**
* Updates the current query with the select statement
*
* @param 	String $statement: 	The statement for select (eg. '*' or 'id, name, pswd')
* @return 	Object $db
*/
```
```
public function update($values);
/**
* Updates the current query with the update values
*
* @param 	Array $values: Array with values that needs updating (eg. array("COLUMN_NAME"=>"VALUE"))
* @return 	Object $db
*/
```
```
public function delete();
/**
* Updates the current query with the delete clause
*
* @return 	Object $db
*/
```
```
public function insert($values);
/**
* Updates the current query with the insert values
*
* @param 	Array $values: Array with values that needs updating (eg. array("COLUMN_NAME"=>"VALUE"))
* @return 	Object $db
*/
```
##### Target of the query
```
public function from($name, $alias = null);
/**
* Updates the current query with the target table
*
* @param 	String $name: Name of the target table, without prefix
* @param 	String $alias: if desired, alias for the table
* @return 	Object $db
*/
```
```
public function into($name, $alias = null);
/**
* Updates the current query with the target table
*
* @param 	String $name: Name of the target table, without prefix
* @param 	String $alias: if desired, alias for the table
* @return 	Object $db
*/
```
##### Join
```
public function join($joinTable, $on, $joinType = null);
/**
* Add a join table to the current query
*
* @param 	String $joinTable: Name of the join table, without prefix
* @param 	String $on: On clause (eg. "ON jointable.id = fromtable.id" or "ON id")
* @param 	String $joinType: Type of join (eg. "INNER" or "LEFT")
* @return 	Object $db
*/
```
##### Other clauses
```
public function where($whereClause);
/**
* Add a where clause to the current query
*
* @param 	String $whereClause: Where clause (eg. "WHERE tableOne.id = tableTwo.id")
* @return 	Object $db
*/
```
```
public function orderBy($orderBy, $type = "ASC");
/**
* Add a order by clause to the current query
*
* @param 	String $orderBy: Order by clause (eg. "tableOne.id")
* @param 	String $type: Order by type ("ASC" or "DESC")
* @return 	Object $db
*/
```
```
public function groupBy($groupBy);
/**
* Add a group by clause to the current query
*
* @param 	String $groupBy: Group by clause (eg. "tableOne.id")
* @return 	Object $db
*/
```
```
public function having($having);
/**
* Add a having clause to the current query
*
* @param 	String $having: Having clause (eg. "tableOne.id = MAX(id)")
* @return 	Object $db
*/
```
```
public function limit($start, $end);
/**
* Add a limit clause to the current query
*
* @param 	Integer $start: Start value (eg. 1, 10, 0,..)
* @param 	Integer $end: End value (eg. 1, 10,..)
* @return 	Object $db
*/
```
**NOTE**:To perform a '...' AND '...'-query, just combine the functions, like this: `$db->where()->where()->having()->having()->orderBy()->orderBy()->groupBy()->groupBy();`
##### Executing and fetching data
```
public function execute();
/**
* Executes the current query
*
* @return 	Object $db
*/
```
```
public function fetch_array()();
/**
* Returns the result of an executed query as an array
*
* @return 	Array $result
*/
```
```
public function fetch_object()();
/**
* Returns the result of an executed query as an object
*
* @return 	Object $result
*/
```
```
public function fetch_one()();
/**
* Returns the first result of an executed query as an array
*
* @return 	Array $result
*/
```
##### Finishing your query
```
public function affected_rows();
/**
* Returns the amount of affected rows of the executed query
*
* @return 	Object $db
*/
```
```
public function clear();
/**
* Clear the entire statement, ready to start again!
*
* @return 	Object $db
*/
```