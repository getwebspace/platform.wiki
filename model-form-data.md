`App\Domain\Entities\Form\Data`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|form_uuid *|Uuid(36)|Идентификатор формы|
|message *|String|Сгенерированный шаблон формы с данными из анкеты|
|date *|DateTime|Дата получения|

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
