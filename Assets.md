# Assets
Encode groups all your assets in the same folder, called -deuh- `assets`.
You are free to do whatever you like in this folder, but Try to give every file a unique name.
Why?
Because we provide a unique feature, called resource-location. This means that you can access assets from any location using the function `get();`, like this:

```echo $this->assets->get("map_name", "file_name");```

Output: "http://www.yourdomain.com/path/to/map_name/path/to/file_name.extension"

You can use extend all your assets with `.php`, in which case your file_name will be *file_name.extension* if you're pointing to *file_name.extension.php*

## Functions

```
public function get($map, $name);
/**
* Returns the absolute path for an asset
*
* @param 	String $map: 	root folder for asset (eg. css, js, images, fonts,...)
* @param 	String $name: 	file name, without extension
* @return 	String url
*/
```

You sure? Yep, we are, that's it, all of your url's with automatically update and be generated on page load. But beware of giving all of your files within one part of the assets a unique name!