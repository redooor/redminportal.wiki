_These helpers may need to be moved to their respective classes for clarity._
_For example, joinPaths should go into Classes\Filesystem, and printMenu should go into UI\Html._

## formatCurrency($value, $currency)

Static method.
Convert float value into currency string round off to 2 decimal places.

### Usage

```
$str_value = \Redooor\Redminportal\App\Helpers\RHelper::formatCurrency(19.9999, 'USD');
echo $str_value;
```
```
result >>> USD20.00
```

## cleanSlug($string)

Static method.
Trims spaces from front and back of string, removes all special characters, replaces all spaces into hyphens, replaces multiple hyphens into a single hyphen.

### Usage

```
$str_before = ' ?^%this one is--- good* ';
$str_after = \Redooor\Redminportal\App\Helpers\RHelper::cleanSlug($str_before);
echo $str_after;
```
```
result >>> this-one-is-good
```

## joinPaths([$arg_1, $arg_2, ...])

Static method.
Joins strings with slashes to form a path.

### Usage

```
$new_path = \Redooor\Redminportal\App\Helpers\RHelper::joinPaths('a', 'new', 'path');
echo $new_path;
```
```
result >>> a/new/path
```

## printMenu($menu[, $class])

Static method.
Creates a navigation list for RedminPortal menu.

### Usage

```
$menu = \Redooor\Redminportal\App\Helpers\RHelper::printMenu(config('redminportal::menu'), 'nav navbar-nav');
echo $menu;
```
```
result >>> <ul class='nav navbar-nav'><li>somelink1</li><li>somelink2</li></ul>
```