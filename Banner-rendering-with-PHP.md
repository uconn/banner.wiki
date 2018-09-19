The UConn banner is fairly easy to port to other templating systems and platforms through [PHP Liquid](https://github.com/harrydeluxe/php-liquid). We have a [Drupal version](https://github.com/uconn/uconn_banner_drupal) ~~in the works~~, but you can just as easily use this method to create a banner plug-in/theme for just about any other PHP-based CMS.

## Steps

### 1. Add `uconn/banner` to your composer dependencies
```
$ composer require uconn/banner
```

### 2. Add the Banner to your project
```php
<?php

// Load dependencies
require 'vendor/autoload.php';

// Instantiate the Banner
$banner = new UConn\Banner\Banner();

// Configure the Banner output
$banner->name = "Digital Media & Design";
$banner->department = "School of Fine Arts";
$banner->url = "http://dmd.uconn.edu/";
$banner->header = true;
$banner->search = "<form>html for search box</form>";

// If you want the new alternative look
$banner->alternative = true;

// Output the banner
echo $banner;

?>
```

### 3. Don't forget to output the Banner CSS
```html
<link rel="stylesheet" href="vendor/uconn/banner/_site/banner.css">
```
