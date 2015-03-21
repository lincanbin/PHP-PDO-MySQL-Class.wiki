Preventing SQL Injection Attacks
------------
####Safety: Use parameter binding method
Safety Example:
```php
<?php
$DB->query("SELECT * FROM fruit WHERE name=?", array($_GET['name']));
?>
```


####Unsafety: Split joint SQL string
Unsafety Example: 
```php
<?php
$DB->query("SELECT * FROM fruit WHERE name=".$_GET['name']);
?>
```