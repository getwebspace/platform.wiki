Implementing oAuth in a project using the [socialconnect/auth](https://github.com/socialconnect/auth) library, support 30+ providers such as Facebook, Google, Twitter, GitHub, Vk and another.

Field `oAuth` filling example:
```json
{
    "facebook": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "email"
        ],
        "options": {
            "identity.fields": [
                "email",
                "name",
                "picture.width(99999)"
            ]
        }
    }
}
```

**Attention**: be careful with the markup and do not exceed the allowed field length.