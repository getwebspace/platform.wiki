### |count
возвращает количество элементов в объекте `interface Countable`
```twig
{{ [1, 2, 3]|count }}
```

### |df
форматирует дату в формат указанный в настройках системы
```twig
{{ now|df }}
{{ now|df('d.m.Y') }}
{{ publication.date|df('d.m.Y') }}
```