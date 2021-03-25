### Getting data from API
API handler address: `/api/[..entity..]`

> The API can be turned on and off from the settings, you can also restrict access to the controller for anonymous users.

#### Request parameters

Where `[..entity..]` may one of:  
`catalog/category`, `catalog/product`, `catalog/order`, `file`, `guestbook`, `page`, `publication`, `publication/category`, `user`, `user/group`

In addition, you can pass request parameters in the GET string, such as:
`order`, `limit`, `offset`, and others specific to a particular entity.

#### Request one

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/publication?address=blog/news-1"
```

#### Request list

```bash
curl -X GET \
-H "Accept: application/json" \
"http://domain.com/api/publication?limit=100"
```
