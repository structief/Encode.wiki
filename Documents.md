# Documents
The Document class provides easy access to any document in your filesystem, with lock-providing, so you can access them from wherever you want, but only once at a time, so no danger in concurrency!
Beneath is the constructor of this class:
```
$doc = new Document($url, $name, $hidden = false);
```
If the document you are trying to access does not exist, Encode will create it for you. If it's not accessible, you'll get a warning.

A standard document will always be visible, unless you set `$hidden` to true, in which your content will be entered as a php-comment.

## Functions:

```
public function read();
/**
* Returns the content of the document
* @return 	String $content
*/
```
```
public function write($content);
/**
* Writes content to the document
*
* @param 	String $content: 	The content provided for writing
* @return 	Boolean $success
*/
```
```
public function append($content);
/**
* Appends the document with the given content
*
* @param 	String $content: 	The content provided for appending
* @return 	Boolean $success
*/
```
```
public function replace($from, $to);
/**
* Replaces a certain content in the document
*
* @param 	String $from: 	The content to be replaced
* @param 	The content to replace with
* @return 	Boolean $success
*/
```
```
public function remove();
/**
* Deletes the document from the file system
* @return 	Boolean $success
*/
```