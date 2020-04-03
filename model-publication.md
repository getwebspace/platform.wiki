`App\Domain\Entities\Publication`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|address *|String(255)|Уникальный адрес публикации|
|title *|String(255)|Заголовок публикации|
|category *|Uuid(36)|Идентификатор категории публикаций|
|date *|DateTime|Дата публикации|
|content|array[short,full]|Содержимое публикации|
|poll|array[question,answer]|Опрос в публикации|
|meta|array[title,description,keywords]|Мета теги|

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
