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
        'method': 'post',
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

Так же полученное, в ходе использования, поле будет получать значение из текущих POST или GET параметров, а также получать класс `has-error` в случае если поле заполнено с ошибкой.

### SRC
[/src/Template/mixin/form.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/form.twig)