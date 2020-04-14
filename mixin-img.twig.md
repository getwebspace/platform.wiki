Ленивая загрузка изображений (Lazy Load)

### Применение
Все аргументы, кроме `src` - опционально
```twig
{% include 'mixin/img.twig' with {
    'src': 'https://example.com/img/my-pic.jpg',
    'id': 'attr-id-value',
    'class': 'rounded m-1',
    'title': 'Title here',
    'alt': 'Alt desc here',
    'style': 'display:block; height: 300px; width: 100%;'
} only %}
```

#### JavaScript
В главном шаблоне подключить файл
```twig
{% include 'mixin/img-script.twig' %}
```

### SRC
[/src/Template/mixin/img.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/img.twig)  
[/src/Template/mixin/img-script.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/img-script.twig)