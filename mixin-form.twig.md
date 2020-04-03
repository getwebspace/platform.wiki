## Примесь `mixin/form.twig`
Генерирует Bootstrap совместимый блок `<div data-input class="checkbox|radio|form-group" ...`

### Использование
```twig
{% include 'mixin/form.twig' with {
    'label': 'Заголовок',
    'description': 'Описание',
    'message': 'Сообщение',
    'prefix': 'Перед полем',
    'postfix': 'После поля',
    'type': 'text',
    'name': 'my-field-name',
    'args': {
        'style': 'color: red;',
        'class': ['d-block', 'p-3'],
        'data': {
            'arg1': 'val1', 'arg2': ''
        },
        'option': {
            'yes':'Да', 'no':'Нет'
        },
        'placeholder': 'Введите текст..',
        'value': '8',
        'step': 2,
        'min': 0,
        'max': 10,
        'selected': 'yes',
        'checked': false,
        'disabled': false,
        'readonly': true,
    }
} %}
```
Примесь работает с любым типом HTML5 полей `input`, `textarea`, `select`. 

### SRC
[/src/Template/mixin/form.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/form.twig)