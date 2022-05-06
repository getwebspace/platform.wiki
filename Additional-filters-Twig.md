### |count
returns the number of elements in an object `interface Countable`
```twig
{{ [1, 2, 3]|count }}
```

### |df
date format in the format specified in the CMS settings
```twig
{{ now|df }}
{{ now|df('d.m.Y') }}
{{ publication.date|df('d.m.Y') }}
```

### |locale
i18n filter
```twig
{{ 'Привет'|locale }}
```

### |trans
i18n filter for array
```twig
{{ {'ru': 'Привет', 'en': 'Hello'}|trans }}
```