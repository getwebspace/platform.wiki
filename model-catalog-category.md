`App\Domain\Entities\Catalog\Category`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|parent|Uuid(36)|Идентификатор родительной категории|
|title *|String(255)|Заголовок категории|
|description|String|Описание категории|
|address *|String(255)|Адрес категории|
|field1|String|Индивидуальное поле 1|
|field2|String|Индивидуальное поле 2|
|field3|String|Индивидуальное поле 3|
|product|array[field_1,field_2,field_3,field_4,field_5]|Названия индивидуальных полей товаров|
|pagination|Integer|Количество товаров на страницу в категории|
|children|Boolean|Флаг отвечающий за выборку товаров вложенных категорий|
|order|Integer|Сортировочный номер категории|
|status|CatalogCategoryStatusType|Статус категории|
|meta|array[title,description,keywords]|Мета теги|
|template|array[category,product]|Шаблоны|
|external_id|String|Внешний идентификатор категории|
|export|String|Метка отвечающая за происхождение категории|

### Методы
|Сигнатура|Описание|
|--- |--- |
|addFile(App\Domain\Entities\File $file)|Добавление файла|
|addFiles(array $files)|Добавление нескольких файлов|
|removeFile(App\Domain\Entities\File $file)|Удаление файла|
|removeFiles(array $files)|Удаление нескольких файлов|
|clearFiles()|Удаление всех файлов|
|getFiles($raw = false)|Получение списка файлов (raw = [true - вернет array; false - вернет Collection])|
|hasFiles()|Вернет true если есть файлы|
