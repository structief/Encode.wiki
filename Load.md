# Load
You can use the Load-class to load views (HTML-snippets), helpers (useful functions) and models (classes for structural use of objects).
Accessible via:
```
$this->load->method_name();
```
**NOTE**: When passing an array-variable through the view-function, you can only access it as an object in the view itself!
## Functions:
```
public function view($path, $variables = null);
/**
* Load a given view with, if provided, variables as object
*
* @param 	String $path: Path of the view, from '/view/'
* @param 	Array $variables: Variables for the view
*/
```
```
public function model($models);
/**
* Load the/a model(s) into your namespace
*
* @param 	Mixed $models: The classname of one (as a string) or more (as an array) model(s)
*/
```
```
public function layout($layout);
/**
* Set a layout for the render of your page
*
* @param String $layout: The mapname from one of your layouts in the 'application/layout'-folder
*/
```
```
public function helper($helpers);
/**
* Load the/a helper(s) into your namespace
*
* @param 	Mixed $helpers: The classname of one (as a string) or more (as an array) helper(s)
*/
```