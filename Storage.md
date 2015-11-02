# Storage
The storage-class helps you keep your data during a session. Sure, you can easily use `$this->session` for it, but it doesn't serialize as much, does it?

Eitherway:
## Functions:
```
public function get($name);
/**
* Get stored variable
*
* @param 	String $name: The key (as a string) to get
* @return 	Mixed $return: returns false if no object was found
*/
```
```
public function add($name, $variable);
/**
* Set storage variable
*
* @param 	String $name: A nice name for the variable
* @param 	Mixed $variable: the object to store
*/
```