##### Table of Contents  
[User](#user)  
[Page](#page)  
[Catalog Category](#catalog-category)  
[Catalog Product](#catalog-product)  

<a name="user"><h2>User</h2></a>
```json
{
    "uuid": "38e30af7-a3e2-4c19-b38a-13aa749524d7",
    "username": "alksily",
    "email": "alksily@[mail].com",
    "phone": "+380639000045",
    "password": "$argon2id$v=19$m=65536,t=4,p=1$b0hMbkNNeG9OeFNNaVFRLw$TdZt51NW0ss6z33cRKbYKDSdB8nRwL5UtcCCcqmCK7Y",
    "firstname": "Aleksey",
    "lastname": "Ilyin",
    "patronymic": "",
    "birthdate": "1991-09-30 00:00:00",
    "gender": "Male",
    "address": "Ukraine, Lviv",
    "additional": "test",
    "allow_mail": true,
    "company": {
        "title": "Horns and hooves",
        "position": "Middle manager"
    },
    "legal": {
        "code": "11112222",
        "number": "11122233345"
    },
    "messenger": [],
    "status": "work",
    "group_uuid": "daa68dc4-85c5-47c9-958b-5fb9893dfbd1",
    "group": {
        "uuid": "daa68dc4-85c5-47c9-958b-5fb9893dfbd1",
        "title": "root",
        "access": []
    },
    "register": "2020-12-27 16:04:23",
    "change": "2022-06-04 07:53:24",
    "website": "https:\/\/getwebspace.org",
    "source": "self-registration",
    "auth_code": "879-429-428",
    "language": "ru",
    "external_id": "1",
    "token": [],
    "integrations": [],
    "session": {
        "ip": "164.92.193.209",
        "date": "2022-06-09 12:44:06"
    },
    "files": [],
    "publications": [],
    "orders": []
}
```

<a name="page"><h2>Page</h2></a>
```json
{
    "uuid": "28098097-4aa0-46a7-8c97-2b1740e4c0b8",
    "title": "Contacts",
    "address": "contacts",
    "date": "2019-12-06 13:31:00",
    "content": "<div class=\"row\">\r\n    <div class=\"col-lg-6 contact-info\">\r\n        <h4>Консультации и заказы по телефонам<\/h4>\r\n        <p>пр-т. Червоной Калины, XXX, Львов, Украина<\/p>\r\n        <p>+380 00 123-45-67<\/p>\r\n        <p>info@example.com<\/p>\r\n\r\n        <form action=\"\/form\/forma-kontaktov\" class=\"contact-form\" data-grecaptcha=\"\" enctype=\"multipart\/form-data\" method=\"post\">\r\n            <input type=\"text\" name=\"name\" placeholder=\"Ваше имя\" value=\"\">\r\n            <input type=\"email\" name=\"email\" placeholder=\"Ваш E-Mail\" value=\"\">\r\n            <input type=\"text\" name=\"subject\" placeholder=\"Тема\" value=\"\">\r\n            <textarea placeholder=\"Сообщение\" name=\"message\" value=\"\"><\/textarea>\r\n            <input type=\"file\" name=\"files\" value=\"\">\r\n            <button class=\"site-btn\">Отправить<\/button>\r\n        <\/form>\r\n    <\/div>\r\n<\/div>\r\n<div class=\"map\">\r\n    <iframe src=\"https:\/\/www.google.com\/maps\/embed?pb=!1m18!1m12!1m3!1d2576.169856502267!2d24.056863715926543!3d49.78287064312086!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x473ae86790152a21%3A0x421af823f635ef32!2z0L_RgC3Rgi4g0KfQtdGA0LLQvtC90L7QuSDQmtCw0LvQuNC90YssIDEwOC0xMTAsINCb0YzQstC-0LIsINCb0YzQstC-0LLRgdC60LDRjyDQvtCx0LvQsNGB0YLRjCwgNzkwMDA!5e0!3m2!1sru!2sua!4v1643974516217!5m2!1sru!2sua\" width=\"600\" height=\"450\" style=\"border:0;\" allowfullscreen=\"\" loading=\"lazy\"><\/iframe>\r\n<\/div>",
    "type": "text",
    "meta": {
        "title": "",
        "description": "",
        "keywords": ""
    },
    "template": "contacts.twig",
    "files": []
}

```

<a name="catalog-category"><h2>Catalog Category</h2></a>
```json
{
    "uuid": "b5da2cd8-57d4-4edd-aeeb-7696eeab1334",
    "parent": "00000000-0000-0000-0000-000000000000",
    "title": "Cell Phones",
    "description": "",
    "address": "cell-phones",
    "field1": "",
    "field2": "",
    "field3": "",
    "product": {
        "field_1": "Memory",
        "field_2": "Color",
        "field_3": "Screen",
        "field_4": "",
        "field_5": ""
    },
    "pagination": 10,
    "children": false,
    "order": 1,
    "status": "work",
    "sort": {
        "by": "title",
        "direction": "ASC"
    },
    "meta": {
        "title": "",
        "description": "",
        "keywords": ""
    },
    "template": {
        "category": "catalog.category.twig",
        "product": "catalog.product.twig"
    },
    "external_id": "",
    "export": "manual",
    "attributes": [],
    "buf": null,
    "files": []
}
```

<a name="catalog-product"><h2>Catalog Product</h2></a>

```json
{
    "uuid": "2056da95-caa2-4822-9b62-1fef9913d511",
    "category": "b5da2cd8-57d4-4edd-aeeb-7696eeab1334",
    "title": "Apple iPhone 13",
    "type": "product",
    "description": "<table><tbody><tr><td>Model Name<\/td>\r\n        <td>13<\/td><\/tr>\r\n    <tr><td>Wireless Carrier<\/td>\r\n        <td>Verizon<\/td><\/tr>\r\n    <tr><td>Brand<\/td>\r\n        <td>Apple<\/td><\/tr>\r\n    <tr><td>Memory Storage Capacity<\/td>\r\n        <td>128 GB<\/td><\/tr>\r\n    <tr><td>Color<\/td>\r\n        <td>Pink<\/td><\/tr>\r\n    <tr><td>Cellular Technology<\/td>\r\n        <td>5G<\/td><\/tr>\r\n    <tr><td>Included Components<\/td>\r\n        <td>Lightning to USB Cable, Adapter, IPhone<\/td><\/tr>\r\n    <tr><td>Screen Size<\/td>\r\n        <td>6.1 Inches<\/td><\/tr>\r\n    <tr><td>Manufacturer<\/td>\r\n        <td>Apple Computer<\/td><\/tr>\r\n    <tr><td>Other camera features<\/td>\r\n        <td>Front<\/td><\/tr><\/tbody><\/table>",
    "extra": "<p>What's in the box<\/p>\r\n<li>Adapter<\/li>\r\n<li>Lightning to USB Cable<\/li>\r\n<li>iPhone<\/li>",
    "address": "cell-phones\/iphone-13-pink-128",
    "vendorcode": "B09LNPK9LZ",
    "barcode": "",
    "tax": 20,
    "priceFirst": 650,
    "price": 749.99,
    "priceWholesale": 719.99,
    "special": false,
    "dimension": {
        "width": 6,
        "height": 7,
        "length": 1
    },
    "volume": 140,
    "unit": "gramm",
    "stock": 15,
    "field1": "128 GB",
    "field2": "Pink",
    "field3": "6.1 Inches",
    "field4": "",
    "field5": "",
    "attributes": [],
    "country": "USA",
    "manufacturer": "Apple Computer",
    "tags": [
        ""
    ],
    "relation": [],
    "related": [],
    "order": 1,
    "status": "work",
    "date": "2022-06-09 12:57:12",
    "meta": {
        "title": "",
        "description": "",
        "keywords": ""
    },
    "external_id": "",
    "export": "manual",
    "files": []
}
```