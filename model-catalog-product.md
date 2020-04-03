`App\Domain\Entities\Catalog\Product`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|category|Uuid(36)|Идентификатор категории|
|title *|String(255)|Заголовок товара|
|description|String|Описание товара|
|extra|String|Дополнительное описание товара|
|address *|String(255)|Адрес товара|
|vendorcode|String|Артикул|
|barcode|String|Значение Bar/QR код|
|price|Float|Cтоимость товара|
|priceFirst|Float|Cебестоимость товара|
|priceWholesale|Float|Оптовая стоимость товара|
|volume|Float|Габариты товара|
|volume|String|Размерность габаритов товара|
|stock|Float|Количество товара на складе|
|field1|String|Индивидуальное поле 1|
|field2|String|Индивидуальное поле 2|
|field3|String|Индивидуальное поле 3|
|field4|String|Индивидуальное поле 4|
|field5|String|Индивидуальное поле 5|
|country|String|Страна производитель товара|
|manufacturer|String|Производитель товара|
|tags|array|Набор тегов|
|order|Integer|Сортировочный номер товара|
|status|CatalogProductStatusType|Статус товара|
|date *|DateTime|Дата создания/обновления|
|meta|array[title,description,keywords]|Мета теги|
|external_id|String|Внешний идентификатор товара|
|export|String|Метка отвечающая за происхождение товара|

### Методы
|Сигнатура|Описание|
|--- |--- |
|getVolume()|Вернет габариты товара|
|addFile(App\Domain\Entities\File $file)|Добавление файла|
|addFiles(array $files)|Добавление нескольких файлов|
|removeFile(App\Domain\Entities\File $file)|Удаление файла|
|removeFiles(array $files)|Удаление нескольких файлов|
|clearFiles()|Удаление всех файлов|
|getFiles($raw = false)|Получение списка файлов|
|hasFiles()|Вернет true если есть файлы|
