## File functions

### files(array $criteria = [], $order = [], $limit = 10, $offset = null)
returns a list of files by criteria
```twig
{% set files = files({'uuid': ['UUID_1', 'UUID_2']}) %}
```

## Publication functions

### publication_category(bool $public = true)
getting a list of publication categories (public or not)
```twig
{% set childs = publication_category(true) %}
```

### publication(array $criteria = [], $order = [], $limit = 10, $offset = null)
getting a list of publications by criteria
```twig
{% set list = publication({category: 'uuid'}) %}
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

### catalog_products(array $criteria = [], $order = [], $limit = 10, $offset = null)
getting a list of products by criteria
```twig
{% set products = catalog_products({'category': 'CATEGORY_UUID_HERE'}) %}
```

### catalog_product(array $criteria = [], $order = [], $limit = 10, $offset = null)
returns a product or a list of products by criteria
```twig
{% set product = catalog_product({'uuid': 'PRODUCT_UUID_HERE'}) %}
```

### catalog_product_view(\Ramsey\Uuid\UuidInterface $uuid = null, $limit = 10)
saves the item passed to the uuid argument, if null returns a list of items

### catalog_order(array $criteria = [], $order = [], $limit = 10, $offset = null)
receiving order by criteria
```twig
{% set order = catalog_order({'uuid': 'ORDER_UUID_HERE'}) %}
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

### _(array|string|Collection $singular, ?string $plural = null, ?int $count = null)
i18n function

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

### build_query($url = '', array $params = [])
### base64_encode(string $string)
### base64_decode(string $string, bool $strict = false)
### json_encode(string $json, ?bool $associative = true, int $depth = 512, int $flags = 0)
### json_decode($value, int $flags = JSON_UNESCAPED_UNICODE, int $depth = 512)

### qr_code($value, $width = 256, $height = 256)
returns `<img>` tag with a base64 QR code and the given image dimensions

### oauth_url(string $provider = 'facebook|vk')
returns `string` with link to provider
