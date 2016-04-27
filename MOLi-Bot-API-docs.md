# Base_url: https://bot.moli.rocks/

## POST /messages
讓 MOLi Bot 傳送訊息到指定對話、群組、channel

* Authorization: "(token)"
* Content-Type: "application/json"
* Accept: "application/json"

### Parameter
```
{
    "chat_id": (string),
    "text": (string),
    "disable_notification": (boolean) Optional
}
```
### Example response

* Status: 200
* Content-Type: "application/json"
```
{
    "ok": true,
    "result": {
        "message_id": 1,
        "from": {
            "id": 12345678,
            "first_name": "YourBot",
            "username": "YourBot"
        },
        "chat": {
            "id": 1234567890,
            "first_name": "John",
            "last_name": "Doe",
            "username": "JohnDoe",
            "type": "private"
        },
        "date": 1459958199,
        "text": "Hello from Bot!"
    }
}
```

* Status: 400
* Content-Type: "application/json"
```
{
    "ok": false,
    "error_code": 400,
    "description": "[Error]: Bad Request: chat_id is empty"
}
```

## POST /photos
讓 MOLi Bot 傳送圖片到指定對話、群組、channel

* Authorization: "(token)"
* Content-Type: "application/json"
* Accept: "application/json"

### Parameter
```
{
    "chat_id": (string),
    "photo": (string) url or file,
    "disable_notification": (boolean) Optional
}
```
### Example response

* Status: 200
* Content-Type: "application/json"
```
{
    "ok": true,
    "result": {
        "message_id": 1,
        "from": {
            "id": 12345678,
            "first_name": "YourBot",
            "username": "YourBot"
        },
        "chat": {
            "id": 123456789,
            "first_name": "John",
            "last_name": "Doe",
            "username": "JohnDoe",
            "type": "private"
        },
        "date": 1459976718,
        "photo": [
            {
                "file_id": "AbCdE123XyZ...",
                "file_size": 1437,
                "width": 70,
                "height": 90
            },
            {
                "file_id": "AbCdE123XyZ...",
                "file_size": 17334,
                "width": 248,
                "height": 320
            }
        ]
    }
}
```

* Status: 400
* Content-Type: "application/json"
```
{
    "ok": false,
    "error_code": 400,
    "description": "[Error]: Bad Request: there is no photo in request"
}
```

## POST /locations
讓 MOLi Bot 傳送定位到指定對話、群組、channel

* Authorization: "(token)"
* Content-Type: "application/json"
* Accept: "application/json"

### Parameter
```
{
    "chat_id": (string),
    "latitude": (double),
    "longitude": (double),
    "disable_notification": (boolean) Optional
}
```
### Example response

* Status: 200
* Content-Type: "application/json"
```
{
    "ok": true,
    "result": {
        "message_id": 1,
        "from": {
            "id": 12345678,
            "first_name": "YourBot",
            "username": "YourBot"
        },
        "chat": {
            "id": 123456789,
            "first_name": "John",
            "last_name": "Doe",
            "username": "JohnDoe",
            "type": "private"
        },
        "date": 1459976225,
        "location": {
            "latitude": 37.7576793,
            "longitude": -122.5076402
        }
    }
}
```

* Status: 400
* Content-Type: "application/json"
```
{
    "ok": false,
    "error_code": 400,
    "description": "[Error]: Bad Request: longitude is empty"
}
```