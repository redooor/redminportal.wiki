HTML and Form helpers provide a shortcut to partial views.

The reason for using partial view is because we're currently using very specific structure of HTML structure for forms to be used with Twitter Bootstrap version 3. However, this may change anytime in the future so we want to be able to change any structure across the entire site by changing one view.

All partial views should be generic and should only provide, well, view. It should not contain any business logic.

You can call the class directly or use Redminportal facade as shown below.

## Redooor\Redminportal\App\UI\Html

**sorter($sort_url, $field_name, $sortBy, $orderBy, $display_name = null)**
- Generate an HTML link to a sorting route, e.g. sort/sort_by/order_by
- usage: `Redminportal::html()->sorter();`

**uploadedImages($model)**
- Generate HTML with all the uploaded images of the given model
- usage: `Redminportal::html()->uploadedImages();`

**modalWindow($modal_id, $modal_title, $modal_body, $modal_footer, $modal_size, $modal_progress)**
- Generate an HTML modal window
- usage: `Redminportal::html()->modalWindow();`

**printMenu($menus, $class)**
- Generate an HTML unordered list menu
- usage: `Redminportal::html()->printMenu();`


## Redooor\Redminportal\App\UI\Form

**inputer($name, $value = null, $options = array())**
- Generate an HTML input form
- usage: `Redminportal::form()->inputer();`

**tagger($value = null, $title = null, $footnote = null)**
- Generate an HTML input form with tagging labels
- usage: `Redminportal::form()->tagger();`

**emailInputer($value, $required)**
- Generate an HTML input form with email suggestion
- usage: `Redminportal::form()->emailInputer();`

**searchForm($view, $action, $fields, $selected, $value)**
- Generate an HTML search form
- usage: `Redminportal::form()->searchForm();`

**selector($name, $select_options, $selected, $options)**
- Generate an HTML select input form
- usage: `Redminportal::form()->selector();`