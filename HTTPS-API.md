## Файлы

Получения списка файлов

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/files?limit=10"
```

### Параметры запроса
|Параметр|Тип|Описание|
|--- |--- |--- |
|uuid|UUID[]|Идентификатор файла|
|ext|string[]|Расширение файла|
|order[]|mixed|Сортировка по указанным полям|
|limit|integer|Количество строк результатов|
|offset|integer|Отступ строк от начала|

## Категории публикаций

Получение списка категорий публикаций

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/publication/category?limit=10"
```

### Параметры запроса
|Параметр|Тип|Описание|
|--- |--- |--- |
|uuid|UUID[]|Идентификатор категории|
|parent|UUID[]|Идентификатор родительской категории|
|address|string|Адрес категории публикаций|
|order[]|mixed|Сортировка по указанным полям|
|limit|integer|Количество строк результатов|
|offset|integer|Отступ строк от начала|

## Публикации

Получение списка публикаций

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/publication?order[date]=desc&limit=10"
```

### Параметры запроса
|Параметр|Тип|Описание|
|--- |--- |--- |
|uuid|UUID[]|Идентификатор публикации|
|category|UUID[]|Идентификатор категории публикаций|
|address|string|Адрес публикации|
|order[]|mixed|Сортировка по указанным полям|
|limit|integer|Количество строк результатов|
|offset|integer|Отступ строк от начала|
