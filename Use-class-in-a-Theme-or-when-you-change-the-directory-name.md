The class was built to be portable so it really doesn't matter if you use this in a plugin or a theme.

To use in a theme just copy the `meta-box-class` directory to your theme's root and add in your functions.php file:

```php
    //include the main class file
    require_once("meta-box-class/my-meta-box-class.php");
    if (is_admin()){
        /* 
	 * prefix of meta keys, optional
	 * use underscore (_) at the beginning to make keys hidden, for example $prefix = '_ba_';
	 *  you also can make prefix empty to disable it
	 * 
	 */
	$prefix = 'ba_';
	/* 
	 * configure your meta box
	 */
	$config = array(
		'id' => 'demo_meta_box',					// meta box id, unique per meta box
		'title' => 'Demo Meta Box',					// meta box title
		'pages' => array('post', 'page'),			// post types, accept custom post types as well, default is array('post'); optional
		'context' => 'normal',						// where the meta box appear: normal (default), advanced, side; optional
		'priority' => 'high',						// order of meta box: high (default), low; optional
		'fields' => array(),						// list of meta fields (can be added by field arrays)
		'local_images' => false,						// Use local or hosted images (meta box images for add/remove)
		'use_with_theme' => true					//change path if used with theme set to true, false for a plugin or anything else for a custom path(default false).
	);
	/*
	 * Initiate your meta box
	 */
	$my_meta =  new AT_Meta_Box($config);
	
	/*
	 * Add fields to your meta box
	 */
        ...
        ...
        ...
	/*
	 * Don't Forget to Close up the meta box decleration
	 */
	//Finish Meta Box Decleration
	$my_meta->Finish();
    }
```
the main difference between use in a plugin or theme is to `use_with_theme` to `true`;

if you put the class in a different directory just set `use_with_theme` to the uri for that directory and you are set.