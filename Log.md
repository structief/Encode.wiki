# Log
The Log-class is usable by the user for logging events. All the logs are stored as a php-comment in `application/logs`, grouped by day.
The system automatically logs warnings and notices in `system/logs`, if you'd be interested.
```
$this->log->method_name();
```
## Functions:
```
public function add($message);
/**
* Add a message to the daily log
*
* @param 	String $message: Message to be logged
*/
```
```
public function getReferer();
/**
* Get the referer URL
*
* @return 	String $referer
*/
```