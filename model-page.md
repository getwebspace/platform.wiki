`App\Domain\Entities\Page`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|address *|String(255)|Адрес страницы|
|title *|String(255)|Заголовок страницы|
|date *|DateTime|Дата создания|
|content *|String|Содержимое страницы|
|type *|PageTypeType|Тип содержимого страницы|
|meta|array[title,description,keywords]|Мета теги|
|template|String(50)|Шаблон|

### Методы
|Сигнатура|Описание|
|--- |--- |
|addFile(App\Domain\Entities\File $file)|Добавление файла|
|addFiles(array $files)|Добавление нескольких файлов|
|removeFile(App\Domain\Entities\File $file)|Удаление файла|
|removeFiles(array $files)|Удаление нескольких файлов|
|clearFiles()|Удаление всех файлов|
|getFiles($raw = false)|Получение списка файлов|
|hasFiles()|Вернет true если есть файлы|
