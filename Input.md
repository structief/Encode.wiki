# Input
The Input-class is the first of many classes accessible via `$this`
It is used to get and set variables obtained from the user via forms and/or URL's.

## Functions:
```
public function getGetVariable($varName = null);
/**
* Get the value of a specific $_GET variable, or the entire array if $varName = null
*
* @param 	String $varName: The name of the variable
* @return 	Mixed $variables
*/
```
```
public function getPostVariable($varName = null);
/**
* Get the value of a specific $_POST variable, or the enitre array if $varName = null
*
* @param 	String $varName: 	The name of the variable
* @return 	Mixed $variables
*/
```
```
public function setGetVariable($variables);
/**
* Set $_GET parameters
*
* @param 	Array $variables: 	Array with key - value pairs for the $_GET-array eg(array("KEY"=>"VALUE")
*/
```
```
public function setPostVariable($variables);
/**
* Set $_POST parameters
*
* @param 	Array $variables: 	Array with key - value pairs for the $_POST-array eg(array("KEY"=>"VALUE")
*/
```
```
public function isPost();
/**
* Determine if the page request is a POST-request (true/false)
* @return 	Boolean $isPost
*/
```