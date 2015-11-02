# Session
Session can be, as stated by *mr. Wane* the best and worst friend of a developer.
But no worries, Encode got a class for that as well!
```
$this->session->method_name();
```
## Functions:
```
public function start();
/**
* Start (or resume) a session
*
* @return 	Boolean $success
*/
```
```
public function destroy();
/**
* Destroys a session
*
* @return 	Boolean $success
*/
```
```
public function get($variables);
/**
* Get session variables
*
* @param 	Mixed $variables: The key (as a string) or multiple keys (as an array) to get
* @return 	Mixed $return
*/
```
```
public function set($variables);
/**
* Set session variables
*
* @param 	Array $variables: The key-value pairs to set in the session
* @return 	Boolean $success
*/
```