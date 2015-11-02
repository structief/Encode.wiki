# Cookies
Who doesn't like cookies? 
..we don't know either, so here's a Class to help you set and get them!

## Functions:
```
public function get($cookie_name);
/**
* Returns the value of a certain cookie
*
* @param String $cookie_name: 	name by which you stored the cookie
* @return Mixed $value: value of the cookie
*/
```
```
public function delete($cookie_name);
/**
* Deletes a cookie (change expire date to an hour ago)
*
* @param String $cookie_name: name by which you stored the cookie
* @return Boolean $success: true if cookie was destroyed, false if it was not set
*/
```
```
public function set($cookie_name, $value, $expiration = null);
/**
* Set a cookie
*
* @param String $cookie_name: name by which you want to store the cookie
* @param Mixed $value: value of said cookie
* @param $expiration: (default +30days) expiration date of said cookie
* @return Boolean $success: true if cookie was set, false if not
*/
```