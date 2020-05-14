Подключает JavaScript библиотеку для реализации функционала корзины в каталоге.

### Опции скрипта
|      Ключ       |  По-умолчанию  |                           Описание                          |
|:---------------:|:--------------:|:-----------------------------------------------------------:|
|     storage     | 'catalog-cart' |   Ключ под которым в localStorage хранятся данные корзины   |
| init.listeners  |      true      |     Инициализировать ли слушатели событий автоматически     |
|  init.handlers  |      true      |        Инициализировать ли обработчики автоматически        |
|cart.group_header|      true      |              Отображение заголовков групп товаров           |
|  cart.columns   |      [...]     |                  Настройка колонок корзины                  |
|   cart.style    |     'table'    | На основе каких тегов генерировать таблицу 1. table, 2. div |
|   cart.class    |       ''       |                 Дополнительный класс корзины                |
|    cart.url     |       ''       |                  Адрес обработчика корзины                  |
|    item_type    |    'product'   |                  Тип элемента по-умолчанию                  |
|    precision    |       {}       |           Настройки отображения точности значений           |
|    selectors    |       {}       |        Селекторы для меток, свойств, блоков и кнопок        |
|     events      |       {}       |              Дополнительные обработчики событий             |

### item defaults
```js
{
    'uuid': '', // уникальный UUID товара
    'url': '', // ссылка на товар (колонка "url")
    'thumb': '', // ссылка на картинку (колонка "thumb")
    'title': '', // наименование (колонка "title")
    'price': 0, // стоимость единицы (колонка "price")
    'vendorcode': '',
    'group': '', // ключевое слово для группировки
    'quantity': 1, // количество в позиции (колонка "quantity")
    'quantity_step': 1, // шаг изменения количества
    'type': 'product', // тип позиции (по-умолчанию "product")
}
```

### cart.columns

Параметры колонки корзины:
```js
{
    label: '', // заголовок
    attr: 'thumb', // тип колонки
    view: null, // html содержимое
    class: null, // имя класса колонки
    style: null // стили колонки
}
```

**cart.columns.attr**

Варианты значения: `title`, `thumb`, `decrement`, `increment`, `quantity`, `price`, `total`, `remove`

### cart.style

Таблица корзины может быть сгенерирована на основе `table` или `div` блоков, в зависимости от нужд.

### precision

Задает количество нулей после запятой
```js
precision: {
    count: 0, // в количествах
    price: 2, // в стоимостях
},
```

### selectors

Список селекторов по-умолчанию, значения можно изменить на удобные.
```js
selectors: {
    'item': 'data-catalog-item', // элемент
    'item-attr': 'data-catalog-item-attr', // атрибут элемента
    'item-add': 'data-catalog-item-add', // кнопка добавления элемента в корзину
    'cart': 'data-catalog-cart', // место для корзины
    'cart-data': 'data-catalog-cart-data', // поле данных клиента
    'cart-checkout': 'data-catalog-cart-checkout', // кнопка отправки корзины
    'count-items': 'data-catalog-cart-count', // счетчик количества
    'count-total': 'data-catalog-cart-total', // счетчик общей стоимости
}
```

Селекторы используются для упрощения поиска товара и его параметров.

### events
```js
events: {
    'on:ready': null,
    'on:cart': null,
    'on:cart:add': null,
    'on:cart:update': null,
    'on:cart:remove': null,
    'on:cart:remove:all': null,
    'on:cart:checkout:before': null,
    'on:cart:checkout:after': null,
}
```

Эти события будут отрабатывать в нужное время.

Кроме того, эти события можно слушать через `$(window)`:
```js
$(window).on('event:catalog:ready', (data, cart, window_catalog) => { ... });
```

### Пример использования
```twig
<div class="row">
    <div class="col-md-12">
        В корзине <span data-catalog-cart-count>0</span><br>
        На сумму <span data-catalog-cart-total>0</span>
    </div>
</div>

<div class="row">
    <div class="col-md-12">
        <section data-catalog-item>
            <h2>Товар 1</h2>
            <h3>300.00</h3>
            
            <input type="number" data-catalog-item-attr="quantity" min="1" value="1">
            <a href="#" data-catalog-item-add>В корзину</a>
            
            <div style="display: none;">
                <span data-catalog-item-attr="uuid">1</span>
                <span data-catalog-item-attr="url">/catalog/example/product</span>
                <span data-catalog-item-attr="title">Товар 1</span>
                <span data-catalog-item-attr="price">300.00</span>
            </div>
        </section>
        
        <section data-catalog-item>
            <h2>Товар 2</h2>
            <h3>250.00</h3>
            
            <input type="number" data-catalog-item-attr="quantity" min="1" value="1">
            <a href="#" data-catalog-item-add>В корзину</a>
            
            <div style="display: none;">
                <span data-catalog-item-attr="uuid">2</span>
                <span data-catalog-item-attr="url">/catalog/example/other-product</span>
                <span data-catalog-item-attr="title">Товар 2</span>
                <span data-catalog-item-attr="price">250.00</span>
            </div>
        </section>
    </div>
</div>

<div class="row">
    <div class="col-md-12" data-catalog-cart></div>
</div>

<script>
    window.catalog = {
        cart: {
            columns: [
                {label: '', attr: 'thumb', view: null, class: null, style: 'width: 10%; text-align: center;'},
                {label: 'Наименование', attr: 'title', view: null, class: null, style: null},
                {label: 'Артикул', attr: 'vendorcode', view: null, class: null, style: null},
                {label: '-', attr: 'decrement', view: null, class: null, style: 'width: 10%; text-align: center;'},
                {label: 'Количество', attr: 'quantity', view: null, class: null, style: 'width: 15%;'},
                {label: '+', attr: 'increment', view: null, class: null, style: 'width: 10%; text-align: center;'},
                {label: 'Стоимость', attr: 'price', view: null, class: null, style: 'text-align: right;'},
                {label: 'Всего', attr: 'total', view: null, class: null, style: 'text-align: right;'},
                {label: 'Убрать', attr: 'remove', view: null, class: null, style: 'text-align: center;'},
            ],
            style: 'table'
        },
        events: {
            'on:cart:update': (data, cart, obj) => {
                alert('Корзина обновлена' + data.title + ' (x' + data.quantity + ') теперь в корзине.');
            },
            'on:cart:add': (data) => {
                alert('Товар добавлен ' + data.title + ' (x' + data.quantity + ') в корзине.');
            }
        }
    }
</script>

{% include 'mixin/catalog.twig' %}
```

### SRC
[/src/Template/mixin/catalog.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/catalog.twig)