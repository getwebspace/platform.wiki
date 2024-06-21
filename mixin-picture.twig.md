Picture

### Usage
All arguments except `file` are optional
```twig
{% include 'mixin/picture.twig' with {
    'file': file,
    'id': 'attr-id-value',
    'class': 'rounded m-1',
    'title': 'Title here',
    'alt': 'Alt desc here',
    'style': 'display:block; height: 300px; width: 100%;'
} only %}
```

### SRC
[/src/Template/mixin/picture.twig](https://github.com/getwebspace/platform/blob/master/src/Template/mixin/picture.twig)