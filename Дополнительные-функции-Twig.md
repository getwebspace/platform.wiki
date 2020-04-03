## Функции файлов

### files($file_uuids = [])
возвращает список файлов (ищет по uuid)
```twig
{% set files = files(['UUID_1', 'UUID_2']) %}
```

## Функции публикаций

### publication($data = null, $order = [], $limit = 10, $offset = null)
получение списка публикаций (ищет по uuid, address и category)
```twig
{% set list = publication({address: 'news'}) %}
```

### publication_category($unique = null)
получение списка категорий публикаций ($unique - uuid родительной категории)
```twig
{% set childs = publication_category('UUID_HERE') %}
```

## Функции гостевой книги

### guestbook($order = [], $limit = 10, $offset = null)
получение списка записей в гостевой книге

## Функции каталога

### catalog_category()
возвращает список категорий товаров
```twig
{% set categories = catalog_category() %}
```

### catalog_breadcrumb(\App\Domain\Entities\Catalog\Category $category = null)
возвращает список родительских категорий для выбранной категории

### catalog_products($unique, $order = [], $limit = 10, $offset = null)
получение списка товаров (ищет по category_uuid, external_id)
```twig
{% set products = catalog_products('CATEGORY_UUID_HERE') %}
```

### catalog_product($unique = null, $order = [], $limit = 10, $offset = null)
возвращает товар или список товаров (ищет по uuid, external_id, address)
```twig
{% set product = catalog_product('PRODUCT_UUID_HERE') %}
```

### catalog_product_view(\Ramsey\Uuid\UuidInterface $uuid = null, $limit = 10)
сохраняет переданный в аргумент uuid товара, если null возвращает список товаров

### catalog_order($unique)
получение заказа (ищет по uuid, external_id)
```twig
{% set order = catalog_order('ORDER_UUID_HERE') %}
```

## Другие функции

### pre(...$args)
функция для отладки `var_dump` обернутый в `<pre>`

### reference($reference, $value = null)
возвращает значение константы
```twig
{% set user_levels = reference('/App/Domain/Types/UserLevelType::LIST') %}
{% set user_level_work = reference('/App/Domain/Types/UserLevelType::LIST', 'work') %}
```

### parameter($key = null, $default = null)
возвращает значение параметра из настроек или значение `default`

Ключ всегда разворачивается в строку по правилу: `catalog[address]` -> `catalog_address`, `integration[recaptcha_public]` -> `integration_recaptcha_public`.
```twig
{{ parameter('catalog_address', 'catalog') }}
```

### count($obj)
возвращает количество элементов в объекте `interface Countable`
```twig
{{ count([1, 2, 3]) }}
```

### df($obj = 'now', $format = null, $timezone = 'UTC')
форматирует дату в формат указанный в настройках системы
```twig
{{ df() }}
{{ df('now', 'Y') }}
```

### collect(array $array = [])
возвращает коллекцию ([src](https://github.com/alksily/entity/blob/master/src/Collection.php#L39))

### path_for($name, $data = [], $queryParams = [])
возвращает путь для `Route`

### full_url_for($name, $data = [], $queryParams = [])
метод схож с path_for

### base_url()
возвращает хост

### is_current_path($name, $data = [])
сравнивает текущий путь

### current_path($withQueryString = false)
возвращает текущий путь

### form($type, $name, $args = [])
возвращает элемент формы ([src](https://github.com/alksily/support/blob/master/src/Form.php#L31))  
См. пример использования [form.twig](mixin-form.twig)

### non_page_path()
возвращает текущий путь страницы без указания номера pagination

### is_current_page_number()
сравнивает номер pagination с переданным

### current_query($key = null, $value = null)
вернет текущую строку `?query`  
через аргументы можно добавить/изменить одно значение

### current_page_number($number)
возвращает текущий номер страницы

### qr_code($value, $width = 256, $height = 256)
возвращает `<img>` тег с QR кодом в base64 и заданными размерами изображения

### task($limit = 30)
возвращает список фоновых задач

### notification($$user_uuid = null, $limit = 30)
возвращает список уведомлений

### pushstream_channel($user_uuid)
возвращает канал pushstream для текущего пользователя