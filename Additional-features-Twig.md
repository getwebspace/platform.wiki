## File functions

### files($file_uuids = [])
returns a list of files (search by uuid)
```twig
{% set files = files(['UUID_1', 'UUID_2']) %}
```

## Publication functions

### publication_category($unique = null)
getting a list of post categories (unique - uuid of the parent category)
```twig
{% set childs = publication_category('UUID_HERE') %}
```

### publication($data = null, $order = [], $limit = 10, $offset = null)
getting a list of publications (searches by uuid, address and category)
```twig
{% set list = publication({address: 'news'}) %}
```

## Guestbook functions

### guestbook($order = [], $limit = 10, $offset = null)
getting a list of entries in the guestbook

## Catalog functions

### catalog_category()
returns a list of product categories
```twig
{% set categories = catalog_category() %}
```

### catalog_category_parents(\App\Domain\Entities\Catalog\Category $category = null)
returns a list of parent categories for the selected category

### catalog_products($unique, $order = [], $limit = 10, $offset = null)
getting a list of products (searches by category_uuid, external_id)
```twig
{% set products = catalog_products('CATEGORY_UUID_HERE') %}
```

### catalog_product($unique = null, $order = [], $limit = 10, $offset = null)
returns a product or a list of products (searches by uuid, external_id, address)
```twig
{% set product = catalog_product('PRODUCT_UUID_HERE') %}
```

### catalog_product_view(\Ramsey\Uuid\UuidInterface $uuid = null, $limit = 10)
saves the item passed to the uuid argument, if null returns a list of items

### catalog_order($unique)
receiving order (searches by uuid, external_id)
```twig
{% set order = catalog_order('ORDER_UUID_HERE') %}
```

## Other functions

### pre(...$args)
unction for debugging `var_dump` wrapped in` <pre> `

### reference($reference, $value = null)
returns the value of a constant
```twig
{% set user_levels = reference('/App/Domain/Types/UserLevelType::LIST') %}
{% set user_level_work = reference('/App/Domain/Types/UserLevelType::LIST', 'work') %}
```

### parameter($key = null, $default = null)
returns parameter value from settings or `default` value

The key is always expanded into a string according to the rule: 
`catalog[address]` -> `catalog_address`;
`integration[recaptcha_public]` -> `integration_recaptcha_public`.

```twig
{{ parameter('catalog_address', 'catalog') }}
```

### count($obj)
returns the number of elements in the `interface Countable` object
```twig
{{ count([1, 2, 3]) }}
```

### df($obj = 'now', $format = null, $timezone = 'UTC')
formats the date in the format specified in the system settings
```twig
{{ df() }}
{{ df('now', 'Y') }}
```

### collect(array $array = [])
returns collection ([github](https://github.com/illuminate/collections))

### path_for($name, $data = [], $queryParams = [])
returns the path for `Route`

### full_url_for($name, $data = [], $queryParams = [])
the method is similar to path_for

### base_url()
returns host

### is_current_path($name, $data = [])
compares the current path

### current_path($withQueryString = false)
returns the current path

### form($type, $name, $args = [])
returns a form element ([src](https://github.com/alksily/support/blob/master/src/Form.php#L31))  
See usage example [form.twig](mixin-form.twig)

### non_page_path()
returns the current page path without specifying the pagination number

### current_page_number()
returns the current page number

### is_current_page_number($number)
compares the pagination number with the passed one

### current_query($key = null, $value = null)
will return the current line `?query`  
one value can be added/changed through arguments

### qr_code($value, $width = 256, $height = 256)
returns a `<img>` tag with a base64 QR code and the given image dimensions
