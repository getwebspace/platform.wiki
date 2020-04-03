[Категории каталога](#catalog)  
[Продукты каталога](#catalog-products)  
[Файлы](#files)  
[Категории публикаций](#publications-category)  
[Публикации](#publications)   

<a name="catalog"><h2>Категории каталога</h2></a>

Получения списка категорий продуктов в каталоге

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/catalog/category?status=work&order[field1]=desc&limit=10"
```

### Параметры запроса
|Параметр|Тип|Описание|
|--- |--- |--- |
|uuid|UUID[]|Идентификатор категории|
|parent|UUID[]|Идентификатор родительской категории|
|status|string|Статус категории (work - Активный, delete - Удаленный)|
|address|string|Адрес категории|
|external_id|mixed|Внешний идентификатор категории|
|order[]|mixed|Сортировка по указанным полям|
|limit|integer|Количество строк результатов|
|offset|integer|Отступ строк от начала|

<a name="catalog-products"><h2>Продукты каталога</h2></a>

Получение списка продуктов

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/catalog/product?order[field1]=desc&limit=10"
```

### Параметры запроса
|Параметр|Тип|Описание|
|--- |--- |--- |
|uuid|UUID[]|Идентификатор продукта|
|category|UUID[]|Идентификатор категории|
|status|string|Статус категории (work - Активный, delete - Удаленный)|
|address|string|Адрес публикации|
|order[]|mixed|Сортировка по указанным полям|
|limit|integer|Количество строк результатов|
|offset|integer|Отступ строк от начала|

<a name="files"><h2>Файлы</h2></a>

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

<a name="publications-category"><h2>Категории публикаций</h2></a>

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

<a name="publications"><h2>Публикации</h2></a>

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
