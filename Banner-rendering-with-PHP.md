The UConn banner is fairly easy to port to other templating systems and platforms through [PHP Liquid](https://github.com/harrydeluxe/php-liquid). We have a [Drupal version](https://github.com/uconn/uconn_banner_drupal) ~~in the works~~, but you can just as easily use this method to create a banner plug-in/theme for just about any other PHP-based CMS.

## Steps

### 1. Clone php-liquid and uconn/banner into your project.
```
git clone https://github.com/harrydeluxe/php-liquid.git
git clone https://github.com/uconn/banner.git
```

### 2. Include php-liquid in your php file.
```php
<?php
require 'php-liquid/Liquid.class.php';
```

### 3. Create an array with your overrides for [_config.yml](https://github.com/uconn/banner/blob/master/_config.yml)
```php
<?php
$vars = array(
    'site' => array(
        'name' => 'Office of Awesome',
        'department' => 'Department of Amazing',
        'department_url' => 'http://awesome.uconn.edu/'
    )
);
```

### 5. Instantiate LiquidTemplate
```php
<?php
$liquid = new LiquidTemplate();
```

### 6. Parse the template file
```php
<?php
echo $liquid->parse(file_get_contents('banner/_includes/banner.html'))->render($vars);
?>
```

### 7. Putting it all together
```php
<?php
require 'php-liquid/Liquid.class.php';

$vars = array(
    'site' => array(
        'name' => 'Office of Awesome',
        'department' => 'Department of Amazing',
        'department_url' => 'http://awesome.uconn.edu/'
    )
);

$liquid = new LiquidTemplate();

echo $liquid->parse(file_get_contents('banner/_includes/banner.html'))->render($vars);
?>
```