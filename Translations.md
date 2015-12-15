## Using translations

Some models support translation.
You can add, edit or remove translated text to Page, Post, Product, etc.

### Add/remove languages

1. To add/remove languages for translation, first publish the configuration files to your app using this command:
```
>>> php artisan vendor:publish --provider="Redooor\Redminportal\RedminportalServiceProvider" --tag="config" --force
```
NOTE: Using the tag '--force' will replace all your existing RedminPortal configuration files. Be sure to back them up first.

2. Then edit the 'translation.php' file located at:
```
<your-app-root>/config/vendor/redooor/redminportal/translation.php
```
_**WARNING: DO NOT remove the 'en' language. That's the default language used. If need be, you can change the 'name' of 'en' to your default native language. 'name' can be any unicode text. 'lang' should follow standard localisation abbreviation.**_

To add more languages, simply add more arrays into the array like this:
```
return [
    [
        'lang' => 'en',
        'name' => 'English'
    ],
    [
        'lang' => 'kr',
        'name' => 'Korean'
    ],
    [
        'lang' => 'cn',
        'name' => 'Chinese'
    ],
    [
        'lang' => 'jp',
        'name' => 'Japanese'
    ],
];
```

### Retrieve translation

For example, if you want to retrieve the translation of a page for 'kr' language, do this:
```
$page = Page::find($page_id);
$kr_page = $page->translations()->where('lang', 'kr')->first();
if ($kr_page) {
    $kr_page_object = json_decode($kr_page->content);
    // print translated 
    echo $kr_page_object->title;
    echo $kr_page_object->slug;
    echo $kr_page_object->content;
}
```
_**NOTE: $kr_page->content contains the whole Page object. Do not confuse this property with Page's content property. See below example using Product object.**_

```
$product = Product::find($product_id);
$kr_product = $product->translations()->where('lang', 'kr')->first();
if ($kr_product) {
    $kr_product_pbject = json_decode($kr_product->content);
    // print translated 
    echo $kr_product_pbject->name;
    echo $kr_product_pbject->short_description;
    echo $kr_product_pbject->long_description;
}
```

### Supported models
* Bundle
* Category
* Media
* Module
* Page
* Portfolio
* Post
* Product
* Promotion