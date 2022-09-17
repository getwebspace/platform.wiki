Example value `oAuth` field.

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
    },
    "google": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "https:\/\/www.googleapis.com\/auth\/userinfo.email",
            "https:\/\/www.googleapis.com\/auth\/userinfo.profile"
        ],
        "options": {
            "auth.parameters": {
                "hd": "domain.tld"
            }
        }
    },
    "vk": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "email"
        ],
        "options": {
            "identity.fields": [
                "sex",
                "screen_name",
                "photo_max_orig"
            ]
        }
    }
}
```

Other all clients settings:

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
    },
    "twitter": {
        "applicationId": "",
        "applicationSecret": ""
    },
    "google": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "https:\/\/www.googleapis.com\/auth\/userinfo.email",
            "https:\/\/www.googleapis.com\/auth\/userinfo.profile"
        ],
        "options": {
            "auth.parameters": {
                "hd": "domain.tld"
            }
        }
    },
    "paypal": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "profile",
            "email",
            "address",
            "phone",
            "https:\/\/uri.paypal.com\/services\/paypalattributes"
        ]
    },
    "vk": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "email"
        ],
        "options": {
            "identity.fields": [
                "sex",
                "screen_name",
                "photo_max_orig"
            ]
        }
    },
    "github": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "user",
            "email"
        ],
        "options": {
            "fetch_emails": true
        }
    },
    "instagram": {
        "applicationId": "",
        "applicationSecret": ""
    },
    "slack": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "identity.basic",
            "identity.email",
            "identity.team",
            "identity.avatar"
        ]
    },
    "twitch": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "user_read"
        ]
    },
    "px500": {
        "applicationId": "",
        "applicationSecret": ""
    },
    "bitbucket": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "account"
        ]
    },
    "amazon": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "profile"
        ]
    },
    "gitlab": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "read_user"
        ]
    },
    "vimeo": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "digital-ocean": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "yandex": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "mail-ru": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "odnoklassniki": {
        "applicationId": "",
        "applicationSecret": "",
        "applicationPublic": "",
        "scope": [
            "GET_EMAIL"
        ]
    },
    "steam": {
        "applicationId": ""
    },
    "tumblr": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "pixelpin": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "email"
        ]
    },
    "discord": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "identify",
            "email"
        ]
    },
    "microsoft": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "wl.basic",
            "wl.birthday",
            "wl.emails"
        ]
    },
    "azure-ad": {
        "applicationId": "",
        "directoryId": "",
        "applicationSecret": "",
        "scope": [
            "openid",
            "profile",
            "email"
        ]
    },
    "smashcast": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": []
    },
    "steein": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "users",
            "email"
        ]
    },
    "reddit": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "identity"
        ]
    },
    "linkedin": {
        "applicationId": "",
        "applicationSecret": "",
        "scope": [
            "r_liteprofile",
            "r_emailaddress"
        ],
        "options": {
            "fetch_emails": true
        }
    },
    "yahoo": {
        "applicationId": "",
        "applicationSecret": ""
    },
    "wordpress": {
        "applicationId": "",
        "applicationSecret": ""
    },
    "trello": {
        "applicationId": "",
        "applicationSecret": "",
        "options": {
            "name": "My Awesome App",
            "expiration": "1day"
        },
        "scope": [
            "read"
        ]
    },
    "keycloak": {
        "baseUrl": "https:\/\/keycloak_server\/auth",
        "realm": "your_master",
        "applicationId": "your_client",
        "applicationSecret": "your_client_uuid4_secret",
        "scope": [
            "email",
            "profile"
        ]
    }
}
```