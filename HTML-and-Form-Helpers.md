HTML and Form helpers provide a shortcut to partial views.

The reason for using partial view is because we're currently using very specific structure of HTML structure for forms to be used with Twitter Bootstrap version 3. However, this may change anytime in the future so we want to be able to change any structure across the entire site by changing one view.

All partial views should be generic and should only provide, well, view. It should not contain any business logic.

You can call the class directly or use Redminportal facade as shown below.

## Redooor\Redminportal\App\UI\Html

**sorter($sort_url, $field_name, $sortBy, $orderBy, $display_name = null)**
- Generate an HTML link to a sorting route, e.g. sort/sort_by/order_by
- usage: `Redminportal::html()->sorter();`


## Redooor\Redminportal\App\UI\Form

**inputer($name, $value = null, $options = array())**
- Generate an HTML input form
- usage: `Redminportal::form()->inputer();`

**tagger($value = null, $title = null, $footnote = null)**
- Generate an HTML input form with tagging labels
- usage: `Redminportal::form()->tagger();`